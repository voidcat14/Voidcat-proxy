# VoidcatProxy

## A note about AI assistance and kindness

Some or much of the code in this project was created with AI assistance. I am still learning programming and do not know every language or tool used here yet. Using AI is part of how I am learning and building these projects.

Please be respectful. Do not mock, harass, or send hate because I use AI or because I am still learning. Helpful feedback, bug reports, code reviews, and respectful contributions are welcome. I appreciate people helping me improve.

AI-assisted code is reviewed and tested as part of development. I check changes and run available builds or tests where possible. Testing is ongoing and may not cover every feature, device, or platform, so please check the project’s build status and report anything that needs attention. I am learning from the process and improving the project as I go.

 [![Build Status](https://img.shields.io/github/actions/workflow/status/voidcat14/Voidcat-proxy/gradle.yml)](https://github.com/voidcat14/Voidcat-proxy/actions)

**VoidcatProxy** is a customized Minecraft proxy built for the **Voidcat Minecraft server network**.

It is based on Velocity and is being adapted to fit the needs of the Voidcat server: reliable player connections, support for multiple backend servers, and room for network-specific features. The aim is to keep it lightweight, maintainable, and compatible with the existing Velocity ecosystem wherever practical.

## What this project is

- A custom proxy for the Voidcat Minecraft server.
- A modified fork of the Velocity project, not a separate proxy written from scratch.
- Designed to keep resource use low and avoid unnecessary dependencies.
- Developed with existing Velocity plugins and backend server setups in mind.

Voidcat-specific features are added to this fork as development progresses. Features that are still being developed should not be considered available until they are implemented and released.

## Build

Requirements: Java 25.

Build with the Gradle wrapper:

```bash
./gradlew build
```

The proxy JAR is produced in `proxy/build/libs/`.

## Run

Start the generated `-all` JAR. On first launch, the proxy creates its configuration file. Set up the listener, backend servers, and forwarding secret before allowing players to connect.

## Upstream, credits, and license

VoidcatProxy is a modified fork of [Velocity](https://github.com/PaperMC/Velocity), maintained by the PaperMC project. The original project is credited here, and its copyright and license notices are retained.

This fork is distributed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](LICENSE) for the full license.
