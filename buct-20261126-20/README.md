# 正文引用与文献列表对账 Skill（ref-citation-reconcile）

把正文中的数字引用标记与文末文献表逐条对账，找出未被引用、被多次引用、编号错位三类问题，输出对账表与三类问题汇总。

## 目录

- SKILL.md：Skill 本体（四个硬性目标、执行步骤、result.json 字段、自检清单、异常处理）
- templates/result-schema.json：result.json 的字段字典与示例
- README.md：本文档

## 使用流程

1. 读 /input/case.json（case_id、output_contract、材料路径）与 /input/task.md。
2. 抽取正文所有数字引用标记（含 [1-3]、[2,3] 复合标记）并展开。
3. 抽取文末文献表，记录序号与位置。
4. 逐条对账，判断未被引用、被多次引用、编号错位。
5. 输出对账表与三类问题汇总。
6. 写 /app/output/result.json（reconciliation、uncited、multi_cited、misaligned 等字段齐全）。

## 限制

- 条数以实际文件为准，不以题面数字代替。
- 每条结论必须落到具体正文位置与列表条目，证据不足标 [[待核]]。
- 正式案例由平台提供，本仓库不预置任何正式案例答案。
