# Research Desk

English | [简体中文](README.zh-CN.md)

An agent skill for managing papers, notes and research questions. It calls the rules of the paper, knowledge or question library depending on your request. Content is stored as Markdown, CSV and JSON on Google Drive or in a local folder. On Google Drive, the two CSV files can be Google Sheets.

[Papers](papers/) · [Knowledge](knowledge/) · [Questions](questions/)

## Installation

| Environment | How to install | Library location |
| --- | --- | --- |
| [Local Codex](https://learn.chatgpt.com/docs/build-skills) | Install as a skill | Local folder or Google Drive |
| [ChatGPT on web and mobile](https://learn.chatgpt.com/docs/build-plugins) | Use `@Plugin Creator` to package the skill as a private plugin if your workspace allows it | Google Drive |
| Claude Code | Install as a skill | Local folder or Google Drive |
| Claude chat | Ask Claude to package the skill as a ZIP, then upload it | Google Drive |

A local folder does not need a Google Drive connection. To keep the library on Google Drive, connect it first and turn on read and write access. Searches only need read access, while creating or updating the library also needs write access. Claude needs both the Google Drive and Google Sheets connections. Codex and ChatGPT need the Google Drive plugin.

Send the following prompt with a local path or a Google Drive folder link.

```text
Read SETUP.md at https://github.com/Zhangism/research-desk
and set up research-desk for this environment.
```

To share a library between Codex and ChatGPT, connect Google Drive in both and point them to the same folder.

A new library uses the language of your setup request for folder names, rules, templates and new content. English is the default, and a complete [Chinese version](locales/zh-CN/) is included. Choose which libraries to enable. Keep the default rules and templates, or point the agent to existing notes so it can suggest changes to match your habits. Review the changes before it applies them.

## Rule selection

| Your request | Rules |
| --- | --- |
| Add or find papers, trace relations between papers | Papers |
| Save knowledge from a discussion, look up or tidy cards | Knowledge |
| Discuss a topic, check prior work, design a method, update a question | Questions |

A request that involves several libraries is handled step by step. For a close reading, for example, the paper is added first and the knowledge cards are written after that.

## Papers

[![Paper network. Each dot is a paper and its colour shows the research area.](papers/assets/paper-network.svg)](papers/)

- **Deduplication.** New papers are checked by arXiv ID, DOI and title. A preprint and its published version share one record.
- **Evidence for relations.** Each relation says how two papers are connected, for example that one extends, uses or compares against the other. It also gives the reason and the place in the text. Shared keywords do not count, and uncertain relations stay in a candidate list.
- **Sources of claims.** What the authors report, what has been verified and what is inferred are recorded separately. Numbers keep their conditions, paper version and page.

The network above is drawn from the author's own library. Papers and relations are stored in two tables, so your agent can draw yours from them.

## Knowledge

[![L1 atomic cards hold concepts, definitions, theorems, formulas, personal views and research judgments. L2 composite cards hold methods, derivations, comparisons, paper notes and practice. L3 maps link the cards of one topic.](knowledge/assets/card-levels.svg)](knowledge/)

- **Levels.** L1 records a single concept or judgment. L2 combines them into methods, derivations, comparisons and paper notes. L3 links the cards of one topic.
- **Shared definitions.** A concept is defined in an L1 card, and other cards link to it.
- **Comparison with existing cards.** The agent skips repeats, adds missing conditions to existing cards and creates new cards for independent knowledge. Conflicting claims are listed side by side with their evidence until resolved. Replaced claims are kept in the change log.
- **Confirmation of batch changes.** The agent lists its plan first when it wants to add more than 10 cards, replace a claim or record a conflict.

## Questions

[![Start from a real task, find method limits or uncovered cases, state the question using the paper library, design a method using the knowledge base, and revise it after controlled experiments.](questions/assets/research-status.svg)](questions/)

- **Sources of questions.** A limit of current methods, a case nobody has covered or an idea worth testing.
- **Question cards.** Each card records the closest work, the proposed change, the smallest useful check and what each result would lead to. It has a fixed number such as `R001`, which you can use to resume the discussion.
- **Confirmation of stage changes.** You confirm when a question is started, finished or dropped. AI suggestions are marked, and the reasons for dropped ideas are kept.
- **Search scope.** When no similar work is found, the date and scope of the search are recorded. This is not taken to mean that the idea is new.

## Links between the libraries

The source register of the knowledge library lists the paper ID and version behind each card. A question card links the closest papers and the knowledge cards it reuses. Each library also works on its own.

## Disclaimer

This project has been tested by exactly one user, with a 100% satisfaction rate. That user is also the author. With a sample size of N = 1, no error bars are available, and the results have not been peer reviewed.

If it leads you to a great research idea, the credit is yours. If the paper gets rejected, blame Reviewer 2.

## License

[MIT](LICENSE). Free for personal and commercial use.
