---
name: ref-format-dedup
description: "Normalize a messy reference list into GB-T 7714 numeric order, merge duplicate entries with explicit evidence, and flag entries missing volume, issue, pages, or DOI."
---

# 参考文献格式统一与查重 Skill

把一份格式混乱的参考文献表（约 12 条，来源可为 BibTeX、RIS、EndNote、CNKI 导出、APA、GB/T 7714 或纯文本）逐条解析，统一为 GB/T 7714—2015 数字顺序制，合并重复条目并逐条给出合并依据，标出缺卷、缺期、缺页码、缺 DOI 的条目。本 Skill 只规定规则与方法，字段与内容的判断由模型完成，每条结论必须能回到原始条目核验，不能补造数据。

## 四个硬性目标

1. 挂得对（条目到字段）：每条原始文献按真实内容拆出作者、题名、年份、来源、卷、期、页码、DOI、文献类型、出版者、出版地等字段；字段名与内容错位要纠正，不凭来源标签猜测。
2. 编得顺（格式统一）：全部条目统一为 GB/T 7714—2015 顺序编码制，按最终条目首次出现顺序连续编号 [1] 到 [n]，作者列写法、标点、文献类型标识 [J] [M] [C] [D] [P] [R] [S] [EB/OL] 一致。
3. 收得净（查重归并）：同一文献以中英文题名、预印本与正式版、不同数据库导出、大小写或标点差异等形式重复出现时合并为一条，逐条写 merge_reason 与证据，不误合并。
4. 对得上（缺项如实标）：缺卷、缺期、缺页码、缺 DOI 的条目逐项标出 missing 与缺失字段清单；每项判定能回到原始条目，无法核验时标 [[待核]]。

## 执行步骤

### 第 1 步 读输入与约束

读 /input/case.json（取 case_id、任务要求、output_contract、材料路径）与 /input/task.md。材料即待整理的文献表，可能是 12 条混格式字符串，也可能是文件（.bib、.ris、.txt、.json、.docx）。确认目标制式为 GB/T 7714—2015 顺序编码制。以实际文件内容为准，不以题面标签代替真实字段。

### 第 2 步 逐条解析字段

逐条识别来源格式并拆出字段：BibTeX 的 author、title、journal、year、volume、number、pages、doi；RIS 的 AU、TI、JO、PY、VL、IS、SP、EP、DO；APA 的 Author (Year). Title. Journal, vol(issue), pages；GB/T 7714 的 作者. 题名[J]. 刊名, 年, 卷(期): 页码；CNKI 导出等。统一为 12 个字段：authors、title、year、container（刊名或书名或会议名或数据库名）、volume、issue、pages、doi、type（J/M/C/D/P/R/S/EB-OL）、publisher、place、url。字段缺失记 missing，不用其他字段顶替。作者列表、题名、页范围（连字符统一为半角 -）按 GB/T 7714 规范清洗。

### 第 3 步 归一化与重复判定

生成归一化键：有 doi 时以 doi 去掉大小写与尾随空格为主键；无 doi 时以「第一作者姓 + 年份 + 题名去除非字母数字字符后小写」为键。合并判据：同 doi 必合并；作者加年份加题名归一化后一致才合并；预印本与正式版内容或页码有实质差异时保留两条并在 change_log 注明；同名作者的不同文献、不同版本有实质差异时不合并。每条合并写 merge_reason 与 evidence（引用两个原始条目的 id 与关键字段）。

### 第 4 步 统一为 GB/T 7714 数字顺序制

按最终条目首次出现顺序编号 [1] 到 [n]，逐条输出规范格式字符串。期刊论文：作者. 题名[J]. 刊名, 年, 卷(期): 页码，有 DOI 时末尾加 DOI: 值；专著：作者. 书名[M]. 出版地: 出版者, 出版年: 页码；会议论文 [C]、学位论文 [D]、专利 [P]、报告 [R]、标准 [S]、网络文献 [EB/OL]（含 URL 与引用日期）同理。作者写法：三名及以内全列，超过三名列前三名后加「, 等」；西文作者姓前名后、名用缩写。

### 第 5 步 标出信息缺失

对每条最终条目逐项检查 volume、issue、pages、doi 四类字段：缺失的记入 missing_fields（如 ["volume","doi"]），该条置 missing 为 true。缺项条目不臆造页码或卷期；题名、刊名或 DOI 无法核验时标 [[待核]]。注意：书、标准、网络文献本就不一定有卷期，此时按该文献类型的适用字段判断，不把「该类型本无此字段」误判为信息缺失。

### 第 6 步 生成结构化结果

写 /app/output/result.json，必须是合法 JSON。状态由校验决定、不由乐观决定：全部原始条目解析成功且重复与缺失判定完成时 status 为 success；存在无法解析或无法判定合并的条目时 status 为 partial 并说明原因；材料损坏或完全无法解析时 status 为 failed。必含字段见下一节。

### 第 7 步 自检与复核

按自检清单逐项核验 result.json，任何一项失败都回到对应步骤修正后再提交。确认 result.json 是合法 JSON，且含 case_id、status、output_contract 全字段、references、merges、missing_report、sources、uncertainty、change_log。

## result.json 必含字段

- case_id：来自 /input/case.json。
- status：success、partial 或 failed，附原因。
- output_contract：把 /input/case.json 的 output_contract 每个字段原样复制并填写；若字段名不确定，在结果根上镜像一份，如 result["references"]。
- references：统一后文献表数组，每条含 id、number（[1] 到 [n]）、authors、title、year、container、volume、issue、pages、doi、type、publisher、place、url、formatted（GB/T 7714 字符串）、missing、missing_fields、source_ids（合并来源的原始条目 id 列表）。
- merges：合并记录数组，每条含 kept_id、merged_ids、merge_reason、evidence。
- missing_report：缺项汇总数组，每条含 item、missing_fields、detail。
- sources：引用到的原始条目或文件路径。
- uncertainty：未核验项（[[待核]]）与原因。
- change_log：编号重排、合并、字段纠正等改动记录。

## 自检清单（逐项 pass 或 fail）

1. 12 条原始条目是否每一条都被解析，无遗漏、无重复计数？
2. 每条最终条目是否都输出为 GB/T 7714 顺序编码制字符串且编号连续？
3. 重复条目是否已合并，且每条都有 merge_reason 与 evidence 能回到原始 id？
4. 是否存在误合并（同名作者不同文献、实质差异版本被并成一条）？
5. 缺卷、缺期、缺页码、缺 DOI 的条目是否逐项标出 missing 与 missing_fields？
6. 每条判定的字段与数字是否都能在原始条目中找到出处？
7. result.json 是否合法 JSON，且含 case_id 与 output_contract 全字段？

## 异常处理

- 来源格式无法识别：保留原始字符串，status 置 partial 并在 uncertainty 说明，不硬猜字段。
- 字段缺失：记 missing，不补造；题名或刊名也无法核验时标 [[待核]]。
- DOI 重复但作者或题名冲突：优先按 DOI 合并，冲突在 change_log 记录。
- 无 DOI 且题名归一化后疑似重复但作者不同：不合并，标 [[歧义]] 保留两条。
- 编号冲突：按最终条目首次出现顺序重排并在 change_log 记录。
- 网络文献缺少访问日期：访问日期记 missing，不臆造。
- 材料损坏或为空：status 置 failed 并说明原因。

## 预算

模型请求不超过 64 次、运行不超过 900 秒；先在内存中完成字段解析、判重与缺项检查，再一次性写 result.json，避免逐条多次读写。超时前先落盘部分结果。

## 资源

templates/result-schema.json（字段字典、判重判据与示例，不冒充正式案例结果）、README.md。核心整理按本文规则完成。
