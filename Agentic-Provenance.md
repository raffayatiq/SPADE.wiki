### Data Model

`AgenticReporter` transforms OpenTelemetry spans and events into a
[W3C PROV](https://www.w3.org/TR/prov-overview/) representation.

The reporter supports OpenTelemetry GenAI telemetry through a common semantic mapping, with additional normalization to accommodate differences in framework-specific attributes and vocabularies. The following agentic frameworks have been tested and verified to be supported:

* AWS Strands
* Google Agent Development Kit (ADK)
* OpenAI Agents SDK
* Microsoft Agent Framework
* OpenHands
* OpenClaw
* LangGraph and LangChain through LangSmith OTLP telemetry
* AG2
* Claude Agent SDK

|W3C PROV element|Annotation Key|Annotation Value's semantics|Annotation Value's type|Presence|
|---|---|---|---|---|
| | | | | |
|_Activity_| | | | |
| |`type`|provenance element type|string (as enumerated)|required|
| |`name`|OpenTelemetry span name|string|required|
| |`activity.kind`|activity classification; can be one of:<br>`INFERENCE` - model inference<br>`EMBEDDING` - embedding operation<br>`RETRIEVAL` - retrieval operation<br>`TOOL` - tool execution<br>`AGENT_CREATE` - agent creation/configuration<br>`AGENT` - agent invocation<br>`WORKFLOW` - workflow invocation<br>`PLAN` - planning operation<br>`FETCH_RESPONSE` - retrieval of an existing response<br>`MEMORY` - memory operation<br>`UNKNOWN` - absent or unrecognized operation|string (as enumerated)|required|
| |`startTime`|span or event start time in Unix seconds|floating point|required when available|
| |`endTime`|span or event end time in Unix seconds|floating point|required when available|
| |`status`|OpenTelemetry span outcome; can be `ok` or `error`|string (as enumerated)|optional|
| |`operation.name`|semantic operation: either a native `gen_ai.operation.name` value or a normalized semantic name|string|optional|
| |`provider`|model, service, or agent provider|string|optional|
| |`conversation.id`|identifier grouping operations in a conversation|string|optional|
| |`workflow.name`|workflow name|string|optional|
| |`agent.id`|agent identifier|string|optional|
| |`agent.name`|agent name|string|optional|
| |`agent.version`|agent implementation version|string|optional|
| |`agent.description`|agent description|string|optional|
| |`tool.name`|tool name|string|optional|
| |`tool.call.id`|identifier correlating an authored tool call with execution|string|optional|
| |`tool.description`|reported tool description|string|optional|
| |`tool.type`|reported tool category|string|optional|
| |`request.model`|requested model identifier|string|optional|
| |`response.model`|model identifier returned by the provider|string|optional|
| |`response.id`|provider response identifier|string|optional|
| |`request.previous_response.id`|identifier of the response explicitly continued by this operation|string|optional|
| |`response.status`|provider response status|string|optional|
| |`response.finish_reasons`|reported completion reason or reasons|string or JSON array encoded as a string|optional|
| |`output.type`|requested or reported output form|string|optional|
| |`request.choice.count`|requested number of candidates|integer encoded as a string|optional|
| |`request.seed`|sampling seed|integer encoded as a string|optional|
| |`request.temperature`|sampling temperature|number encoded as a string|optional|
| |`request.top_p`|nucleus-sampling threshold|number encoded as a string|optional|
| |`request.top_k`|top-k sampling threshold|integer encoded as a string|optional|
| |`request.max_tokens`|maximum generated token count|integer encoded as a string|optional|
| |`request.stop_sequences`|requested stop sequence or sequences|string or JSON array encoded as a string|optional|
| |`request.frequency_penalty`|frequency penalty|number encoded as a string|optional|
| |`request.presence_penalty`|presence penalty|number encoded as a string|optional|
| |`request.reasoning.level`|requested reasoning level|string|optional|
| |`request.encoding_formats`|requested output or embedding encoding formats|string or JSON array encoded as a string|optional|
| |`embeddings.dimension.count`|reported embedding dimension count|integer encoded as a string|optional|
| |`conversation.compacted`|whether conversation compaction was reported|boolean encoded as a string|optional|
| |`prompt.name`|prompt-template name|string|optional|
| |`prompt.version`|prompt-template version|string|optional|
| |`data_source.id`|retrieval data-source identifier|string|optional|
| |`retrieval.top_k`|requested maximum retrieval-result count|integer encoded as a string|optional|
| |`memory.store.id`|memory-store identifier|string|optional|
| |`memory.record.id`|memory-record identifier|string|optional|
| |`memory.record.count`|reported memory-record count|integer encoded as a string|optional|
| |`error.type`|reported or defensibly interpreted failure category|string|optional|
| |`evaluation.name`|evaluation or metric identity|string|required for an evaluation Activity|
| |`evaluation.score.value`|reported evaluation score|number or scalar encoded as a string|optional; evaluation Activity only|
| |`evaluation.score.label`|reported categorical evaluation result|string|optional; evaluation Activity only|
| |`evaluation.explanation`|reported evaluation explanation|string|optional; evaluation Activity only|
| | | | | |
|_Agent_| | | | |
| |`type`|provenance element type|string (as enumerated)|required|
| |`provider`|provider namespace for the agent identity|string|optional|
| |`agent.id`|agent identifier; preferred identity when available|string|required if `agent.name` is absent|
| |`agent.name`|agent name used as identity when no identifier is available|string|required if `agent.id` is absent|
| |`service.name`|service namespace used to disambiguate name-based agent identity|string|required for name-based identity|
| | | | | |
|_Entity_| | | | |
| |`type`|provenance element type|string (as enumerated)|required|
| |`value.hash`|SHA-256 digest of the complete canonical payload|string|required|
| |`value.size`|byte length of the complete canonical payload|long integer|required|
| |`value`|stored payload; may be complete or truncated according to `payloadStorage` and `maxPayloadLength`|string|optional; omitted with `payloadStorage=hash_only`|
| |`scope`|semantic identity scope used where equal bytes represent different abstraction levels, such as `tool_call`, `tool_definition`, `retrieval_result`, `memory_search_result`, `forwarded_output`, or `fetched_response`|string (as enumerated)|optional|
| | | | | |
|_WasAssociatedWith_| | | | |
| |`type`|provenance relation type|string (as enumerated)|required|
| | | | | |
|_WasInformedBy_| | | | |
| |`type`|provenance relation type|string (as enumerated)|required|
| |`relation`|reason the informed Activity depends on the informing Activity; can be:<br>`response_continuation` - current operation continues a prior response<br>`fetched_response` - operation fetches an existing response<br>`evaluated_response` - evaluation assesses a resolved response<br>`delegated_from` - validated delegation crosses a trace boundary|string (as enumerated)|optional; absent on an ordinary OTLP parent relation|
| |`request.previous_response.id`|identifier establishing a response-continuation dependency|string|optional; only for `response_continuation`|
| |`response.id`|identifier establishing a fetched-response dependency|string|optional; only for `fetched_response`|
| |`source`|name of the telemetry field containing the response identifier used to link the two Activities|string|optional; only for `response_continuation`, `fetched_response`, or `evaluated_response`|
| | | | | |
|_Used_| | | | |
| |`type`|provenance relation type|string (as enumerated)|required|
| |`role`|semantic role of the consumed Entity; can include:<br>`system_instruction`, `input`, `tool_definition`, `tool_arguments`, `tool_call`, `tool_call_response`, `retrieval_query`, `memory_query`, `memory_record`, `prompt_variable`, server-tool roles, and compaction roles|string (as enumerated)|required|
| |`time`|Activity start time, representing when consumption began, in Unix seconds|floating point|required|
| | | | | |
|_WasGeneratedBy_| | | | |
| |`type`|provenance relation type|string (as enumerated)|required|
| |`role`|semantic role of the generated or returned Entity; can include:<br>`output`, `reasoning`, `tool_call`, `tool_call_arguments`, `tool_result`, `forwarded_output`, `fetched_response`, `retrieval_result`, `memory_search_result`, `evaluation_result`, server-tool roles, and compaction roles|string (as enumerated)|required|
| |`time`|Activity end time, representing generation or return time, in Unix seconds|floating point|required|
| | | | | |
|_WasDerivedFrom_| | | | |
| |`type`|provenance relation type|string (as enumerated)|required|
| |`role`|semantic derivation kind; can be `forwarded_output`, `fetched_response`, `retrieval_document`, or `memory_record`|string (as enumerated)|required|
| | | | | |

**NOTES**:

* **Data-use and generation edges:** `Used` and `WasGeneratedBy` contain
  `type`, `role`, and `time`. Enable `reportInternals` to add occurrence
  positions, message metadata, tool identifiers, and source evidence.
* **Agent association edges:** `WasAssociatedWith` contains only `type`.
  Stable agent identity remains on the Agent vertex. Enable `reportInternals`
  to add the identity policy and available agent description metadata.
* **Activity dependency edges:** An ordinary parent-span `WasInformedBy` edge
  contains only `type`. When Activities are linked by matching response
  identifiers or reported cross-trace parent metadata, the edge also contains
  `relation` to identify the dependency as response continuation, response
  fetching, evaluation, or delegation. Response-based edges may additionally
  contain the matching response identifier and the name of its telemetry field.
* **Entity derivation edges:** `WasDerivedFrom` contains `type` and `role`.
  Enable `reportInternals` to add occurrence, source, tool, retrieval, memory,
  and media details.
* **Payload storage:** `payloadStorage` and `maxPayloadLength` control whether
  and how much of `value` is stored. `value.hash` and `value.size` always
  describe the complete payload.
