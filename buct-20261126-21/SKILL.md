---
name: ref-search-evidence
description: "Build a reproducible literature search query with database, time range, and Boolean logic, and organize five included references with inclusion and exclusion reasons."
---

# 检索式与证据链整理 Skill

围绕给定主题，把研究问题拆成可检索的概念，写出可复现的检索式（数据库、时间范围、布尔逻辑、字段限定、截词），并整理 5 篇入选文献的入选理由与排除理由，形成从检索到证据的可复核链条。本 Skill 只规定规则与方法，内容判断由模型完成，每条入选文献必须注明来源且真实可核验。

## 四个硬性目标

1. 挂得对（概念到关键词）：把主题拆成若干可检索概念，每个概念列中英文词、同义词、上位或下位词、缩写与受控词（如 MeSH、Emtree），不遗漏核心概念、不混入无关概念。
2. 编得顺（检索式可复现）：每条检索式写明数据库、时间范围、布尔逻辑（AND、OR、NOT）、字段限定（TI、AB、MH、TS 等）与截词或通配符，任何人照式重跑得到同一结果集。
3. 收得净（证据链闭环）：检索到命中数、去重、题名与摘要初筛、全文精读、入选，每一步记录数量与依据，5 篇入选文献逐条注明来源。
4. 对得上（入选或排除有理）：每篇入选文献给入选理由，每篇被排除的候选给排除理由，理由与主题直接匹配、可复核，证据不足时标 [[待核]]。

## 执行步骤

### 第 1 步 读输入与约束

读 /input/case.json（取 case_id、任务要求、output_contract、主题或材料路径）与 /input/task.md。确认主题语句、可选数据库范围、时间范围要求（如近 5 年、不限年份、指定起止年）。以实际材料为准。

### 第 2 步 概念拆解与关键词表

把主题拆成 2 到 5 个核心概念（如研究对象、方法、指标、条件、人群），每个概念列中文词、英文词、同义词、缩写、上位或下位词、受控词。同义词之间用 OR 连接，不同概念之间用 AND 连接。概念歧义时并列标注并给出限定词。

### 第 3 步 写检索式

为指定数据库（PubMed、Web of Science、Scopus、IEEE、CNKI、万方等）写主检索式，每条含：数据库名、时间范围（起止年并说明为何取该范围）、完整布尔表达式（AND、OR、NOT 大写、括号成对）、字段限定（TI 为题名、AB 为摘要、MH 为 MeSH、TS 为主题）、截词符（如 * 或 $）与短语引号。写完主检索式后，给 1 到 2 条扩展或限定检索式（如限语言、限文献类型、限期刊）。检索式必须可直接复制运行。

### 第 4 步 记录证据链

按检索流程记录：数据库、检索式、命中数、去重后数量、题名与摘要初筛后数量、全文精读后数量、入选 5 篇。每一步数量如实填写；命中数为估计值时标 estimate 并说明。每一步排除数量与排除原因一并记录。

### 第 5 步 整理 5 篇入选文献

对 5 篇入选文献逐条写：ref_id、full_reference（GB/T 7714 或 APA 规范格式）、source（数据库名或 DOI 或 URL）、inclusion_reason（与主题哪个概念、哪类证据匹配，写具体）、exclusion_reason（若曾作为候选，说明为何排除同类但未入选的备选，或说明该文献比落选者更合适）。入选理由必须与主题直接相关，不能写「相关性强」这类空话。每条文献的真实性经 DOI 或数据库核验，编造或错配标 [[待核]]。

### 第 6 步 生成结构化结果

写 /app/output/result.json。状态由校验决定：概念拆解、检索式、证据链、5 篇入选与理由都完整且自洽时 status 为 success；检索式或理由有缺口时 status 为 partial；主题无法解析或材料损坏时 status 为 failed。

### 第 7 步 自检与复核

按自检清单逐项核验，失败则回修。确认 result.json 合法 JSON，含 case_id、status、output_contract 全字段、concepts、search_queries、evidence_chain、included_references、excluded_candidates、sources、uncertainty、change_log。

## result.json 必含字段

- case_id、status、output_contract（逐字段复制并填写）。
- concepts：概念与关键词表（concept、zh_terms、en_terms、synonyms、controlled_vocab）。
- search_queries：检索式数组（database、time_range、query、field_tags、notes、reproducible）。
- evidence_chain：检索流程数组（step、count、note、estimate）。
- included_references：5 篇入选（ref_id、full_reference、source、inclusion_reason、exclusion_reason）。
- excluded_candidates：被排除候选及排除理由。
- sources、uncertainty、change_log。

## 自检清单（逐项 pass 或 fail）

1. 主题是否拆出全部核心概念，同义词与受控词无遗漏？
2. 检索式是否含数据库、时间范围、布尔逻辑、字段限定，可复制重跑？
3. 布尔表达式括号是否成对、AND 或 OR 或 NOT 是否大写、同义词用 OR 概念间用 AND？
4. 证据链每步是否有数量与依据，估计值是否标 estimate？
5. 5 篇入选是否逐条有来源、入选理由与排除理由，理由是否与主题直接匹配？
6. 每条入选文献的真实性是否可经 DOI 或数据库核验，编造或错配是否标 [[待核]]？
7. result.json 是否合法 JSON，且含 case_id 与 output_contract 全字段？

## 异常处理

- 数据库不确定：写明默认数据库与可替换数据库，检索式字段标签随数据库调整。
- 主题含歧义概念：在 concepts 中并列标注并给出限定词，不擅自选一个。
- 命中数为 0 或过少：回查关键词同义词与截词，调整检索式并在 change_log 记录。
- 入选文献不足 5 篇：如实报告已有篇数，status 置 partial，不补造文献。
- 文献来源无法核验：标 [[待核]] 并说明。
- 材料损坏：status 置 failed 并说明原因。

## 预算

模型请求不超过 64 次、运行不超过 900 秒；先拆概念再写检索式与证据链，一次性写 result.json。

## 资源

templates/result-schema.json（字段字典与示例，不冒充正式案例结果）、README.md。核心整理按本文规则完成。
