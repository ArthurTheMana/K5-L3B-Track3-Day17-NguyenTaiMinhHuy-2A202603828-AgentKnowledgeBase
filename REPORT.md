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

- Dòng `CONFLICT:` tìm được (trích nguyên văn) và kết quả kiểm tra trên trang gốc: …
- Chi phí index wiki (`out/index_costs.json`): … lời gọi, … token vào / … token ra.

## 5. Knowledge graph

| Loại node / quan hệ | Số lượng | Lớp |
|---|---|---|
| … | … | … |

- Tỉ lệ triple bị loại: sai ontology …%, sai evidence …%.
- 3 triple hữu ích nhất: …
- 1 triple sai lọt qua bộ lọc, và vì sao lọt: …

## 6. GraphRAG

- q11: trang nào lọt vào subgraph? So với top-6 của flat: …
- Bỏ hub cut-off thì sao (số node, chất lượng câu trả lời): …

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
