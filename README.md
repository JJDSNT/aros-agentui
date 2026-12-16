# AROS AgentUI

Research laboratory for agentic and generative user interaction in AROS Sapience.

**Status (2026-12-16): research laboratory only; no production implementation mandate.** A2UI is the normative design reference for the native generative UI infrastructure; AG-UI client-side interaction is complementary. No implementation, toolkit selection, shared core, ABI, language or dependency is approved.

## Mission: research laboratory, not an implementation project

Owner direction (2026-12-16): AROS AgentUI exists to answer open questions about agentic and generative user interaction for AROS Sapience. Its primary deliverables are research findings, comparative evidence, reproducible experiments and architectural recommendations, not production code, a library, a framework or a particular application. Experimental code is a means of investigation, not a commitment to product development.

AG-UI is the established interaction contract for the Agents Express integration scenario. Its endpoint can serve multiple compatible consumers; the laboratory investigates what should come next without reopening the existing Agents Express or full agents.library roadmaps. Do not assume that one visual experience, toolkit, renderer or application must serve every use case.

Investigate distinct and potentially complementary interaction paradigms: delegated work and task supervision (OpenFuse), proactive interaction (OpenDuet), persistent personal agents (OpenDots), adaptive visual presentation (OpenIntelligentUI), and shared application infrastructure (OpenBot). Compare these with CopilotKit itself to distinguish reusable frontend mechanisms from application-specific experience, backend behavior and dependencies. Treat project descriptions and architectural correspondences as hypotheses until verified against pinned source and runnable examples. References: [OpenBot](https://github.com/CopilotKit/OpenBot), [CopilotKit](https://github.com/CopilotKit/CopilotKit), [OpenFuse](https://github.com/CopilotKit/openfuse), [OpenDuet](https://github.com/CopilotKit/OpenDuet), [OpenIntelligentUI](https://github.com/CopilotKit/OpenIntelligentUI).

Research dimensions include user experience, common and specialized responsibilities, protocol composition (AG-UI, A2UI, MCP Apps), reuse, native and Web rendering, integration, security and resource costs. First observe existing experiences in their supported environments; then investigate compatibility with the AROS AG-UI endpoint and candidate renderers as available. Compare independent experiments without forcing a shared graphical abstraction or a single user experience.

Research outputs should record sources and versions, observed versus inferred behavior, reproducible fixtures, screenshots or recordings where useful, dependencies, limitations, negative results, unresolved questions and evidence-based alternatives. Recommendations may include reuse without a new AgentUI library, multiple complementary solutions, selective native development, or deferring a capability. A successful proof of concept does not authorize production implementation.

Success is measured by the quality of answers and reduction of architectural uncertainty, not by code volume or implementation milestones. All subsequent candidate architectures, experimental sequences and research agenda entries in this README are investigative, not delivery commitments. Any future implementation roadmap, dependency selection or change to another Sapience project's roadmap requires a separate owner decision.

## Scope

- Native generative interfaces: declarative composition, incremental updates, data binding, events and extensible component catalogs.
- Native agent interaction: conversations, input, streaming output, status, progress, tools, approvals, sessions and context; investigate reusable individual classes and optional composite widgets rather than requiring a chat application.
- Embedded assistance in existing applications and standalone generated surfaces, including specialized native components (e.g. node graphs, audio meters and MIDI controls).
- Local agent integration and remote AG-UI clients; neither transport nor agent execution belongs inherently to the renderer.

## Research principles

Follow open standards first. [A2UI](https://a2ui.org/) describes generative UI composition; [AG-UI](https://docs.ag-ui.com/) provides agent/frontend interaction events. They are complementary, not interchangeable. Pin the applicable A2UI specification and define its conformance profile before implementation. A2UI requirements drive architecture and acceptance; historical toolkit behavior does not override them.

Evaluate Zune and Feelin independently. Feelin's historical XML-based composition, class extensibility and CSS styling motivate investigation of potentially greater dynamic flexibility; comparative superiority is not established. A historical AROS port has been reported, but its source recovery, presence in Contrib Git history, licensing and modern build compatibility remain open. See [Feelin](https://www.feelin.fr/).

Only consider sharing protocol parsing, validation, data models or event machinery after evaluating both toolkits. Do not impose a common graphical abstraction, equivalent capabilities or identical catalogs. Preserve each toolkit's flexibility ahead of code reuse, subject to A2UI requirements. Feelin recovery could be a separate project; no commitment is made.

## A2UI-first native infrastructure: Feelin as a technology reference

Owner direction (2026-12-16): build toward native A2UI infrastructure, not a historical Feelin revival to which A2UI is subsequently adapted. A2UI is the normative reference; Feelin is a candidate technology reference and source of reusable mechanisms. The choice of Feelin-derived code, Zune or other implementation techniques remains evidence-driven.

Derive component and surface identity, data models, incremental composition, bindings, actions, events, catalog semantics and lifecycle requirements from the pinned A2UI specification. Audit Feelin's object/class system, layout, rendering, styling, notifications and memory management against those requirements. Reuse, modify, replace or discard mechanisms as appropriate, subject to licensing and native qualification. Historical architecture, APIs, XML compatibility and application compatibility are not requirements. Do not constrain A2UI semantics to accommodate legacy mechanisms.

A JSON-first implementation should follow the A2UI wire representation and semantics. A separate general-purpose JSON application format, XML compatibility or broader GUI toolkit functionality may be investigated only as optional extensions, not prerequisites or drivers of the A2UI architecture. JSON syntax alone does not establish conformance.

Compare Zune-based rendering and Feelin-derived or other native implementations against the same A2UI requirements, without assuming equivalent capabilities or requiring shared graphical abstractions. Validate protocol behavior, native rendering, dynamic updates, state/focus preservation, resource bounds and security. No fork, toolkit selection, dependency or implementation is authorized by this direction.

## Web-based rendering candidates (Chromium / CEF / Electron)

Owner observation (2026-12-16): existing Chromium work on AROS may provide an alternative to building or modernizing a native renderer. Investigate reuse before considering any additional engine port.

References:
- [terminills/chromium-aros-patches](https://github.com/terminills/chromium-aros-patches): Chromium 124, CEF and V8 patch queue.
- [terminills/aros-web](https://github.com/terminills/aros-web): AROS library integration for V8, Node.js, libuv, CEF and Electron.
- [pomaros/chromium-aarch64](https://github.com/pomaros/chromium-aarch64): downstream ARM64 integration.
- [AROSWorld ABIv1 Ports](https://www.arosworld.org/infusions/forum/viewthread.php?thread_id=1781): author reports embedded CEF and an early Chromium memory requirement of 6 GB (August 2026); this is not a measured AgentUI baseline.

Evaluate CEF as an embedded HTML/CSS/JavaScript surface inside a native application, and Electron as a standalone Web-based application option. Existing JavaScript/TypeScript A2UI renderers and AG-UI clients may be reusable. Keep Zune and Feelin-derived rendering as independent candidates; native and Web-based approaches may coexist if justified by evidence.

Before committing to a dependency, establish source/build and binary availability, target ABI/architecture, embedding API, event loop and lifecycle, input/focus, resizing, graphics integration, memory/startup costs, licensing, security updates and compatibility with the pinned A2UI renderer. Test local bundled content, typed action bridges, surface isolation and rejection of arbitrary script/native execution from agent messages. Do not grant Node.js or native bridge privileges to generated content. Compare actual resource costs with native alternatives.

The existence of public port repositories and author reports does not establish a released, stable or qualified embedded runtime. No new Chromium port, dependency or architecture is approved.

## Embedded CopilotKit candidate and MCP Apps research

Owner direction (2026-12-16): investigate running the existing CopilotKit frontend inside embedded Chromium/CEF rather than necessarily implementing an equivalent frontend from scratch. Treat CopilotKit as an executable reference for POC-01 and a potential reusable implementation for POC-Web, not an approved dependency.

React executes in the browser's JavaScript engine. A React/TypeScript SPA can be built off-target (e.g. Linux with Vite) and distributed as static assets; React, TypeScript, Vite and Node.js need not be ported or run on AROS for this frontend-only approach. Verify the actual browser API compatibility of the selected CopilotKit release against the available CEF build. Investigate direct AG-UI connectivity (including CopilotKit self-managed agents where supported by the pinned release) to avoid requiring a local Node-based Copilot Runtime. Do not assume all CopilotKit features work without that runtime. The native agents.library adapter or an appropriate transport bridge remains responsible for agent execution and authorization.

References: [CopilotKit source](https://github.com/CopilotKit/CopilotKit), [CopilotKit documentation](https://docs.copilotkit.ai/), [AG-UI](https://docs.ag-ui.com/), [MCP Apps extension](https://github.com/modelcontextprotocol/ext-apps).

Proposed conditional POC-Web increments:

| Experiment | Evidence sought |
|---|---|
| WEB-01 | Run an off-target-built minimal React SPA in AROS CEF; verify DOM, CSS, JavaScript, input and cleanup. |
| WEB-02 | Run pinned CopilotKit frontend components with bundled assets; identify browser and runtime dependencies. |
| WEB-03 | Connect to the native AG-UI adapter or a suitable bridge; qualify streaming, state, actions, cancellation, disconnect and authorization. |
| WEB-04 | Reproduce POC-01 A2UI scenarios using existing renderers; compare protocol fidelity and resource costs with native candidates. |
| WEB-05 | Investigate isolated MCP Apps hosting and bidirectional interaction, independently of A2UI success. |

MCP Apps (SEP-1865) is a complementary research candidate, not an A2UI requirement. Investigate both consuming external MCP Apps on AROS and serving AROS-provided UI resources to compatible external MCP hosts. Proposed responsibility split: mcp.library handles protocol capabilities, tool metadata and UI resources; the application/agent runtime enforces execution authority; AgentUI handles host presentation, lifecycle and isolated UI messaging. Confirm the split with the respective projects before implementation. Evaluate sandboxing, origin/CSP policy, typed message bridges, resource access and user consent; never expose arbitrary native or Node.js privileges to supplied UI content. CEF may therefore have independent value even if a native A2UI renderer is selected.

Measure startup, peak and steady-state memory, responsiveness, graphics integration, teardown, and security behavior. Record versions and negative results. Existing CEF availability, React/CopilotKit compatibility, direct AG-UI connectivity and MCP Apps isolation are unqualified. Preserve POC-01 priority and independent Zune/Feelin candidates. No port, dependency, production architecture or cross-repository implementation milestone is approved by this research entry.

## Experience-first proof of concept (initial priority)

Owner direction (2026-12-16): before selecting a toolkit or committing to implementation architecture, demonstrate the intended user experience. The first proof of concept should establish what native agentic and generative interaction is meant to deliver, not merely demonstrate a JSON parser or widget creation.

AG-UI and A2UI are complementary: AG-UI provides agent/frontend interaction, while A2UI describes generated surfaces and actions. A2UI does not normatively require AG-UI. In the Sapience integration scenario, the application establishes an authorized agent context, surface ownership and permitted catalogs/capabilities. Neither protocol nor rendering a control grants execution authority. Validate actions at the responsible application/runtime boundary.

### Demonstration scenarios

- Conventional agent interaction: a native-style assistant with streamed responses, tool status, session state and scoped human interaction.
- Generated interactive surface: an agent composes a home automation panel from an authorized catalog, with equipment status, switches and lighting intensity. Demonstrate incremental composition, shared data bindings, user actions and observed state. Use simulated devices first; no real equipment control is required.
- Specialized composition: an audio workspace containing a node graph, MIDI input, synthesizer, output, gain slider and audio meter. Demonstrate catalog extensibility and interaction with specialized components using simulated data, without requiring a real audio pipeline.

These are proposed experience targets, not existing protocol implementations or mandatory production applications.

### Proposed experimental sequence

| Experiment | Purpose |
|---|---|
| POC-01 | Use an existing functional A2UI reference implementation outside AROS to demonstrate the target experience, preferably with an AG-UI interaction context where supported. Establish reproducible messages, user actions, expected state and visual evidence. |
| POC-02 | Investigate an equivalent native Zune experience against the same scenarios and protocol fixtures. |
| POC-03 | Investigate an equivalent native experience using selectively reused or adapted Feelin mechanisms, subject to source/license/build feasibility. |
| POC-Web | If an existing AROS CEF/Electron runtime is usable, reproduce the same reference scenarios with a Web renderer; evaluate embedded CEF and standalone Electron separately. Investigate availability early, without blocking POC-01 or committing to a new engine port. |
| Review | Compare protocol fidelity, dynamic flexibility, visual and interaction results, lifecycle, resource costs and implementation complexity before choosing architecture. |

POC-01 is the first proposed practical activity. Later experiments are conditional on feasibility and owner review; do not require a full Feelin port or production renderer merely to demonstrate a scenario. Distinguish scripted simulations from real protocol execution and native qualification. Record reference versions, fixtures, screenshots or recordings, expected/observed behavior, limitations and negative results. Include rejected unauthorized actions and surface isolation in the interaction tests. No toolkit, shared core, transport, dependency or production implementation is selected by this plan.

## Research agenda (not an implementation roadmap)

1. Support POC-01 with an inventory of A2UI and AG-UI specifications, existing SDKs/renderers and licenses. Investigate AGenUI (https://github.com/AGenUI/AGenUI), CopilotKit, OpenBot and community C++ SDKs as references, not selected dependencies. Assess portability, layout dependencies, threading, memory and native build costs.
2. Derive a requirements and conformance matrix from the pinned A2UI specification. Audit Zune, Feelin and available Web rendering candidates independently against it, including dynamic object creation, removal, reparenting, layout, notifications, focus and lifecycle. Inspect historical source distributions and compare original and AROS port revisions where available.
3. Design comparable bounded experiments: create/update/delete surfaces, change component trees and bound data, preserve focus and state, handle input and events, and measure cleanup and resource bounds. Distinguish protocol conformance from toolkit limitations.
4. Explore native component catalogs and adapters, including agentic and specialized classes. Allow different capabilities per toolkit. Explore AG-UI components embedding A2UI surfaces and authorized A2UI components exposing agent interaction.
5. Evaluate local native agents.library and remote AG-UI integration. Keep sessions, transport and execution authority distinct from presentation.
6. Compare findings before proposing packaging, reuse, architecture or an implementation roadmap.

## Security and lifecycle questions

Use explicitly registered components and typed properties/actions; do not expose arbitrary native methods, pointers or executable code through declarative messages. Validate messages, references and resource limits. Investigate recursive composition limits, session correlation, stale events, cancellation, disconnect and teardown. The application/runtime owns authorization; a rendered approval or tool request is not itself authority.

## Relationship to Sapience

[aros-agents](https://github.com/JJDSNT/aros-agents) owns native agent execution and the existing Agents Express SE1–SE2 delivery, including its AG-UI adapter and qualification client. AgentUI is a separate research space for native graphical interaction and generative presentation, primarily relevant to future SE3. It is not a prerequisite for SE2 and does not transfer existing delivery ownership.

[Agents Express roadmap](https://github.com/JJDSNT/aros-agents/blob/main/docs/express-roadmap.md) · [Sapience master roadmap](https://github.com/JJDSNT/aros-sapience/blob/main/docs/express-roadmap.md)

No implementation or new dependency is authorized by this document. Research candidates and proposed experiments are subject to owner review. No project license has been selected yet.
