# Collecting provenance from AI agents with OpenInference

This page walks through capturing [W3C PROV](https://www.w3.org/TR/prov-o/)
provenance from AI-agent workloads with SPADE. Any agent framework instrumented
with [OpenInference](https://github.com/Arize-ai/openinference) semantic
conventions emits OpenTelemetry traces; SPADE's `OpenInferenceReporter` turns
those traces into a provenance graph of Agents, Activities, and Entities that
you can store in any SPADE storage and query like any other SPADE graph.

## How it works

Agents export OpenTelemetry spans over OTLP to an OpenTelemetry Collector. The
collector's `file` exporter writes each export batch as one line of OTLP-JSON to
a named pipe. SPADE's `OpenInferenceReporter` reads the other end of the pipe,
decodes the spans, and emits provenance vertices and edges into whichever
storage(s) you have added.

```
  agent (Strands, …)                      SPADE
  ── OTLP/HTTP :4318 ─▶  OTel Collector  ─────────────▶  OpenInferenceReporter ─▶ storage
                        (file exporter)   named pipe        (maps spans to PROV)   (Graphviz,
                                          traces.pipe                               Neo4j, …)
```

Each span becomes an Activity; the payloads that flow through it (prompts,
completions, tool arguments and results, retrieved documents) become Entities
linked by `Used` and `WasGeneratedBy` edges; the span tree becomes
`WasInformedBy` edges; and an `invoke_agent` span additionally yields an Agent
vertex linked by `WasAssociatedWith`. See
[OpenInferenceReporter.md](OpenInferenceReporter.md) for the complete data model.

## Prerequisites

1. A SPADE build, referred to below as `$SPADE_HOME`.
2. An OpenTelemetry Collector.
3. An agent instrumented with OpenInference, exporting OTLP traces to the
   collector.
4. A filesystem path for the named pipe.

### Collector configuration

Point the collector's `file` exporter at the pipe. A minimal traces pipeline:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 0.0.0.0:4318
exporters:
  file:
    path: /var/lib/otel_output/traces/traces.pipe
service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [file]
```

## Setup

### 1. Compile the reporter into SPADE

```
cp reporter/AgentReporter.java  $SPADE_HOME/src/spade/reporter/
cp reporter/OpenInferenceReporter.java   $SPADE_HOME/src/spade/reporter/
cp cfg/spade.reporter.AgentReporter.config  $SPADE_HOME/cfg/

cd $SPADE_HOME
javac -cp "build:lib/*" -sourcepath src -d build \
  src/spade/reporter/AgentReporter.java \
  src/spade/reporter/OpenInferenceReporter.java
```

### 2. Start SPADE

```
./bin/spade start
```

### 3. Add a storage

Add whichever storage you want the provenance written to. The simplest for a
first run is Graphviz, which writes a `.dot` file:

```
-> add storage Graphviz output=/tmp/agentic_provenance.dot flushAfterBytes=1
```

Other storages (see [Viewing the provenance](#viewing-the-provenance) for how to
read them back):

```
-> add storage Neo4j database=spade.graph
-> add storage PostgreSQL database=spadedb
-> add storage Quickstep
```

### 4. Add the reporter

The reporter's argument is the pipe path. If the pipe does not exist, the
reporter creates it.

```
-> add reporter OpenInferenceReporter /var/lib/otel_output/traces/traces.pipe
```

### 5. Start the collector so it attaches to the pipe

**Order matters:** the reporter must be reading the pipe *before* the collector
opens it for writing. If the collector starts first, it silently creates a
regular file at the pipe path instead of opening the pipe. Start (or restart)
the collector now that the reporter has created the pipe.

## Running an agent workload

Run any OpenInference-instrumented agent with its OTLP exporter pointed at the
collector (`OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://127.0.0.1:4318/v1/traces`).
As the agent runs, its spans flow through the collector and pipe into the
reporter, which emits the provenance graph into the storage(s) you added.

Set `OTEL_SEMCONV_STABILITY_OPT_IN=gen_ai_tool_definitions` in the agent's
environment so message content is captured; without it the spans carry no
payloads and the graph has Activities but no Entities.

## Viewing the provenance

### Graphviz

Graphviz buffers its output. Detach the storage to flush the buffer to disk,
then render:

```
-> remove storage Graphviz
```

```
dot -Tpng /tmp/agentic_provenance.dot -o graph.png
```

### Neo4j, PostgreSQL, Quickstep

Read the graph back through SPADE's query client. First enable the query
interface on the running kernel:

```
-> add analyzer CommandLine
```

Then launch the client and dump the whole stored graph to a `.dot` file (replace
`Neo4j` with `PostgreSQL` or `Quickstep` as appropriate):

```
./bin/spade query
```

```
-> set storage Neo4j
-> export > /tmp/agentic_provenance.dot
-> dump all $base
```

`export >` redirects the *next* command's output to the file, so it must
immediately precede `dump all $base`.

## Data model

The full mapping — every span kind, annotation key, and edge — is documented in
[OpenInferenceReporter.md](OpenInferenceReporter.md). In brief:

* **Agent** — emitted for `AGENT` spans; identified by agent `name` +
  `service.name`, so the same agent across runs is one vertex.
* **Activity** — one per span, annotated with `span.kind`, `name`,
  `startTime`/`endTime`, `status`, and kind-specific detail (model, token
  counts, tool name, …). Errors add `error.type`/`error.message`.
* **Entity** — one per payload item (message, tool argument/result, document,
  …), carrying `value` (truncated at `maxPayloadLength`), `value.hash`, and
  `value.size`. Identical content within a trace deduplicates to one vertex, so
  content flow is visible as shared edges.
* **Edges** — `WasInformedBy` (span parent→child), `Used` (activity consumed an
  entity, with a `role`), `WasGeneratedBy` (entity produced by an activity),
  `WasAssociatedWith` (agent-invocation activity → its Agent).
