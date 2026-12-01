---
name: ref-citation-reconcile
description: "Reconcile in-text numeric citation markers with the end reference list to detect uncited, multiply-cited, and misaligned entries, and output a reconciliation table."
---

# 正文引用与文献列表对账 Skill

把正文中的数字引用标记（如 [1]、[2,3]、[1-3]、[1,3,5]）与文末文献表逐条对账，找出「未被引用、被多次引用、编号错位」三类问题，输出可复核的对账表与三类问题汇总。本 Skill 只规定规则与方法，内容判断由模型完成，每条结论必须落到具体正文位置与列表条目，不能猜。

## 四个硬性目标

1. 挂得对（标记定位）：准确抽取正文每一处引用标记及其位置（段落与句子），识别 [n]、[a,b]、[a-b]、[a-c] 等复合标记，展开成单个编号并保留原标记。
2. 编得顺（编号一致）：正文标记编号、文末列表序号、交叉引用（见第 n 条）三者对齐，编号连续且与列表位置一致。
3. 收得净（问题分类）：把每个问题归入三类——未被引用、被多次引用、编号错位——给出位置与证据，不混类、不漏报、不重复计数。
4. 对得上（逐条可核验）：每个结论都指向具体正文位置与列表条目 id，证据不足时标 [[待核]]，不把猜测当结论。

## 执行步骤

### 第 1 步 读输入与约束

读 /input/case.json（取 case_id、任务要求、output_contract、材料路径）与 /input/task.md。材料含正文（约 20 处引用标记）与文末文献表（约 22 条）。以实际文件内容为准，条数以实际为准，不以题面数字代替。

### 第 2 步 抽取正文引用标记

用正则抽取正文中所有数字引用标记：`\[(\d+(?:[-,，]\s*\d+)*)\]`，覆盖 [1]、[2,3]、[1-3]、[1,3,5] 及带空格的 [2, 3]。逐处记录 citation_marker（原文标记）、position（段落与句子定位）、expanded_numbers（展开后的编号列表，[1-3] 展开为 1、2、3）、occurrence_order（按出现顺序的序号）。同一句多处标记分别记录，不合并。引用标记出现在图表注或附录时同样抽取并标注位置类型。

### 第 3 步 抽取文末文献表

逐条解析文末列表，记录 list_index（该条在列表中的位置即序号）、ref_id（条目内部标识）、formatted（原文）、authors、title、year。得到列表总条数 N，以实际为准。检查列表序号是否从 1 连续递增。

### 第 4 步 逐条对账

对文末每一条 list_index 等于 i（i 从 1 到 N）做三查：

- 是否被引用：编号 i 是否出现在正文展开编号集合中；未出现则该条未被引用（dangling）。
- 被引用次数：展开编号集合中编号 i 出现的总次数；次数大于等于 2 则该条被多次引用，记录全部出现位置。
- 编号是否错位：正文中编号 i 首次出现的次序是否等于 i；正文引用了一个文末不存在的编号（越界或缺失）记为 orphan；文末序号与位置不一致（如第 5 条写成 [7]）记为错位。

### 第 5 步 输出对账表与三类问题汇总

对账表每行覆盖一条文献（覆盖全部 N 条）：list_index、ref_id、cited_count、cited_positions、status（ok、uncited、multi_cited、misaligned 或组合）、problem（对应三类问题或空）、evidence。另输出三类问题汇总：uncited（未被引用条目清单）、multi_cited（被多次引用条目及次数与位置）、misaligned（编号错位清单：orphan 编号、越界编号、序号与位置不一致）。

### 第 6 步 生成结构化结果

写 /app/output/result.json。状态由校验决定：正文标记与文末列表都成功抽取、对账完成、三类问题分类清楚时 status 为 success；有标记无法解析或列表条目无法定位时 status 为 partial；材料损坏时 status 为 failed。

### 第 7 步 自检与复核

按自检清单逐项核验，失败则回修。确认 result.json 合法 JSON，含 case_id、status、output_contract 全字段、in_text_markers、reference_list、reconciliation、uncited、multi_cited、misaligned、sources、uncertainty、change_log。

## result.json 必含字段

- case_id、status、output_contract（逐字段复制并填写）。
- in_text_markers：每处引用标记（citation_marker、position、expanded_numbers、occurrence_order）。
- reference_list：文末列表逐条（list_index、ref_id、formatted、authors、title、year）。
- reconciliation：对账表（list_index、ref_id、cited_count、cited_positions、status、problem、evidence）。
- uncited：未被引用条目清单。
- multi_cited：被多次引用条目及次数与位置。
- misaligned：编号错位清单。
- sources、uncertainty、change_log。

## 自检清单（逐项 pass 或 fail）

1. 正文约 20 处标记是否全部抽取，复合标记是否展开正确？
2. 文末列表是否逐条解析，序号与位置是否记录？
3. 未被引用的条目是否全部找出，证据是否指向该条 list_index？
4. 被多次引用的条目是否给出次数与全部位置？
5. 编号错位是否覆盖「正文引用缺失条目、越界编号、序号与位置不一致」三种情况？
6. 每条结论是否同时落到具体正文位置与列表条目，可复核？
7. result.json 是否合法 JSON，且含 case_id 与 output_contract 全字段？

## 异常处理

- 标记格式异常（[2, 3] 带空格、[1一3] 全角连字符）：先归一化再展开；无法解析标 [[待核]]。
- 正文使用著者—出版年制（如 (Smith, 2020)）而非数字制：若题面要求数字制则先转换再对账，转换规则在 change_log 记录。
- 文末条目数量与题面不符：以实际文件为准并注明实际条数。
- 同一编号被多次引用但序号正常：归入 multi_cited，不算编号错位。
- 正文出现重复编号但文末只有一条且位置正确：记 multi_cited 而非错位。
- 材料损坏：status 置 failed 并说明原因。

## 预算

模型请求不超过 64 次、运行不超过 900 秒；先抽取再对账，一次性写 result.json，避免逐条多次读写。

## 资源

templates/result-schema.json（字段字典与示例，不冒充正式案例结果）、README.md。核心对账按本文规则完成。
