# Báo cáo Lab Day 17 — Agent Knowledge Base

> Sao chép tệp này thành `REPORT.md` ở gốc repo. Tối đa 4 trang. Mỗi nhận định nên dẫn về một con số hoặc một câu hỏi cụ thể (`q11`, `q14`…).

**Họ tên:** Nguyễn Tài Minh Huy
**MSSV:** 2A202603828
**Provider / model:** `LLM_PROVIDER=openai`,
`MODEL_STRONG=openai/gpt-4.1-mini`,
`MODEL_FAST=openai/gpt-4o-mini`

## 0. Đọc repo (mục 0.1)

1. Vì sao benchmark công bằng giữa các hệ thống? Token của các thread song song được cộng vào đâu?
Cùng bộ 25 câu hỏi, cùng cấu hình model và chung hàm chat(). Token của worker được cộng vào Usage của thread cha thông qua _merge() và _lock.


2. Metadata của một trang trong `data/raw/`; `prev/next`, `links`, `symbols` dùng ở phần nào?
url, title, section, prev, next, links, symbols, slug. prev/next và links hỗ trợ điều hướng tài liệu; symbols hỗ trợ xây dựng Knowledge Graph và GraphRAG.


3. Các loại câu hỏi trong `questions.json`; loại nào bạn đoán flat RAG sẽ thua (ghi lại để đối chiếu ở mục 7)?
13 single-hop, 4 multi-hop, 2 aggregation, 3 cross-component, 1 conflict và 2 unanswerable.


## 1. Khám phá corpus

| Section | Số trang |
|---|---:|
| timeline-js | 24 |
| timeline-react | 21 |
| examples | 13 |
| features | 12 |
| installing | 10 |
| basics | 8 |
| best-practices | 7 |
| integrations | 6 |
| about | 5 |
| graph-nexus | 3 |
| site | 1 |
| **Tổng cộng** | **110** |

- Trang dài nhất: `graph-nexus-timeline-js-api`
  (41.246 ký tự).
- Trang ngắn nhất: `examples-teammessages`
  (105 ký tự).
- Số cặp gần trùng: 16 cặp, liên quan đến 32 trang.
- Phương pháp: Jaccard Similarity, 5-word shingles,
  threshold = 0.5.
- Cặp tương đồng cao nhất:
  `graph-nexus-timeline-js-handling-time`
  và `graph-nexus-timeline-react-handling-time` (0.9784).
- Top symbols:
  - `Chart.load`: 12 trang.
  - `Chart.layout`: 10 trang.
  - `Chart.foreground`: 8 trang.

Nhận xét (2–4 câu): Corpus có 16 cặp tài liệu gần trùng lặp, đặc biệt giữa JavaScript và React, nên hệ thống có thể truy xuất nhầm tài liệu. Độ dài các trang chênh lệch lớn, từ 105 đến 41.246 ký tự, khiến việc chia chunk và giữ đủ ngữ cảnh trở nên khó khăn. Ngoài ra, `Chart.load` xuất hiện trong 12 trang khác nhau, cho thấy thông tin nằm rải rác ở nhiều tài liệu và một chunk có thể không đủ để trả lời câu hỏi.

## 2. Chunking, BM25, flat RAG

| Metric | Fixed | Heading |
|---|---:|---:|
| Số chunks | 499 | 808 |
| Median (chars) | 1200 | 386 |
| Max (chars) | 1200 | 3578 |

| Câu hỏi | Gold page | Fixed top-6 | Heading top-6 |
|---|---|---|---|
| q01 | graph-nexus-integrations-webgl | Có | Có |
| q02 | graph-nexus-integrations-webgl | Có | Có |
| q03 | graph-nexus-basics-layout-basics | Có | Có |
| q04 | graph-nexus-basics-combos, graph-nexus-basics-layout-basics | Có | Có |
| q05 | graph-nexus-features-self-links | Có | Có |

Hit@6: Fixed 5/5 (100%), Heading 5/5 (100%).

CP2 unit tests: 4 passed.
Full test suite: 8 passed, 12 failed (remaining TODOs).

Vì sao breadcrumb và tokenizer tách `camelCase` giúp BM25?

## 3. Agentic loop

### 3.1. Kết quả kiểm thử

- CP3 unit tests: 3 passed, 17 deselected.
- Full test suite: 11 passed, 9 failed.
- 9 tests còn lại thuộc các TODO của Part 4–7.
- Kiểm thử OpenRouter thực tế: thành công.

### 3.2. Kết quả thực nghiệm

| Question | Steps | Actions | Sufficient | Context tokens |
|---|---:|---|---|---:|
| q01 - WebGL support | 1 | answer | True | 266 |
| q06 - Self links | 1 | answer | True | 820 |
| q17 - Beta features | 1 | answer | True | 791 |
| q18 - API deprecation | 1 | answer | True | 585 |
| 3D + Map mode | 1 | answer | False | 523 |
| License cost | 3 | search → search → search | False | 1109 |

### 3.3. Single-hop, Multi-hop và Unanswerable

**Single-hop:**
- Question: q01.
- Steps: 1.
- Sufficient: True.
- API được trả về: GraphNexus.webGLSupport().

**Multi-hop:**
- Questions: q06, q17, q18.
- Cả ba câu đều có sufficient=True ngay bước đầu tiên.
- Chưa quan sát được action follow_links.

**Unanswerable:**
- Question: Commercial Nexus license cost.
- Steps: 3.
- Sufficient: False.
- Final answer: "The documentation does not cover this."

### 3.4. So sánh Flat RAG và Agentic RAG

Question: q01 - WebGL support.

| Metric | Flat RAG | Agentic RAG |
|---|---:|---:|
| LLM calls | TODO | TODO |
| Cached calls | TODO | TODO |
| Input tokens | TODO | TODO |
| Output tokens | TODO | TODO |
| Context tokens | TODO | 266 |
| Cost (USD) | TODO | TODO |

### 3.5. Nhận xét và hạn chế

- Multi-hop questions:
  TODO: Giải thích vì sao retrieval ban đầu đã đủ
  evidence cho q06, q17 và q18.

- Controller inconsistency:
  Câu hỏi 3D + Map mode có sufficient=False
  nhưng action=answer.
  TODO: Phân tích ảnh hưởng của trường hợp này.

- Abstention:
  Agent không đưa ra giá license khi tài liệu
  không cung cấp thông tin tương ứng.

- Follow links:
  Chưa quan sát được action follow_links
  trong các lần chạy thực tế.

- Cost and latency:
  TODO: Nhận xét sau khi có kết quả so sánh
  Flat RAG và Agentic RAG.


## 4. Compiled wiki

### 4.1. Wiki Compilation Results

| Metric | Smoke Test | Full Build |
|---|---:|---:|
| Pages | 10 | 110 |
| Topics | 7 | 22 |
| Near duplicates | 0 | 16 |
| Reported conflict lines | 0 | 5 |
| LLM calls | 17 | 22 |
| Input tokens | 10848 | 57094 |
| Output tokens | 4800 | 20676 |
| LLM seconds | 76.9 | 363.4 |
| Cost USD | 0.0095 | 0.0559 |

### 4.2. Validation

- CP4 unit tests: 2 passed, 18 deselected.
- Full test suite: 13 passed, 7 failed.
- Full corpus coverage: 110 pages.
- 22 topic articles generated.
- index.md generated.
- _lint.md generated.

### 4.3. Near Duplicate Detection

- Method: Jaccard similarity on 5-word shingles.
- Threshold: 0.5.
- Duplicate pages detected: 16.
- Canonical selection: lexicographical slug ordering.

Example:

graph-nexus-timeline-react-accessibility
-> graph-nexus-timeline-js-accessibility

### 4.4. Conflict Detection

- Reported conflict lines: 5.
- Unique explicitly marked conflicts: 1.
- Topic: dependencies-security.
- Source A: graph-nexus-timeline-js-obfuscation-requirements.
- Source B: graph-nexus-best-practices-obfuscation-requirements.
- Conflict subject: JavaScript source code obfuscation.

### 4.5. Wiki Question Answering

| Question | Observed result |
|---|---|
| 3D view with map mode | Cannot be used together effectively |
| Aggregate links beta | Production use is possible, but breaking changes may occur |
| JavaScript obfuscation | Required for Nexus Core, not required for Timeline |

Retrieved wiki topics:

- Test 1: 3d-view, layouts.
- Test 2: aggregate-links, versions-upgrading.
- Test 3: dependencies-security, frameworks, build-typescript.

### 4.6. Operational Incident

- Error: HTTP 402.
- Cause: insufficient OpenRouter credits.
- Previous available balance: -0.16 USD.
- Credits replenished: 5.00 USD.
- Available balance after replenishment: 4.84 USD.
- Recovery: resumed full wiki compilation.
- Workers: 4.
- Existing enrichment cache was preserved.
- Final full build: successful.

### 4.7. Limitations and Analysis

- TODO: Explain whether the detected obfuscation
  conflict is a true contradiction or a
  component-specific difference.
- TODO: Explain why reported conflict lines differ
  from explicitly marked conflicts.
- TODO: Compare Compiled Wiki answers with
  Agentic RAG answers.
- The reported Full Build cost does not represent
  the total cost of all previous CP4 attempts.

## 5. Knowledge graph

### 5.1. Knowledge Graph Build Results

| Metric | Offline | Smoke Test | Full Build |
|---|---:|---:|---:|
| Pages | 110 | 10 | 110 |
| Nodes | 398 | 84 | 1466 |
| Edges | 1557 | 135 | 4518 |
| Node types | 4 | 8 | 12 |
| Relationship types | 6 | 6 | 15 |
| LLM calls | 0 | 10 | 100 |
| Input tokens | 0 | 4287 | 134144 |
| Output tokens | 0 | 3268 | 71872 |
| LLM seconds | 0 | 56.3 | 1177.3 |
| Cost USD | 0 | 0.0069 | 0.1687 |

### 5.2. Node Distribution

| Node Type | Count |
|---|---:|
| Feature | 327 |
| Symbol | 266 |
| Option | 265 |
| Value | 209 |
| Page | 110 |
| Method | 99 |
| Event | 49 |
| Library | 49 |
| Component | 42 |
| Mode | 28 |
| Section | 11 |
| Object | 11 |
| Total | 1466 |

### 5.3. Relationship Distribution

| Relationship | Count |
|---|---:|
| MENTIONED_IN | 1487 |
| RELATED | 580 |
| MENTIONS | 434 |
| MEMBER_OF | 415 |
| CONFIGURED_BY | 377 |
| LINKS_TO | 347 |
| REQUIRES | 214 |
| PART_OF | 171 |
| DEFAULT_IS | 149 |
| IN_SECTION | 110 |
| NEXT | 95 |
| ALTERNATIVE_TO | 54 |
| IGNORES | 54 |
| INCOMPATIBLE_WITH | 21 |
| REPLACED_BY | 10 |
| Total | 4518 |

### 5.4. Graph Layers

| Layer | Edges |
|---|---:|
| Deterministic | 1401 |
| Extracted | 1050 |
| Derived | 2067 |
| Total | 4518 |

### 5.5. Validation

- CP5 unit tests: 3 passed, 17 deselected.
- Full test suite: 16 passed, 4 failed.
- Remaining failed tests belong to Part 6 and Part 7.
- Offline graph build: successful.
- LLM smoke test: successful.
- Full knowledge graph build: successful.
- Corpus coverage: 110/110 pages.
- Generated artifacts:
  - out/graph.json
  - out/graph.graphml

### 5.6. Cost and Cache

- Smoke test cost: 0.0069 USD.
- Full build cost: 0.1687 USD.
- Total reported CP5 build cost: 0.1756 USD.
- Total LLM calls: 110.
- The full build reused extraction results
  from the first 10 pages.
- Only the remaining 100 pages required
  additional extraction calls.

### 5.7. Limitations and Analysis

- TODO: Inspect representative extracted triples
  and verify their evidence against source pages.
- TODO: Explain how the extracted and derived
  layers support multi-hop retrieval.
- Stretch SIMILAR_TO relationships not implemented.
- GraphRAG evaluation will be conducted in Part 6.

## 6. GraphRAG

### 6.1. GraphRAG Implementation

- Seed selection: entity matching and BM25 page retrieval.
- Graph expansion: Breadth-First Search (BFS).
- Traversal direction: incoming and outgoing edges.
- Hop limit and hub cut-off applied.
- Structural relationship filtering applied.
- Evidence: graph facts and source passages.
- Hybrid RAG: graph evidence combined with flat retrieval.

### 6.2. Unit Test Results

- CP6 unit tests: 2 passed, 18 deselected.
- Full test suite: 18 passed, 2 failed.
- The remaining two tests belong to Part 7.

### 6.3. Offline Graph Queries

| Query | Result |
|---|---|
| map mode | Successful |
| Chart.layout | Successful |

Representative relationships:

- map mode -[INCOMPATIBLE_WITH]-> view3d
- map mode -[REQUIRES]-> Leaflet
- map mode -[PART_OF]-> Nexus
- Chart.layout -[CONFIGURED_BY]-> LayoutOptions
- Chart.layout -[REQUIRES]-> Chart instance

### 6.4. GraphRAG and Hybrid RAG Evaluation

| Metric | Graph 3D | Hybrid 3D | Graph q06 | Hybrid q06 |
|---|---:|---:|---:|---:|
| Seeds | 6 | 6 | 9 | 9 |
| Subgraph nodes | 301 | 301 | 233 | 233 |
| Subgraph edges | 603 | 603 | 430 | 430 |
| Retrieved pages | 6 | 6 | 6 | 7 |
| Answer generated | Yes | Yes | Yes | Yes |
| Source citations | Yes | Yes | Yes | Yes |

### 6.5. Question Answering Results

Question 1: Can I use the 3D view together with map mode?

- GraphRAG: No. Map mode is always 2D.
- Hybrid RAG: No. The view3d option is ignored in map mode.
- Source: graph-nexus-features-3d-view.

Question 2 (q06): Do self links affect PageRank or degree scores?

- GraphRAG: No.
- Hybrid RAG: No.
- Both systems retrieved the self-links documentation.
- Hybrid RAG additionally retrieved:
  graph-nexus-features-graph-centrality.

### 6.6. Comparison

| System | 3D and Map Mode |
|---|---|
| Agentic RAG | Answer generated, sufficient=False |
| Compiled Wiki | Answer generated |
| GraphRAG | Detailed answer with citations |
| Hybrid RAG | Direct answer with citations |

### 6.7. Limitations and Analysis

- Entity aliases observed: Leaflet and Leaflet.js.
- Some extracted relations require manual semantic validation.
- Broad entity seeds observed: view, mode, chart, links.
- Evaluation sample: two questions and four answer runs.
- Full benchmark accuracy has not yet been measured.

- TODO: Explain how additional flat retrieval
  affects Hybrid RAG evidence coverage.

- TODO: Discuss the trade-off between subgraph
  size, context quality and retrieval noise.
## 7. Benchmark

Dán bảng chính từ `out/benchmark.md`:

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|

1. Hệ thống thắng ở từng loại câu, và vì sao (1–2 câu cụ thể làm dẫn chứng): …
2. Recall có giải thích được accuracy không? Trường hợp recall cao mà vẫn sai: …
3. Điểm hoà vốn của wiki / graph (cách tính và kết quả): …
4. Kiểm tra tay 5 câu: đồng ý với judge …/5. Thiên lệch có thể có khi judge cùng model với generator: …

Giới hạn của kết quả (cỡ mẫu, số lần chạy, giá token có thật hay placeholder): …

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn … vì …"*

(3–5 câu, dựa trên số liệu ở mục 7.)
