# VoidcatProxy agent guide

This repository is a modified Velocity fork for the Voidcat Minecraft server network. Keep it recognizable as Velocity and preserve compatibility wherever possible.

- Read the surrounding code before editing; follow existing patterns and package boundaries.
- Keep changes small and avoid unnecessary dependencies.
- Respect the repository's configured Java and Gradle versions.
- Optimize for low and predictable memory/CPU use; avoid polling loops, unbounded queues, and blocking network/event-loop threads.
- Treat server lifecycle, player connection, and queue operations as concurrent systems.
- Protect permanent worlds, shared templates, configuration secrets, and existing server data.
- Add tests for new behavior and failure cases.
- Run relevant Gradle tasks and accurately report results.
- Never merge a pull request or claim a successful build without verification.
