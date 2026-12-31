# 论文库

[English](README.md) | 简体中文

[操作规则](../locales/zh-CN/papers/AGENTS.md) · [空白模板](../locales/zh-CN/papers/templates/) · [返回首页](../README.zh-CN.md)

可以按任务、方法或数据集筛选论文，也可以顺着关系表查一个方法的来源。

| 文件 | 记什么 |
| --- | --- |
| [Paper_Index.csv](../locales/zh-CN/papers/templates/Paper_Index.csv) | 每篇论文占一行，放题名、标签、原文和详细记录的入口 |
| [record.json](../locales/zh-CN/papers/templates/record.json) | 每篇论文的详细记录，包括主要结果、实验条件和原文页码 |
| [Knowledge_Graph.csv](../locales/zh-CN/papers/templates/Knowledge_Graph.csv) | 每行记录两篇论文之间的一种关系，附上判断依据 |

## 建库和入库

建库方法见[安装](../README.zh-CN.md#安装)。索引表放在 `index/`，关系表放在 `graph/`，论文记录放在 `records/`。用 Google Drive 的话，两份 CSV 也可以换成 Google 表格，保留表头就行。

建好后，把论文链接或 PDF 发给 agent。agent 按 arXiv 编号、DOI 和题名去重后保存。能查到出处的关系才进表，拿不准的先留在论文记录里。
