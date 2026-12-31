# Papers

English | [简体中文](README.zh-CN.md)

[Rules](AGENTS.md) · [Templates](templates/) · [Home](../README.md)

Filter papers by task, method or dataset, or follow the relation table to see where a method came from.

| File | What it holds |
| --- | --- |
| [Paper_Index.csv](templates/Paper_Index.csv) | One row per paper, with title, tags and links to the source and the full record |
| [record.json](templates/record.json) | The full record of a paper, with main results, experimental conditions and page references |
| [Knowledge_Graph.csv](templates/Knowledge_Graph.csv) | One relation between two papers per row, with the evidence for it |

## Setup and adding papers

See [Installation](../README.md#installation) for how to create the library. The index goes in `index/`, the relation table in `graph/` and the paper records in `records/`. On Google Drive, the two CSV files can be Google Sheets with the same headers.

Then send the agent a paper link or PDF. It checks arXiv ID, DOI and title for duplicates before saving. Only relations with a source go into the table. Uncertain ones stay in the paper record.
