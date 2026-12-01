# 检索式与证据链整理 Skill（ref-search-evidence）

围绕给定主题，拆解可检索概念，写出可复现的检索式（数据库、时间范围、布尔逻辑、字段限定），并整理 5 篇入选文献的入选理由与排除理由，形成从检索到证据的可复核链条。

## 目录

- SKILL.md：Skill 本体（四个硬性目标、执行步骤、result.json 字段、自检清单、异常处理）
- templates/result-schema.json：result.json 的字段字典与示例
- README.md：本文档

## 使用流程

1. 读 /input/case.json（case_id、output_contract、主题或材料路径）与 /input/task.md。
2. 把主题拆成核心概念，列中英文词、同义词、缩写与受控词。
3. 写主检索式与 1 到 2 条扩展或限定检索式（数据库、时间范围、布尔逻辑、字段限定）。
4. 记录证据链：检索、去重、初筛、精读、入选每一步的数量与依据。
5. 整理 5 篇入选文献的来源、入选理由与排除理由。
6. 写 /app/output/result.json（concepts、search_queries、evidence_chain、included_references 等字段齐全）。

## 限制

- 检索式必须可复制重跑；命中数为估计值时标 estimate。
- 入选理由与主题直接匹配，不能写空话；文献来源真实可核验。
- 正式案例由平台提供，本仓库不预置任何正式案例答案。
