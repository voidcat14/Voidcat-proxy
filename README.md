# VoidcatProxy

[![Build Status](https://img.shields.io/github/actions/workflow/status/voidcat14/Voidcat-proxy/gradle.yml)](https://github.com/voidcat14/Voidcat-proxy/actions)

A lightly customized Minecraft proxy fork based on [PaperMC Velocity](https://github.com/PaperMC/Velocity).

VoidcatProxy keeps Velocity's existing networking architecture, plugin API, and backend compatibility. The goal is to provide a stable proxy for the Voidcat network without unnecessary changes to upstream behavior.

## Project goals

- Preserve compatibility with existing Velocity plugins and configurations wherever possible.
- Keep upstream performance, connection handling, and protocol behavior.
- Add Voidcat-specific features in small, isolated changes.
- Keep builds reproducible through the Gradle wrapper and GitHub Actions.

## Building

VoidcatProxy uses Gradle. Build the project with:

```bash
./gradlew build
```

The proxy JAR is produced under `proxy/build/libs/`.

## Running

Run the generated `-all` JAR. On first launch, it creates the standard Velocity configuration file. Configure your listeners, backend servers, and forwarding secret before connecting players.

## Upstream and license

VoidcatProxy is based on [PaperMC/Velocity](https://github.com/PaperMC/Velocity). The upstream project and this fork are licensed under **GPL-3.0**. Changes in this fork are intended to remain small and maintainable, and upstream copyright and license notices are preserved.
