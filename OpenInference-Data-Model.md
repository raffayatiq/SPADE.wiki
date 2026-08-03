# OpenInferenceReporter provenance

The OpenInferenceReporter ingests OpenTelemetry spans emitted by agentic
frameworks instrumented with [OpenInference](https://github.com/Arize-ai/openinference)
semantic conventions and maps them to W3C PROV provenance elements.

Spans arrive as OTLP-JSON lines through a named pipe written by an
OpenTelemetry Collector `file` exporter.

## Data Model

| PROV element | Annotation Key | Annotation Value's semantics | Annotation Value's type | Presence |
|---|---|---|---|---|
| **Agent** | name | an Agent vertex is emitted when a span has `openinference.span.kind` = `AGENT`; the name comes from `gen_ai.agent.name` (inside the `metadata` JSON); identity-bearing — the same name across runs deduplicates to one vertex | string | required |
| | service.name | producing application (OTel resource attribute, always present); identity-bearing — disambiguates same-named agents across applications | string | required |
| **Activity** | id | identity `<trace_id>:<span_id>` (an Activity vertex is emitted for every span); used only to construct and deduplicate the graph, not shown on the vertex | string | identity only (not emitted) |
| | span.kind | OpenInference span kind, from `openinference.span.kind`: `AGENT`, `LLM`, `TOOL`, `CHAIN`, `RETRIEVER`, `EMBEDDING`, `RERANKER`, `GUARDRAIL`, `EVALUATOR` | string (enumerated) | required |
| | name | span name (e.g. `chat`, `execute_tool lookup_unit_price`, `invoke_agent <name>`, `execute_event_loop_cycle`) | string | required |
| | startTime | span start as Unix seconds, from `startTimeUnixNano` | floating point | required |
| | endTime | span end as Unix seconds, from `endTimeUnixNano` | floating point | required |
| | status | operation outcome: `unset`, `ok`, `error`; from the span's top-level `status.code` field (0/1/2) — an OTLP span field, not an attribute | string (enumerated) | optional |
| | llm.model_name | emitted when `span.kind` is `LLM` or `AGENT`: model serving the span, from `llm.model_name` | string | required (LLM, AGENT) |
| | llm.system | emitted when `span.kind` is `LLM` or `AGENT`: vendor of the model itself ("the AI product") — whose weights produced the output; semconv values: `openai`, `anthropic`, `cohere`, `mistralai`, `vertexai` (frameworks may emit others, e.g. Strands stamps `strands-agents`) | string | optional (LLM, AGENT) |
| | llm.provider | emitted when `span.kind` is `LLM` or `AGENT`: hosting provider serving the request — whose infrastructure the data transited; differs from `llm.system` for third-party hosting (e.g. Anthropic model on `aws` Bedrock, OpenAI model on `azure`); semconv adds `azure`, `aws`, `google`, `groq`, `together`, `fireworks`, ... to the vendor values | string | optional (LLM, AGENT) |
| | llm.token_count.prompt / .completion / .total | emitted when `span.kind` is `LLM` or `AGENT`, from `llm.token_count.*`: `.prompt` = tokens in everything sent *to* the model (system prompt, conversation history, tool definitions, user message); `.completion` = tokens the model generated in response; `.total` = sum of the two. On `AGENT` spans these are aggregates across all of that agent invocation's LLM calls | integer | optional (LLM, AGENT) |
| | llm.invocation_parameters | emitted when `span.kind` is `LLM`: request parameters (temperature, max_tokens, top_p, ...), JSON string from `llm.invocation_parameters` | string (JSON) | optional (LLM) |
| | llm.cost.prompt / .completion / .total | emitted when `span.kind` is `LLM`: request cost in USD, from `llm.cost.*` | floating point | optional (LLM) |
| | tool.name | emitted when `span.kind` is `TOOL`: name of the invoked tool, from `tool.name` | string | required (TOOL) |
| | tool.description | emitted when `span.kind` is `TOOL`: tool's declared description, from `tool.description` | string | optional (TOOL) |
| | embedding.model_name | emitted when `span.kind` is `EMBEDDING`: embedding model, from `embedding.model_name` | string | optional (EMBEDDING) |
| | embedding.invocation_parameters | emitted when `span.kind` is `EMBEDDING`: request parameters (encoding format, dimensions, ...), JSON string from `embedding.invocation_parameters` | string (JSON) | optional (EMBEDDING) |
| | reranker.model_name / reranker.top_k | emitted when `span.kind` is `RERANKER`: reranker model and cutoff, from `reranker.model_name` / `reranker.top_k` | string / integer | optional (RERANKER) |
| | — | `RETRIEVER`, `CHAIN`, `GUARDRAIL`, and `EVALUATOR` spans carry no kind-specific Activity annotations: everything distinctive about them (retrieved documents, evaluated content) is payload and maps to Entities | — | — |
| | error.type / error.message | emitted when the span carries an `exception` event (OTel convention: an entry in the span's `events` array with `name` = `"exception"` and attributes `exception.type`, `exception.message`); `error.type` is the exception class (e.g. `TimeoutError`), `error.message` the human-readable cause; typically accompanies `status` = `error`. The `exception.stacktrace` attribute is deliberately not copied (size) | string | optional |
| **Entity** | id | identity `<trace_id>:<hash>` — one Entity per distinct payload within a trace, deduplicating identical content across the trace's activities; used only to construct and deduplicate the graph, not shown on the vertex | string | identity only (not emitted) |
| | value | the entity's payload (text or JSON), truncated at `maxPayloadLength` (default 4096); one Entity per source item. What function it served is carried by the `Used` / `WasGeneratedBy` edge role, not the key. Sourced per span kind: LLM/AGENT input messages `llm.input_messages.<i>.message.content` (Used — `input`, or `system_prompt`/`tool_result` by message role) and output messages `llm.output_messages.<i>.message.content` (WasGeneratedBy — `output`); TOOL arguments `tool.parameters` (Used — `tool_arguments`) and result `output.value` (WasGeneratedBy — `tool_result`); RETRIEVER `retrieval.documents.<i>.document.content` (Used — `document`); RERANKER `reranker.query` (Used — `input`); EMBEDDING `embedding.embeddings.<i>.embedding.text` (Used — `input`) | string | optional |
| | value.hash | SHA-256 of the full untruncated payload (the `value` before truncation) | string (hex) | required |
| | value.size | full payload size in bytes | long integer | required |
| | mime_type | payload format (`text/plain`, `application/json`), from the source's mime attribute where available | string | optional |
| | document.id / document.score / document.metadata | for document entities (RETRIEVER / RERANKER): identity, relevance score, and metadata (JSON dictionary string, e.g. `{"title": ...}`), from `document.*` | string / floating point / string (JSON) | optional |
| | dimensions | for embedding-vector entities (from `embedding.embeddings.<i>.embedding.vector`, `WasGeneratedBy` with role `output`): vector length; the floats themselves are never stored — only `value.hash`, `value.size`, and this count | integer | optional (EMBEDDING) |
| **WasAssociatedWith** (Activity → Agent) | — | emitted only for Activities corresponding to `AGENT` spans: the agent-invocation Activity is associated with its Agent vertex; all other Activities reach their Agent transitively through the WasInformedBy tree | — | required (AGENT) |
| **WasInformedBy** (Activity → Activity) | — | the span parent-child relationship: a child span's Activity was informed by its parent span's Activity, from `parent_span_id` | — | required |
| **Used** (Activity → Entity) | role | the function the entity served in this usage: `input`, `system_prompt`, `tool_arguments`, `tool_result`, `document` | string (enumerated) | required |
| | time | when the activity consumed the entity (Unix seconds) | floating point | optional |
| **WasGeneratedBy** (Entity → Activity) | role | the function the entity served in this generation: `output`, `tool_result`, `document` | string (enumerated) | required |
| | time | when the entity was produced (Unix seconds) | floating point | optional |

## Notes

1. **Activity vs. Entity division:** Activity annotations describe *how the
   operation ran* (model, parameters, token counts, cost, tool identity,
   outcome); the data that *flowed through* the operation (prompts,
   completions, tool arguments, tool results, retrieved documents) is never
   an Activity annotation — it becomes Entity vertices connected by Used /
   WasGeneratedBy edges. For example, `tool.parameters` (the arguments
   payload) is an Entity source while `tool.name` is an Activity annotation.
   OpenInference records the same payload twice on a span: once as per-item
   attributes (`llm.input_messages.<i>.message.content`,
   `retrieval.documents.<i>.document.content`, ...) and once as a single
   combined attribute (`input.value` / `output.value`) that re-serializes the
   whole input or output into one string. Only the per-item form is mapped —
   one Entity per message, document, or embedded item — since mapping both
   would store the same content twice. The payload lands in a single `value`
   annotation, and the function it served is carried by the edge role.
2. **Payload truncation:** the `value` annotation is truncated at
   `maxPayloadLength`, set in the base reporter's config file
   (`cfg/spade.reporter.AgentReporter.config`, shipped value 4096) and
   overridable per subclass in `cfg/spade.reporter.<SubclassName>.config`;
   `value.hash` and `value.size` always describe the full untruncated payload,
   so identity and size are exact even when the stored value is clipped.
3. **Identity and deduplication:** every vertex is identified by a hash that
   is not itself shown in the graph. Activities are identified by
   `<trace_id>:<span_id>` and Entities by `<trace_id>:<hash>` (both
   MD5-hashed before construction, so no `id` annotation is emitted), and a
   re-ingested span hashes to the same vertex and deduplicates in storage.
   Agent vertices are content-hashed over their annotations: `name` and
   `service.name` are identity-bearing, so the same agent across runs is one
   vertex — and no run-varying annotation may be added to an Agent, or its
   identity fragments.
4. **Entity deduplication trade-off:** Entity identity is content-scoped
   *within* a trace, so the same payload appearing at several activities is
   one vertex with several edges — making content flow visible in the graph
   topology. Two consequences: identical outputs produced by
   different activities in one trace share an Entity with multiple
   WasGeneratedBy edges; and identity is not global — the same content in
   different traces is different entities.
