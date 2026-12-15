# Trial notes: Case B (fill in during the trial)

- Date and start time: 2026-12-15, 10:08 UTC
- End time / total time spent: stopped at 10:09 UTC, about 1 minute. The trial ended at step 1 of the brief.
- How Rubber Duck was used (Chat on rubberduck.com / MCP in Claude Code): MCP in Claude Code (cloud session) was the intended route. Rubber Duck was never reached.
- Setup problems, if any (step and exact error):
  - Step 1, "Confirm the Rubber Duck MCP tools are available": failed.
  - The session has no tools from `rubberduck-codebase-intelligence` or `rubberduck-semantic-intelligence`. A tool search for `rubberduck` returned exactly: `No matching deferred tools found`.
  - The `mcp.json` I supplied was only an uploaded file. It is not registered as an MCP configuration for this session, and the repository has no `.mcp.json`.
  - `RUBBERDUCK_TOKEN`, which that config needs for its `Authorization: Bearer ${RUBBERDUCK_TOKEN}` header, is not set in the session environment.
  - The network is not the blocker: an unauthenticated MCP `initialize` POST to `https://codebase.rubberduck.com/mcp` and to `https://semantic.rubberduck.com/mcp` each returned HTTP 401, so both hosts are reachable and are asking for credentials.
  - Repository state was fine: the checkout is at `a7ad033dacfda11c19ffbc3a276e325f1de6d9d5`.

## 1. What I asked
Nothing was sent to Rubber Duck. The question I intended to ask was:

"In agent mode, given a workspace question, I expect the agent to call a tool (for example document retrieval) and answer from the result. Instead I see an answer produced with no tool call. Trace where the tool call is decided, and give me two explanations I could distinguish."

## 2. What Rubber Duck answered
- Files and lines it cited: none, no answer was obtained.
- Explanation 1: none.
- Explanation 2: none.
- Paths it said it could not resolve: none.

## 3. What I checked myself
- File and condition I opened: none. The brief says not to substitute my own analysis when the tools are missing, so no source file was read.
- Was the citation correct? (yes / partly / no): not applicable, there was no citation to check.
- The check that distinguishes the two explanations: not reached.

## 4. Result against my success criterion
Unable to assess. The trial was blocked at setup before any question reached Rubber Duck, so there is no evidence either way about whether it can localize the tool-call decision.

## 5. What I still had to do myself
- Solved by Rubber Duck: nothing.
- Solved manually or with other tools: nothing on the question itself. Only the setup diagnosis above (tools absent, token absent, hosts reachable with 401).
- Still unresolved: the whole of Case B, that is, where the tool call is decided, the two explanations, and the distinguishing check.

## 6. Compared with my usual workflow (reading logs and code by hand)
- Where it saved effort: not observed.
- Where it added steps or confused me: connecting it was the obstacle. Having an `mcp.json` file in hand did not make the tools available in a cloud session, and nothing signalled that until the tools were looked for.
- What I would actually use it for: cannot say from this trial.

## 7. What would have helped me finish or verify
- The two Rubber Duck MCP servers attached to the session as connectors (or through a project `.mcp.json`) before the session starts.
- A Rubber Duck token made available to the session, since both endpoints answer 401 without one.
- Setup instructions that cover a cloud Claude Code session specifically, and a way to confirm the connection (and that the repository at `a7ad033` is indexed) before starting the timed trial.

## 8. What carries over to my own RAG problem
- Observed here: only a setup finding. In this environment the MCP route needs the servers and the token configured ahead of the session.
- Still untested on my original problem: everything about Rubber Duck's analysis, including localization, the quality of its citations, and whether its explanations can be told apart.
