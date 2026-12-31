# Knowledge

English | [简体中文](README.zh-CN.md)

[Rules](AGENTS.md) · [Templates](templates/) · [Home](../README.md)

The same concept can appear in several methods. Its definition and conditions are written in one atomic card, and every method links to that card. A better explanation is then edited in one place.

![Levels and types of L1 atomic cards, L2 composite cards and L3 maps](assets/card-levels.svg)

## Setup and adding notes

See [Installation](../README.md#installation) for how to create the library. [INDEX.md](templates/INDEX.md) in the root is the main index, next to three folders. The [`type` field](AGENTS.md#2-content-and-names) of a card gives its level.

| Folder | What it holds |
| --- | --- |
| `cards/` | Markdown files based on the [card template](templates/card.md), for all three levels |
| `sources/` | Original material. Its `README.md` is the [source register](templates/sources.md), which lists the cards that use each item |
| `log/` | `changes.md` records changes and reasons, based on the [change log template](templates/changes.md) |

After a discussion, tell the agent which part to keep. Cards refer to each other with `[[title]]`. Start from the index or a map to find a note.
