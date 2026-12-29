# Findings: CopilotKit docs, Agno + Angular

Open doc defects for https://docs.copilotkit.ai/angular/agno (Angular pages), found by following each page verbatim in this harness. Numbers are stable IDs (code cites `FINDINGS.md #N`); gaps are removed findings. Every dev blocker below was probed twice on 2026-12-29.

Stack: `@copilotkit/angular` 0.7.0, `@copilotkit/runtime` 1.93.2 (`@copilotkit/core` 1.93.2), `@ag-ui/client` 1.0.9 (1.0.5 in `frontend-headless/`), `@angular/core` 22.3.4, zod 4.6.7 · `agno` 3.3.6 (`AgentOS` + `AGUI` interface), `ag-ui-protocol` 1.0.1, FastAPI 0.170.1, uvicorn 0.58.0, model gpt-6-luna · Node 24.21.0, npm 12.2.0, Python 3.13.15 (uv) · Microsoft Windows 11 Home Single Language · docs snapshot 2026-11-30, unchanged on 2026-12-29. CI installs npm `latest` CopilotKit / AG-UI each run (`VERSIONS.md`).

## Dev blockers (seen with `ng serve` and normal use of the page)

### [Open Generative UI](https://docs.copilotkit.ai/angular/agno/generative-ui/open-generative-ui)
**#8 Only the frontend provider is shown; nothing lets the agent produce sandboxed UI.**
- **Doc:** the whole page is one `app.config.ts`: `provideCopilotKit({ runtimeUrl: "/api/copilotkit", openGenerativeUI: { sandboxFunctions: [setDashboardFilter] } })`, then "Generated code runs in a sandboxed iframe without same-origin access."
- **Result:** the runtime step is missing. The Agno React page has it ("Turning on Open Generative UI takes one flag in the runtime", then "Set `openGenerativeUI` on your `CopilotRuntime`", which adds `OpenGenerativeUIMiddleware` to the agents); the Angular page never mentions it. Following the Angular page alone, no sandboxed UI renders: the agent answers in text, "I can’t make these chat buttons interactive here" (2 of 2 probes, 2026-12-29).

### [Shared State](https://docs.copilotkit.ai/angular/agno/shared-state)
**#15 The agent never sees state written with `agent.setState`, and no Agno code shows how it would.**
- **Doc:** "Click **Mark high priority**, then ask the agent for the current priority. It answers "high"." The page shows only the Angular side (`WorkspaceComponent`, `agent.setState({ ...current, priority })`); no Agno agent code reads the state.
- **Result:** the workspace shows `Priority: high`, but asked "What is the priority set to right now?" the agent answers "I’m not sure which priority you mean. What item, task, or system are you asking about?" On other runs it makes a value up: "The priority is set to 6.", "The current priority is P2." 2 of 2 runs failed on 2026-12-23 and again on 2026-12-29, no console or network errors.
- **Cause:** Agno's AGUI interface keeps the client state as `session_state`, which reaches the model only with `add_session_state_to_context=True` on the `Agent` (default `False`). The page never mentions it.

### [Sub-agents](https://docs.copilotkit.ai/angular/agno/multi-agent/subagents)
**#13 The Angular delegation log is a class fragment; the only full frontend on the page is React.**
- **Doc:** "Read the selected agent's state through `injectAgentStore`, derive the delegations with `computed`, and register one typed renderer for each sub-agent tool", then a fragment of a Showcase class: `readDelegations(this.agentStore().state())`, `registerRenderToolCall(subAgentRendererConfig(name))`, `private registerSubAgent(name: SubAgentName)`, `if (this.feature === "subagents")`. The Code tab has the Agno agent (`subagents.py` with the supervisor `agent`, and a showcase `agent_server.py`), but its frontend files are `page.tsx`, `delegation-log.tsx` and a Next.js `route.ts`.
- **Result:** `readDelegations`, `subAgentRendererConfig`, `SubAgentName`, `this.agentId` and `this.feature` are never defined, so the Angular snippet doesn't compile as given and the page's main feature, the live delegation log, has to be written by hand for Angular. The Code tab's `agent_server.py` also says "Agno's stock AGUI router (`agno.os.interfaces.agui`) does NOT emit `StateSnapshotEvent` events back to the client", so a UI never sees `session_state` changes, and mounts its own state-aware route; the page text never mentions it.
- **Harness:** the Code tab's `subagents.py` (verbatim, `backend/src/agents/subagents.py`) served by a stock `AGUI(agent=..., prefix="/subagents")` mount, and a HARNESS delegation log in `subagents-chat.component.ts`; the verbatim snippet is kept in `frontend/doc-verbatim/multi-agent-subagents/`.

### [Tool Call Rendering](https://docs.copilotkit.ai/angular/agno/generative-ui/tool-rendering)
**#16 The weather card shows the app's HTML: `/api/weather` is never provided.**
- **Doc:** the handler calls ``fetch(`/api/weather?city=...`)``; "The weather card shows "Loading weather for Paris", then the city and the tool result."
- **Result:** the card's result is `<!doctype html> <html lang="en"> ...` (the dev server's `index.html`), and the agent says "I couldn’t retrieve the current weather for Paris—the weather service returned an error." (2 of 2 probes, 2026-12-29). The page never says the reader must build this endpoint.

### [MCP Apps](https://docs.copilotkit.ai/angular/agno/generative-ui/mcp-apps)
**#17 Only the frontend provider is shown; no MCP server or runtime setup is given, so no app can render.**
- **Doc:** "Add `provideMCPApps()` from `@copilotkit/angular/mcp-apps` when an MCP server returns an interactive app resource." The page shows only `provideMCPApps()`; the MCP server and the runtime's `mcpApps` config are never mentioned.
- **Result:** no app renders; the agent answers in text, "I can’t open an interactive app from an MCP server in this chat." (2 of 2 probes, 2026-12-29).

## Minor notes

- **#18** Components and surfaces: step 2's `chat({...})` passes no `threadId`; with `@tanstack/ai` 1.16.0 every run throws "chat() needs a threadId". `npx tsx server.ts` also fails first in an Angular CLI app (`ERR_PACKAGE_PATH_NOT_EXPORTED`: `@tanstack/ai` is ESM-only and the app's `package.json` has no `"type": "module"`). Step 3, on an existing runtime, is not affected.
- #6 A2UI: the page says a catalog is required, but `productCatalog` is never defined; `fixedDefinitions` uses an undefined `dynamicString` and has no imports, and no Angular component is shown for any of its entries. The page's `import { z } from "zod"` fails under `ng serve` when the app has Zod 4 (`TS2740: Type 'ZodObject<...>' is missing the following properties ... _cached, _getCached, _parse`), because `A2UICatalogDefinitions` in `@copilotkit/angular` 0.7.0 is typed on Zod 3. In the optional web components snippet, `AcmeBadge` and `PanelComponent` are never defined. ADDED: `productCatalog` (`features/a2ui/product-catalog.ts`, the page's `fixedDefinitions` with one minimal component per entry), `dynamicString = DynamicStringSchema`, and `z` from the package's Zod 3 copy. With them the flight card renders.
- #1 Quickstart: "Connect the selected agent backend" is only a callout ("Continue with the selected backend's Copilot Runtime guide"); no Agno agent, agent server or start command is shown for Angular, and the linked Copilot Runtime guide has only a Next.js route. The harness uses the Agno quickstart's `main.py` (`Agent` + `AgentOS(interfaces=[AGUI(agent=agent)])`) and a Node `createCopilotNodeListener` runtime with an `HttpAgent` to `/agui`.
- Quickstart: `HttpAgent` comes from `@ag-ui/client`, which the install step never adds; AgentOS also needs `python-multipart`, which no install step adds.
- Frontend Tools, Human-in-the-loop, WebMCP: an Agno agent needs a `db` on the `Agent` for frontend tools ("Frontend tool resume requires a database" without one); no Angular page says so. The harness agent has `db=SqliteDb(...)`.
- Prebuilt Components: the page's `AppComponent` mounts `copilot-popup` and `copilot-sidebar` together; both launchers sit on the same spot, so "Click the popup launcher button" opens the sidebar.
- Prebuilt Components, Headless Threads: `agentId="support"` is used without saying it must be registered in the runtime.
- Voice: the "Voice backend setup" link opens the generic /voice page, whose backend is a Next.js route only; `@copilotkit/voice` has no install step.
- Threads Drawer, Headless Threads: the pages never say the thread list needs a CopilotKit Intelligence runtime or where its key goes; `selectedThreadId` is never defined.
- Frontend Tools: no imports; `BackgroundToolArgs` and `resolveGradient` are never defined.
- Components as Tools: no imports and no host component; the card has no styles.
- MCP Apps, Open Generative UI: `runtimeUrl: "/api/copilotkit"` assumes a same-origin runtime the Angular setup doesn't have.
- Human-in-the-loop: the page never says where `ApprovalToolsService` is provided; its links to "Pausing the Agent for Input" and "Headless Interrupts" open the generic Angular pages, which have no Agno version (`/angular/agno/human-in-the-loop/useInterrupt` redirects back to the overview).
- WebMCP: `searchOrders` is never defined (TS2304).
- WebMCP: "Expose every tool" (page rewritten 2026-12-11) shows the `webmcp: false` example as a React-style `useFrontendTool({...})` call on the Angular page; Angular has `registerFrontendTool`. `deleteOrder` is never defined.
- Authentication: `readSessionToken()` and `verifySession()` are never defined.
- Sub-agents: links to `/angular/agno/shared-state/streaming`, which redirects to the Shared State page.
- Quickstart "Next steps" links drop `/agno` (e.g. `/angular/prebuilt-components`).
- Components and surfaces pages (Agno sidebar, Angular tab): "Your agent must pass the run's tools and context to its model" names only the built-in agent and LangChain (`CopilotKitMiddleware`); nothing is said for Agno. The quickstart Agno agent works unchanged (Agno's AGUI interface forwards the run's tools and context). Tested on the Components page's "Do step 3 only" path with the Agno agent, not the Try it's built-in agent (owner's instruction).
- Components and surfaces pages: Catalogs, Standard catalog, Markdown mode and Adopt from A2UI use `runtimeUrl: "/api/copilotkit"`, which Angular does not serve (the Try it uses `http://localhost:8200/api/copilotkit`); their providers are `providers: [...]` fragments, and Standard catalog uses `provideCopilotKit` without importing it.
- Surfaces: `shopUI` is imported from `./shop-ui` but shown only on the Catalogs page; `ProductRow`, `Product` and `MyFallback` are never defined; the `provideGenerativeUI({...});` snippet ends with `;`, which can't stand inside the providers array.
- State and actions: `shopUI` is split over two `createGenerativeUI` blocks (state + bind, functions + events) that must be merged into one; `CartStore` and the `z` / `createGenerativeUI` imports are never shown; `CartState` and `CartActions` are `@Component({ /* ... */ })` with no template.
- Adopt from A2UI: the `Airport` and `Arrow` renderers are never shown, and `z` is not imported.

## Build-only
