---
name: research-desk
description: Entry point for a personal research library of papers, knowledge cards and research questions. It calls the paper, knowledge or question rules that the request needs. Use it when the user wants to add, find or compare papers, trace relations between papers, save or look up research notes and knowledge cards, discuss a topic, check prior work, design a method, resume a question by its number such as R001, or set up and adjust the library, in any language. Do not use it for general questions or writing unrelated to the library.
---

# Research Desk

Choose the rules that fit the user's request, then search or write in the user's library.

## Setup

This skill has not been initialized. Read [SETUP.md](SETUP.md) and complete the setup before handling other requests. Delete this section at the end of the setup.

## Current configuration

| Item | Value |
| --- | --- |
| Library location | To be filled in |
| Storage | To be filled in |
| Enabled libraries | To be filled in |
| Language | To be filled in |
| Changes to the default design | To be filled in |

## Choosing the rules

Read only the rules that the current request needs.

| Request | Rules |
| --- | --- |
| Add, find or compare papers, check sources, trace relations between papers | [papers/AGENTS.md](papers/AGENTS.md) |
| Save knowledge from a discussion, look up or tidy cards, handle conflicting claims | [knowledge/AGENTS.md](knowledge/AGENTS.md) |
| Discuss a topic, check prior work, design methods and experiments, update or archive a question | [questions/AGENTS.md](questions/AGENTS.md) |

When a request involves several libraries, read each set of rules at the step that needs it.

- **Read a paper closely and save notes.** Check for duplicates and add the paper by the paper rules, then write cards by the knowledge rules.
- **Assess a research idea.** Start with the question rules. Read the paper rules when checking prior work and the knowledge rules when looking for usable methods.
- **Organize a discussion.** Split it by content and send papers, knowledge and research questions to their own libraries.

If it is unclear which library fits, ask the user one question. If the request needs a library that is not enabled, say so and ask whether to enable it. To enable it, look for an existing index first, then add the missing files by its `AGENTS.md` and `templates/`, and update "Enabled libraries".

## Paths

Working paths in the rules, such as `index/`, `cards/` and `INDEX.md`, start from the matching `papers/`, `knowledge/` or `questions/` folder in the library location. `templates/` is in the matching folder of this skill.

## Language

Folder names, rules, templates and written content use the language in "Current configuration", even if later conversations use another language. Keep paper titles, personal names and proper nouns in their original form.

## Reading and writing

- Stay read-only when the user only asks a question or searches.
- Write only to the libraries the user asked to update. If another library is worth updating too, suggest it first.
- If the library cannot be reached, explain why and stop writing. Do not create another copy elsewhere.

## Writing to Google Drive

- When the two CSV files are Google Sheets, set all columns to plain text before writing data. Otherwise trailing zeros in arXiv IDs are lost.
- Turn off format conversion when uploading Markdown. Conversion to a Google Doc breaks the card header fields.
- Download the original file before updating it. A text preview may contain added escape characters and must not be used to rewrite the file.
- Prefer updating files in place. If a file can only be replaced with a new one, follow the update method recorded under "Storage". Once the user has approved replacement, do not ask again each time an index, card or record of the library is updated. If nothing is recorded, explain once that links will change, get approval and record it under "Storage".
- When replacing a file, first confirm that you can update references and handle the old file, then create the new file, read it back and check the content. Move the old file to the trash only after the references are repaired. If a required permission is missing, keep the original and report the unfinished update.
- Always ask before deleting library content or overwriting the user's own files and source material.

## Changing the rules

When the user wants to change how things are recorded, first say which rule would change and which existing content it affects. After the user confirms, edit the rules or templates in this skill and update "Changes to the default design".

When the configuration or rules change, update the installed skill locally, or the original plugin for a plugin installation. If the change cannot be saved, deliver the edited copy and state that it is not active yet.
