# Research Desk

[English](README.md) | 简体中文

用于管理论文、笔记和研究问题的 agent skill。它根据你的请求，调用论文库、知识库或研究问题库的规则。内容存成 Markdown、CSV 和 JSON，放在 Google Drive 或本地文件夹。在 Google Drive 中，两份 CSV 可以换成 Google 表格。

[论文库](papers/README.zh-CN.md) · [知识库](knowledge/README.zh-CN.md) · [研究问题库](questions/README.zh-CN.md)

## 安装

| 使用环境 | 安装方式 | 资料库位置 |
| --- | --- | --- |
| [本地 Codex](https://learn.chatgpt.com/docs/build-skills) | 直接安装为 skill | 本地文件夹或 Google Drive |
| [ChatGPT 网页端和手机端](https://learn.chatgpt.com/docs/build-plugins) | 用 `@Plugin Creator` 把 skill 打包成私有插件（需有创建权限） | Google Drive |
| Claude Code | 直接安装为 skill | 本地文件夹或 Google Drive |
| Claude 聊天 | 让 Claude 打包成 ZIP，再上传安装 | Google Drive |

使用本地文件夹时，不需要连接 Google Drive。资料库放在 Google Drive 时，先连接好并打开读写权限。检索只需读取，建库和入库还需要写入。Claude 需要连接 Google Drive 和 Google Sheets，Codex 和 ChatGPT 需要 Google Drive 插件。

把下面这句话发给 agent，附上资料库路径或 Google Drive 文件夹链接。

```text
请阅读 https://github.com/Zhangism/research-desk 里的 SETUP.md，
按当前环境安装并初始化 research-desk。
```

同时用 Codex 和 ChatGPT 时，两边连接 Google Drive，指定同一个文件夹就能共用已有索引。

新库的文件夹名、规则、模板和写入内容都用创建时的语言。项目默认是英文，用中文创建时直接采用附带的[中文版](locales/zh-CN/)。可以选择启用哪些库，沿用默认设计，或让 agent 参考已有笔记提出调整建议，确认后再改。

## 规则调用

| 你的请求 | 调用的规则 |
| --- | --- |
| 收录或查找论文，查论文之间的关系 | 论文库 |
| 保存讨论中的知识，查阅或整理卡片 | 知识库 |
| 讨论选题，查重，设计方法，更新问题进展 | 研究问题库 |

涉及多个库的请求按步骤依次调用。例如精读论文时，先入库，再提炼知识卡。

## 论文库

[![论文关系图。每个点代表一篇论文，颜色区分研究方向。](papers/assets/paper-network.zh-CN.svg)](papers/README.zh-CN.md)

- **入库论文去重。** 按 arXiv 编号、DOI 和题名查重，预印本和正式版归到同一条记录。
- **记录关系依据。** 写明两篇论文怎样关联，例如扩展、沿用方法或作为实验对照，并附上理由和原文位置。只有关键词相同不算，拿不准的留在候选里。
- **区分结论来源。** 作者报告、复核结果和推断分开记录。数字附上实验条件、论文版本和页码。

上图由作者自己的论文库绘制。论文和关系存在两张表里，你的 agent 可以据此画出你的关系图。

## 知识库

[![L1 原子知识包括概念、定义、定理、公式，以及个人观点与研究判断。L2 组合知识包括方法与算法、数学推导、方法对比、论文精读、工程与科研实践。L3 知识地图提供主题脉络与导航。](knowledge/assets/card-levels.zh-CN.svg)](knowledge/README.zh-CN.md)

- **知识分层。** L1 记录单个概念或判断，L2 把它们组织成方法、推导、对比和论文精读，L3 按主题链接前两层。
- **定义复用。** 概念的定义写在 L1 卡片中，其他卡片用链接引用。
- **新旧知识比对。** 重复的跳过，缺的条件补进旧卡，独立的知识建新卡。说法矛盾时并列两边的依据，等待核实。被替代的旧说法留在变更日志里。
- **批量改动确认。** 一次要新增超过 10 张卡，或涉及替代、矛盾时，agent 先列清单给你确认。

## 研究问题库

[![从实际任务中找到研究问题，结合论文库和知识库设计方法，根据对照实验的结果调整。](questions/assets/research-status.zh-CN.svg)](questions/README.zh-CN.md)

- **选题来源。** 现有方法的局限、还没人覆盖的场景，或一个值得检验的想法。
- **问题卡。** 记录最接近的工作、准备怎么改、最小的检验办法，以及不同结果对应的决定。每个问题有固定编号，例如 `R001`，下次报编号就能接着讨论。
- **阶段变更确认。** 立项、完成和放弃由你确认。AI 的建议单独标明，放弃的理由也会保留。
- **查重范围。** 没找到类似工作时，记下检索时间和范围，不据此判断想法是新的。

## 三个库的关联

知识库的来源登记表用论文 ID 和版本注明每张卡的出处，问题卡链接最接近的论文和用到的知识卡。每个库也可以单独使用。

## 免责声明

本项目目前只有一位用户测试过，好评率 100%。这位用户恰好就是作者本人。样本量 N = 1，因此无法提供误差棒，结果也未经同行评审。

如果它帮你想出了好课题，功劳归你。如果论文被拒，请先怀疑二号审稿人。

## 许可证

[MIT](LICENSE)。个人使用和商用均免费。
