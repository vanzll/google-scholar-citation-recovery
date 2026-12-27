# Google Scholar Citation Recovery

一个给 Codex 使用的 Google Scholar 引用找回 skill。它核查的是：**你的论文有没有漏收，同一篇论文的引用有没有分散在不同条目里。**

## 为什么不能只搜 arXiv 编号？

- **标题可能被解析错。** 这次查 DiffusionART 时，另一条 `[CITATION]` 把几位作者的名字拼进了标题。用标题中段、合作者和编号交叉查，才容易识别这种记录。
- **主页可能整篇漏收。** 逐篇查现有条目找不到完全缺席的论文。还要从个人主页、CV、会议论文集和合作者反查，再核对正式作者名单。
- **查到两条不等于能把引用数相加。** Safety Sidecar 的两条记录各有 2 引，核对后确实来自 4 篇不同论文；如果有 1 篇重叠，合并后就只该算 3 引。

这次最后一批找回了 3 篇论文、8 次引用。过程是添加 4 条索引记录、合并其中 1 对，再确认另外 37 篇没有变化。这个结果只代表该批次。

## 使用

把 [skill 目录](skills/google-scholar-citation-recovery) 安装到 `~/.codex/skills/google-scholar-citation-recovery`，在新会话中打开自己的学术主页。需要可操作浏览器才能修改；只读审计也可以从公开主页、发表清单和用户提供的材料开始。

**只查不改**

> 用 $google-scholar-citation-recovery 在 Edge 里全量检查我的 Google Scholar。逐篇找分散引用，也反查主页没收的论文。先列证据，不修改。

**按名单操作**

> 全量查，但只添加我确认的这三篇。同一作品的不同版本核实后合并，保留正式发表的记录，其他不要动。告诉我引用净增和没查完的部分。

如果 Scholar 没有索引某篇施引论文或没识别它的参考文献，修改个人主页不能直接补上那条引用。此时只报告缺口，不把别人的论文加到自己名下。

[工作流程](skills/google-scholar-citation-recovery/SKILL.md) · [检索与核验案例](skills/google-scholar-citation-recovery/references/search-playbook.md) · [Google Scholar 官方帮助](https://scholar.google.com/intl/en/scholar/citations.html)
