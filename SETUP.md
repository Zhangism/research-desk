# Setup

English | [简体中文](locales/zh-CN/SETUP.zh-CN.md)

For the agent that installs research-desk for the first time. The **skill folder** holds the entry point, rules and templates. The **library** holds the user's paper records, cards and research questions. Keep them apart so that reinstalling the skill does not lose any data.

## 1. Choose the installation method

| Environment | What to do |
| --- | --- |
| Local Codex | Install to `~/.agents/skills/research-desk/`, or to `.agents/skills/research-desk/` for a single project |
| ChatGPT on web and mobile | Use Plugin Creator to package the prepared skill as a private plugin. Keep the rules, templates and relative paths under `skills/research-desk/` |
| Claude Code | Install to `~/.claude/skills/research-desk/`, or to `.claude/skills/research-desk/` for a single project |
| Claude chat | Pack the prepared `research-desk/` folder as a ZIP for the user to upload |

Work only in a separate copy, and keep the original repository and any existing configuration. If the repository cannot be read, use a ZIP provided by the user. Cloud chats store the library in Google Drive and use temporary folders only for packaging.

## 2. Ask the user

In one message, ask only for what the user has not told you.

- **Library location.** A local path with read and write access, or a Google Drive folder link. Use the same library across devices and apps.
- **Libraries to enable.** Papers, knowledge and questions. All three by default.
- **Design.** The default design, or one adapted to the user's habits. For the second option, also ask for a notes or paper folder they use, or a description of their habits.
- **First material.** Any papers or notes to add first.

Do not ask about the language. The library uses the language in which the user requested the setup, including folder names, rules, templates and written content. If the user names another language, use that one. If the language cannot be determined, use English. When connecting an existing library, read its language setting and keep its folders and language.

## 3. Check the storage

For an existing library, keep its folders, indexes, table format and links. List the missing files first, and add only the files that the enabled libraries need. Do not overwrite, move or delete existing files without approval. If the given location cannot be reached, explain why and do not create another library elsewhere.

- **Local**: confirm that the current environment can access the folder.
- **Google Drive**: check which operations actually work in the current session. Searching needs read access only. Creating the library and adding material need write access. Codex and ChatGPT can edit Google Sheets through the Google Drive plugin. Claude needs the matching Google Drive and Google Sheets connections.

Do not test writing when the user only wants to search. Before creating a library, verify that files can be written and updated. Use a temporary test file if necessary, and clean up only that file afterwards.

A new library uses Markdown, CSV and JSON by default. If Google Sheets can be edited but CSV files cannot be updated in place, the two CSV files can be Google Sheets with the same headers. Replace files as described in "Writing to Google Drive" in `SKILL.md`.

If files can only be replaced with new ones, explain this once during the setup: every later update of an index, card or record creates a new file, moves the old one to the trash and changes the file link. After the user agrees, record the update method and the approval under "Storage" in "Current configuration", so that everyday updates do not ask again.

## 4. Settle the design

**Default design.** Use the rules and templates as they are.

**Adapted to the user's habits.** Look at the folder the user named without changing it, and choose a few representative files. List the suggested changes against the default design. Apply them to the installed copy after the user confirms.

| Can be changed | Stays the same |
| --- | --- |
| Names of folders and files | Checking for duplicates before adding |
| Names of tags and question stages | Evidence and sources for relations and conclusions |
| Length, sections and style of cards | Keeping the authors' conclusions, the user's judgments and AI suggestions apart |
| Groups and sections of the Markdown indexes | Adding to source material without changing it |
| Which changes need the user's confirmation | Confirmation before overwriting, merging or deleting |

If the user explicitly wants to change something in the right column, explain the effect and then do it. Existing material stays where it is unless the user asks to import it.

## 5. Create the library

A new library has the structure below, with working files made from the templates in the language of the library (see step 6). Handle an existing library as described in step 3.

```text
papers/
  index/Paper_Index.csv
  graph/Knowledge_Graph.csv
  records/                    one JSON file per paper, from record.json
knowledge/
  INDEX.md
  cards/                      all cards, from card.md
  sources/README.md           from sources.md
  log/changes.md              from changes.md
questions/
  INDEX.md
  10 questions/               one card per question, from question.md
  20 projects/
  30 my papers/
  90 archive/
```

Use these names for a library in English and the names below for a library in Chinese. For other languages, translate the names. An existing library keeps its paths.

| English | Chinese |
| --- | --- |
| `cards/` | `知识/` |
| `sources/` | `原材料/` |
| `log/changes.md` | `记录/变更日志.md` |
| `10 questions/`, `20 projects/` | `10 研究问题/`, `20 在研方案/` |
| `30 my papers/`, `90 archive/` | `30 本人论文/`, `90 归档/` |
| Title endings `(paper)`, `(map)` | `（论文）`, `（地图）` |

CSV headers, JSON keys, card header fields, `type` values and relation names stay the same in every language.

If the user provided first material, process one item, show the result, then continue. Without material, a new library keeps empty indexes and an existing index keeps its content.

## 6. Prepare and check the installed copy

The installed copy contains only `SKILL.md`, `LICENSE`, and the `AGENTS.md` and `templates/` of the three libraries. Choose the version by the language of the library.

- **English**: use the files in the root and the three library folders.
- **Chinese**: use the files in `locales/zh-CN/` at the same relative paths, and rename `SKILL.zh-CN.md` to `SKILL.md`. Do not translate them again.
- **Other languages**: translate the English `SKILL.md`, rules and templates.

Keep the relative paths and the confirmed changes, and make sure that paths in the rules match the actual library. Do not include user data or credentials.

Fill in "Current configuration" in the copied `SKILL.md`, with the library path or Drive folder link, the table format, the update method and whether file replacement was approved. Remove the "Setup" section and the mention of first-time setup in the description. For local storage, "Writing to Google Drive" can be left out.

Read the indexes back and check headers, folders and the relative links in the copy. Confirm that `SKILL.md` leads to the three sets of rules and that the rules lead to their templates.

## 7. Hand over

Deliver as described in step 1. In ChatGPT, return the private plugin link and ask the user to complete the installation. If the current session cannot create a plugin, deliver a package that can be imported and state that it is not installed yet.

After the installation, check the indexes with one read-only query. Tell the user the library location, the installation status and the enabled libraries, with one example request for each library in their language. If something was not verified, explain why.
