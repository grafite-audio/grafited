<p align="center">
  <img src="https://raw.githubusercontent.com/grafite-audio/.github/aabe26ed279988179a41feec856d4526bb9e32b2/profile/assets/components/daemon.svg" alt="grafited component icon" width="120">
</p>

# grafited

Part of the [GRAFITE Audio](https://github.com/grafite-audio) ecosystem.

Audio processing daemon for graph orchestration, routing and control.

> **Status: Planned — not yet implemented.**
>
> This repository reserves a place in the GRAFITE ecosystem. It contains
> no implementation, buildable package or release. Active development
> remains in the core repository.

## Purpose

An optional service that hosts and orchestrates GRAFITE application graphs, manages their lifecycle and routing, and exposes a control-plane interface for remote clients.

## Intended scope

- Session and graph lifecycle management.
- audio routing across logical graphs.
- remote control through an eventual IPC interface.

## Architectural direction

The daemon will use libgrafite. Embedded applications must remain able to use the library without the daemon. The control protocol and deployment model are not yet specified.

The scope is provisional and depends on the maturity of the core interfaces.
Package licensing, versioning and dependencies will be defined before
implementation.

## Related resources

- [GRAFITE Audio](https://github.com/grafite-audio)
- [Core framework](https://github.com/grafite-audio/grafite)
- [Architecture](https://github.com/grafite-audio/grafite/blob/develop/docs/ARCHITECTURE.md)
- [Roadmap](https://github.com/grafite-audio/grafite/blob/develop/docs/ROADMAP.md)
