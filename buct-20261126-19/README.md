# 参考文献格式统一与查重 Skill（ref-format-dedup）

把格式混乱的参考文献表（约 12 条）统一为 GB/T 7714—2015 数字顺序制，合并重复条目并写清依据，标出缺卷、缺期、缺页码、缺 DOI 的条目。

## 目录

- SKILL.md：Skill 本体（四个硬性目标、执行步骤、result.json 字段、自检清单、异常处理）
- templates/result-schema.json：result.json 的字段字典、判重判据与示例
- README.md：本文档

## 使用流程

1. 读 /input/case.json（case_id、output_contract、材料路径）与 /input/task.md。
2. 逐条解析 12 条混格式文献，拆出作者、题名、年份、来源、卷、期、页码、DOI、文献类型等字段。
3. 按 DOI 或「作者 + 年份 + 题名归一化」判重并合并，逐条写 merge_reason 与 evidence。
4. 统一为 GB/T 7714—2015 顺序编码制，编号连续。
5. 标出缺卷、缺期、缺页码、缺 DOI 的条目。
6. 写 /app/output/result.json（references、merges、missing_report 等字段齐全）。

## 限制

- 字段缺失记 missing 不补造；无法核验标 [[待核]]。
- 同名作者不同文献、不同版本有实质差异时不合并。
- 正式案例由平台提供，本仓库不预置任何正式案例答案。
