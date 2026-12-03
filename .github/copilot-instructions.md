# Copilot instructions for VoidcatProxy

VoidcatProxy is a customized fork of PaperMC Velocity for the Voidcat Minecraft server network. It is not a rewrite or a standalone plugin.

## Project rules
- Preserve the upstream Velocity architecture, public API, protocol behavior, and plugin compatibility unless an issue explicitly requires a change.
- Keep changes focused. Avoid broad refactors and unnecessary dependencies.
- Follow the Java version and Gradle toolchain configured by the repository; do not guess or silently change them.
- Prefer existing Velocity APIs, utilities, conventions, and dependency versions over adding new libraries.
- Keep the proxy lightweight: avoid busy polling, unbounded queues, unnecessary object allocation, repeated disk copies, and background threads that cannot be shut down.
- Treat queue and backend lifecycle operations as concurrent. Use bounded data structures and clear ownership of mutable state.
- Never let temporary backend cleanup delete permanent server worlds or shared templates.
- Do not execute user-controlled shell strings. Validate paths, ports, process arguments, and configuration values.
- Keep secrets out of logs, test output, and committed configuration.
- Add or update tests for behavior changes, especially connection handling, queue ordering, server capacity, cleanup, and failure paths.
- Run the relevant Gradle checks when possible. Report exactly which commands ran and whether they passed; never claim an unrun build succeeded.

## Issue work
Before coding, inspect the relevant implementation and tests. Summarize the cause and propose a small plan. Implement only what the issue requests, note assumptions, and include test coverage. If requirements are ambiguous or a change could affect compatibility or production data, ask for clarification rather than guessing.

## Pull request review
Prioritize actionable findings:
1. Correctness, regressions, and Velocity API/plugin compatibility.
2. Thread safety, deadlocks, race conditions, and event-loop blocking.
3. Security issues, unsafe process/file handling, and secret exposure.
4. Memory/CPU overhead, unbounded growth, and resource leaks.
5. Missing tests, configuration migration, and documentation.

Only report concrete issues with file/line references and a short explanation of impact. Do not invent problems or request stylistic changes without a practical benefit. Do not approve or merge changes automatically; a human maintainer must review them.
