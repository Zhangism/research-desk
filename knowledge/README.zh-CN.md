# 知识库

[English](README.md) | 简体中文

[操作规则](../locales/zh-CN/knowledge/AGENTS.md) · [空白模板](../locales/zh-CN/knowledge/templates/) · [返回首页](../README.zh-CN.md)

同一个概念可以出现在好几种方法里。定义和适用条件写在一张原子知识卡里，各种方法直接链接到这张卡。以后有了更准确的解释，只用改一处。

![L1 原子知识、L2 组合知识、L3 知识地图的分层与类型](assets/card-levels.zh-CN.svg)

## 建库和记录

建库方法见[安装](../README.zh-CN.md#安装)。根目录的 [INDEX.md](../locales/zh-CN/knowledge/templates/INDEX.md) 是总索引，另有三个文件夹。知识层级由卡片的 [`type` 字段](../locales/zh-CN/knowledge/AGENTS.md#2-内容和命名)区分。

| 文件夹 | 放什么 |
| --- | --- |
| `知识/` | 按[卡片模板](../locales/zh-CN/knowledge/templates/card.md)写的 Markdown 文件。三个层级的卡片都放在这里 |
| `原材料/` | 原始资料。`README.md` 是[来源登记表](../locales/zh-CN/knowledge/templates/sources.md)，记下哪些卡片用到了这份材料 |
| `记录/` | `变更日志.md` 记录改动和理由，格式见[变更日志模板](../locales/zh-CN/knowledge/templates/changes.md) |

讨论告一段落时，告诉 agent 要保留哪部分。卡片之间用 `[[标题]]` 互相引用，找笔记时从索引或知识地图进去。
