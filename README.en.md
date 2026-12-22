[한국어](README.md) · **English** · [中文](README.zh-CN.md) · [日本語](README.ja.md)

# Game Engine Architecture Summary Notes

**Game Engine Architecture (2nd Edition) · Bilingual Korean–English Study Notes**

Study notes summarizing the layered architecture and development toolchains of commercial game engines with diagrams, written while reading Jason Gregory's *Game Engine Architecture* (2nd Edition) alongside its Korean translation.

[Engine Layer Architecture](#engine-layer-architecture) · [Table of Contents](#table-of-contents) · [Repository Contents](#repository-contents)

![Runtime Game Engine Architecture Full Layer Diagram](assets/arch.jpg)

## Engine Layer Architecture

Focuses on how the platform-independence layer, core systems, resource manager, rendering/physics/animation/audio subsystems, gameplay foundations, and game-specific logic fit together on top of hardware, drivers, and the OS.

## Table of Contents

| Section | Document | Key Topics |
| --- | --- | --- |
| **Full Index** | [`SUMMARY.md`](SUMMARY.md) · [`contents.md`](contents.md) | Summary notes table of contents |
| **Part 1 Overview** | [`part1foundations.md`](part1foundations.md) | Part 1. Foundations (Introduction) |
| **Chapter 1** | [`chapter1-typicalgameteamstructure.md`](chapter1-typicalgameteamstructure.md) | Development team roles (engineers, artists, designers), data-driven architecture, genre-specific engine characteristics, and runtime engine layer analysis |
| **Chapter 2** | [`chapter2-toolsofthetrade.md`](chapter2-toolsofthetrade.md) | Practical tools including version control, C/C++ build pipelines, debuggers, and memory/performance profilers |

## Repository Contents

- [`assets/`](assets/): Full runtime engine architecture layer diagram ([`assets/arch.jpg`](assets/arch.jpg)) and Chapter 1 detailed architecture diagrams (`1_1.PNG` ~ `1_34.PNG`)
- [`_config.yml`](_config.yml): Static documentation rendering configuration
