# Trial notes: Case B (fill in during the trial)

- Date and start time: 2026-12-15. First attempt 10:08 UTC (blocked at setup). Second attempt, after the connectors were attached, 10:17 UTC.
- End time / total time spent: second attempt ended about 10:24 UTC, roughly 7 minutes, of which about 2 minutes was Rubber Duck loading the repository. The first attempt took about 1 minute.
- How Rubber Duck was used (Chat on rubberduck.com / MCP in Claude Code): MCP in Claude Code (cloud session), driven by Claude. Both servers were used: semantic intelligence for all analysis, codebase intelligence only for a health check.
- Setup problems, if any (step and exact error):
  - First attempt, step 1: no Rubber Duck tools in the session. A tool search for `rubberduck` returned `No matching deferred tools found`; `RUBBERDUCK_TOKEN` was not set; an unauthenticated request to each endpoint returned HTTP 401. The uploaded `mcp.json` was only a file, not an active configuration.
  - Fixed by attaching the two servers as connectors. They then appeared in the same session without a restart.
  - Second attempt: `discover(action='list_repos')` returned `"repos":[],"count":0` and `get_started` reported `"index_status":{"status":"not_indexed"...}`, so the repository had to be loaded first. `load_code` for the `server` subpath at the pinned commit took 127 seconds and loaded 608 files (`coverage_pct: 100`, `loaded_commit: a7ad033dacfda11c19ffbc3a276e325f1de6d9d5`).
  - `discover(action='recommend')` did offer `localize_and_fix_bug` and `check_code_logic`, but before the load both were `"readiness":"blocked"` with `"no snapshot — create a repository snapshot first"`.
  - `investigate` (the tool that plans its own searches and returns an answer with claims) returned `{"status":"disabled","reason":"investigate runs only in benchmark mode on a server with RUBBERDUCK_PLANNER=1."}`.
  - Semantic search reported `"dense_status":"disabled"` ("dense search is not served on this deployment"), so plain-language search fell back to lexical matching and returned file-level hits only.

## 1. What I asked
The exact question, sent to `investigate` (disabled), to `plan_workflow(task='localize_and_fix_bug')`, and to `analyze_code` on `server/utils/agents/aibitat/index.js`:

"In agent mode, given a workspace question, I expect the agent to call a tool (for example document retrieval) and answer from the result. Instead I see an answer produced with no tool call. Trace where the tool call is decided, and give me two explanations I could distinguish."

Follow-up questions and searches (worded by Claude, not by Rubber Duck):
- Semantic search: "Where does the agent decide whether a tool call is made or skipped for a given model/provider (e.g. Ollama)?"
- Text search across the repo: `supportsNativeToolCalling|functionCall|tool_calls|toolCall`
- Text search and `analyze_code` on `server/utils/agents/aibitat/providers/ollama.js`: "In the Ollama agent provider, which condition decides whether complete() uses native tool calling or falls back to the untooled prompt-based function call, and when does it return a text answer with no tool call?"
- `logic_analysis` (`detect_anomalies` and `simulate_paths`) on the `stream` function of that file.

## 2. What Rubber Duck answered
- Files and lines it cited:
  - Semantic search ranked these files (no lines): `server/models/systemSettings.js`, `server/utils/agents/aibitat/index.js`, `server/utils/agents/aibitat/plugins/websocket.js`, `server/utils/agents/aibitat/providers/ai-provider.js`, `server/utils/agents/index.js`, `server/utils/helpers/chat/responses.js`.
  - The repo-wide text search ranked `providers/ollama.js`, `providers/helpers/tooled.js`, `providers/gemini.js` and `providers/llmman.js` highest.
  - `analyze_code` with my original question on `aibitat/index.js` returned 21 line citations (for example `index.js:8`, `73`, `88-91`) that are matches on the word "tool" (the `ToolReranker` import, `_toolAttachments`, `defaultMaxToolCalls`). Not relevant to the question. The claim was marked "Contested".
  - `analyze_code` on `providers/ollama.js` cited `ollama.js:46`, `74`, `75`, `76`, `79`, `80`, `410`, `478-483`, `496-501` among 37 lines, and showed the source of `supportsNativeToolCalling()` at lines 74-80. Also marked "Contested", with the limitations "search_vertex stopped at its result cap (531 matched)" and "required capability 'compiles' was not verified".
  - Text search in `ollama.js` showed line 410 `const useNative = await this.supportsNativeToolCalling();`, line 412 `if (useNative) {`, line 517 `return { textResponse, functionCall: null, cost: 0, uuid: msgUUID };`, line 520 `// Fallback: UnTooled prompt-based approach via the native Ollama SDK`, line 539 `if (toolCall !== null) {`.
  - `simulate_paths` on `stream` (line 408) listed the branches: `useNative` / `not (useNative)` at line 412, `toolCalls && toolCalls.length > 0` at line 496, `functions.length > 0` at line 527, `toolCall !== null` at line 539, `text` at line 554.
  - `detect_anomalies` on `stream` returned only generic warnings: "20 If nodes — high branch complexity", "14 Compare nodes", "`stream` is async".
- Explanation 1: Rubber Duck did not state one. It returned no prose explanation at any point.
- Explanation 2: Rubber Duck did not state one.
- Paths it said it could not resolve: "25 path(s) did not resolve against the revision manifest, so their identity used normalized path text rather than canonical artifact roles". Graph evidence for the semantic search had `"exact_call_edges":0,"uncertain_edges":40` and no seeds.

The two explanations below were written by Claude from the branch list and source lines Rubber Duck returned. They are not Rubber Duck's words.
- Explanation 1 (native path, model declines): `supportsNativeToolCalling()` returns true, so `stream` takes the `useNative` branch at line 412. The tools are sent to Ollama, the model replies with text and no `tool_calls`, the check at line 496 fails, and line 517 returns `functionCall: null`. The tool call was offered and the model did not take it.
- Explanation 2 (fallback path, no call parsed): `supportsNativeToolCalling()` returns false, so `stream` skips to the UnTooled prompt-based fallback at line 520. The model is asked in the prompt to emit a JSON tool call, `streamingFunctionCall` yields `toolCall === null` (line 539 fails), and the reply is sent as plain text (line 554 onward). Native tool calling was never used for this model.

## 3. What I checked myself
- File and condition I opened: `server/utils/agents/aibitat/providers/ollama.js` at `a7ad033`, read directly from git.
  - Lines 74-81, `supportsNativeToolCalling()`: returns false if `optsOutOfNativeToolCallingViaEnv(this.providerTag)`; otherwise returns the cached `_supportsToolCalling`, or sets it from `capabilities.tools === true`.
  - Lines 410-412: `const useNative = await this.supportsNativeToolCalling();` then `if (useNative) {`.
  - Lines 496, 517, 520, 539, 554: as Rubber Duck showed them.
- Was the citation correct? (yes / partly / no): yes for `ollama.js`. Every line number and line of text checked matched the file at this revision. The citations on `aibitat/index.js` from the first `analyze_code` call were real lines but beside the point.
- Found by direct reading only, not by Rubber Duck:
  - `server/utils/agents/aibitat/providers/ai-provider.js:226-234`: the opt-out is the env var `PROVIDER_DISABLE_NATIVE_TOOL_CALLING`, a comma-separated list of provider tags.
  - `server/utils/AiProviders/ollama/index.js:524-546`: `getModelCapabilities()` sets `tools` from whether Ollama's `show` response lists `"tools"` in `capabilities`. If that call throws, it returns `tools: "unknown"`, which fails the `=== true` test at `ollama.js:79`, so the model silently drops to the fallback and that result is cached on the provider instance.
- The check that distinguishes the two explanations: read the server log for one agent turn. `ollama.js:413-415` logs `OllamaProvider.stream (tooled) - will process this chat completion.` on the native path (explanation 1). `ollama.js:521-523` logs `OllamaProvider.stream - will process this chat completion.` on the fallback path (explanation 2), followed by `No tool call found in the response - will send as a full text response.` when no call was parsed. This check has not been run; no Ollama instance was available in this session.

## 4. Result against my success criterion
Partly.
- Met: I can point to the specific file and condition for the model/provider decision (`ollama.js:79` `capabilities.tools === true`, gating `ollama.js:412` `if (useNative)`), and it was confirmed by reading the source at the pinned revision.
- Met, but not by Rubber Duck: one check that separates the two explanations is named (the two different log lines).
- Not met by the tool: Rubber Duck did not produce the two explanations or the distinguishing check. It supplied the locations and the branch map; the reasoning was done by Claude.
- Not done: nothing was run, so which explanation applies to issue #6345 is still open.

## 5. What I still had to do myself
- Solved by Rubber Duck: ranking `providers/ollama.js` among the top files for the tool-call identifiers; accurate source lines for the capability check and the branch; a complete list of the branch conditions in `stream` with line numbers.
- Solved manually or with other tools: choosing the search terms (`supportsNativeToolCalling` and the others came from Claude, not from the tool); picking `ollama.js` out of the ranked list; narrowing the load to `server/`; turning the branch list into two explanations; following the condition into `ai-provider.js` and `AiProviders/ollama/index.js`; finding the log lines that tell the paths apart.
- Still unresolved: which of the two paths the failing run actually takes; whether the "model output degenerates" part of #6345 belongs to the fallback path; how the same decision looks for providers other than Ollama; the non-streaming `complete()` path, which was not inspected.

## 6. Compared with my usual workflow (reading logs and code by hand)
- Where it saved effort: `simulate_paths` gave every branch condition in a 230-line function with line numbers in one call, which is quicker than reading the function top to bottom. Search results came with the enclosing function and surrounding lines, and all of them were accurate.
- Where it added steps or confused me: the plain-language question got keyword matches rather than an answer (the first `analyze_code` reply was about the word "tool"). Every `analyze_code` claim was labelled "Contested" with no explanation of what was contested. Tool responses were very large (the load status listed 76 file records; one search returned 25 file-level matches plus retrieval metadata). The two workflows named in the brief were "blocked" until the repo was loaded, and the workflow plan was a fixed list of steps with placeholders such as `AUTO_ANALYSIS_ID` and a keyword search for `agent|mode|given|workspace|question`.
- What I would actually use it for: mapping the branches of one known function, and exact-line lookups across a pinned revision. Not for getting from a symptom to a cause without already knowing what to search for.

## 7. What would have helped me finish or verify
- An answer mode that takes the symptom and returns candidate explanations (`investigate` appears to be this, and is disabled on this server).
- Semantic (dense) search enabled, so a question in plain words can find `supportsNativeToolCalling` without the name being known.
- Cross-file call edges: the search reported zero exact call edges, so the link from `ollama.js:78` to `getModelCapabilities()` in another file had to be followed by hand.
- A runtime trace or server log from a failing run. The distinguishing check needs one and none was available.
- Shorter responses, and a plain statement of why a claim is "Contested".

## 8. What carries over to my own RAG problem
- Observed here: the tool is accurate at showing where a decision is made once the right file and identifier are known, and it lists branches well. It did not get from "wrong result with no error" to a cause on its own. A wrong result that slips through here comes down to a silent fallback (`tools: "unknown"` on error, then cached), and Rubber Duck did not flag that; it was found by reading.
- Still untested on my original problem: whether it can localize a silent wrong answer in a retrieval pipeline without a known identifier to search for; behaviour on Python or on my own repository; the `check_code_logic` and `runtime_debug_and_fix` workflows run end to end; whether its graph-based queries (data flow, call chains) work across files.
