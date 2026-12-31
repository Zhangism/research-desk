# Questions

English | [简体中文](README.zh-CN.md)

[Rules](AGENTS.md) · [Templates](templates/) · [Home](../README.md)

One large task can lead to several research questions. Each question has its own record of the conditions where current methods fall short, the cases that lack research and the changes worth trying.

![Find a research question in a real task, design a method with related papers and existing knowledge, and test the change with controlled experiments.](assets/research-status.svg)

## Setup and adding questions

See [Installation](../README.md#installation) for how to create the library. An idea of one sentence goes into the [index](templates/INDEX.md) first. When it is worth discussing further, it gets a number and a card based on the [question template](templates/question.md).

Candidate questions are kept in `10 questions/`. Once you decide to pursue one, its card moves to `20 projects/` with the same number and links to the current plan and experiment records. Old plans and finished or dropped questions go to `90 archive/` with a short reason. To resume a discussion, give the agent the question number.
