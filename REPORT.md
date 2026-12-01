# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Nguyễn Tài Minh Huy · **MSSV:** 2A202603828  
**Provider:** OpenRouter (`LLM_PROVIDER=openai`) · **Strong:** `openai/gpt-4.1-mini` · **Fast:** `openai/gpt-4o-mini`.

## 0. Đọc repo (mục 0.1)

1. Các hệ thống dùng chung 25 câu hỏi, cấu hình model và hàm `chat()`. Usage của worker được cộng vào thread cha qua `_merge()` và `_lock`.
2. Metadata gồm `url`, `title`, `section`, `prev`, `next`, `links`, `symbols`, `slug`. `prev/next` và `links` hỗ trợ điều hướng; `symbols` hỗ trợ Knowledge Graph và GraphRAG.
3. Dataset gồm 13 single-hop, 4 multi-hop, 2 aggregation, 3 cross-component, 1 conflict và 2 unanswerable. Dự đoán trước benchmark chưa được ghi nhận; giả thuyết cần đối chiếu là Flat RAG có thể gặp khó với aggregation và conflict.

## 1. Khám phá corpus

| Section | Số trang | Section | Số trang |
|---|---:|---|---:|
| timeline-js | 24 | timeline-react | 21 |
| examples | 13 | features | 12 |
| installing | 10 | basics | 8 |
| best-practices | 7 | integrations | 6 |
| about | 5 | graph-nexus | 3 |
| site | 1 | **Tổng** | **110** |

Dài nhất: `graph-nexus-timeline-js-api` (41.246 ký tự); ngắn nhất: `examples-teammessages` (105). Có 16 cặp gần trùng (32 trang), Jaccard trên 5-word shingles, ngưỡng 0.5. Cặp handling-time JS/React đạt 0.9784. Top symbols: `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8).

Corpus có nhiều nội dung tương tự giữa JS và React, dễ làm retrieval nhầm phạm vi. Chênh lệch độ dài lớn gây khó cho chunking; thông tin về cùng một API cũng nằm rải rác nhiều trang.

## 2. Chunking, BM25, flat RAG

| Metric | Fixed | Heading |
|---|---:|---:|
| Chunks | 499 | 808 |
| Median chars | 1200 | 386 |
| Max chars | 1200 | 3578 |

| Câu | Gold page (slug) | Fixed top-6 | Heading top-6 |
|---|---|---|---|
| q01, q02 | graph-nexus-integrations-webgl | Có | Có |
| q03 | graph-nexus-basics-layout-basics | Có | Có |
| q04 | graph-nexus-basics-combos; graph-nexus-basics-layout-basics | Có | Có |
| q05 | graph-nexus-features-self-links | Có | Có |

Hit@6 (ít nhất một gold page): 5/5 ở cả hai chiến lược. Heading tạo chunk nhỏ hơn theo median; max có thể vượt ngưỡng khi giữ nguyên đoạn dài/code fence. Breadcrumb giữ tiêu đề và ngữ cảnh mục; tách `camelCase` giúp BM25 khớp cả tên API và các từ thành phần. CP2: 4/4 tests pass; toàn suite tại thời điểm đó 8/20.

## 3. Agentic loop

| Câu | Bước | Hành động | Sufficient | Context tokens |
|---|---:|---|---|---:|
| q01 | 1 | answer | True | 266 |
| q06 | 1 | answer | True | 820 |
| q17 | 1 | answer | True | 791 |
| q18 | 1 | answer | True | 585 |
| 3D + Map | 1 | answer | False | 523 |
| q24 | 3 | search × 3 | False | 1109 |

q01 trả về `GraphNexus.webGLSupport()`; q06, q17, q18 được Judge đánh giá đủ ngay lần đầu. Chưa quan sát được `follow_links`, nên chưa có trace đáp ứng trường hợp này. Với 3D + Map, `sufficient=False` nhưng action là `answer`; đây là bất nhất của controller, có nguy cơ trả lời khi thiếu bằng chứng. q24 từ chối trả lời giá license. CP3: 3/3 tests pass; toàn suite 11/20.

So sánh trung bình 25 câu (mục 7): Agentic dùng 2.4 LLM calls so với 1.0 của Flat, 1950/126 token vào/ra so với 1000/87; latency 4.72s so với 2.01s, cost/query $0.0006 so với $0.0005 (số làm tròn, không gồm judge). Accuracy tăng từ 96% lên 98%. Chưa có thống kê cache/context riêng cho q01 của cả hai hệ thống.

## 4. Compiled wiki

| Metric | Smoke | Full build |
|---|---:|---:|
| Pages / topics | 10 / 7 | 110 / 22 |
| Duplicates / lint lines | 0 / 0 | 16 / 5 |
| LLM calls | 17 | 22 |
| Tokens in / out | 10848 / 4800 | 57094 / 20676 |
| LLM seconds / USD | 76.9 / 0.0095 | 363.4 / 0.0559 |

`index.md`, `_lint.md` và 22 topic articles được tạo; CP4: 2/2 tests pass, toàn suite 13/20. Ví dụ duplicate: `graph-nexus-timeline-react-accessibility` → `graph-nexus-timeline-js-accessibility`.

Dòng duy nhất được đánh dấu rõ `CONFLICT:` trong topic article:

> CONFLICT: Nexus core library requires no obfuscation nor bundle-size padding [graph-nexus-timeline-js-obfuscation-requirements] vs Nexus core library source must be obfuscated and combined with app code, with bundle size padding [graph-nexus-best-practices-obfuscation-requirements].

Đối chiếu hai trang gốc: trang thuộc `timeline-js` không yêu cầu obfuscation, trang `best-practices` yêu cầu obscuring và bundle lớn hơn ít nhất 20%. Khác biệt phạm vi component có thể giải thích mâu thuẫn; không nên gộp hai yêu cầu thành một quy tắc chung. Bốn lint lines còn lại không khẳng định mâu thuẫn thực sự.

**Mâu thuẫn PDF (q11), kiểm tra trực tiếp tài liệu gốc:** `graph-nexus-features-pdf-export` nói PDF writer tích hợp sẵn, không cần dependency. `graph-nexus-about-security` và `graph-nexus-integrations-third-party-libraries` lại nói PDF export dùng PDFKit (có thể thêm SVG-to-PDFKit); `graph-nexus-installing-upgrading` cũng liệt kê PDFKit là bắt buộc. Đây là mâu thuẫn tài liệu; chưa có căn cứ xác định phiên bản nào đúng. Không quan sát được compiler gắn nhãn mâu thuẫn PDF trong lint output.

Ba truy vấn Wiki (3D + Map, q17, obfuscation) đều sinh câu trả lời; truy vấn 3D diễn đạt kém dứt khoát hơn Agentic, q17 nêu rủi ro breaking changes, obfuscation phân biệt Core/Timeline. Build từng bị HTTP 402, sau khi bổ sung credits và giữ cache đã chạy thành công với 4 workers. Chi phí full build không bao gồm toàn bộ enrichment trước đó.

## 5. Knowledge graph

| Metric | Offline | Smoke | Full |
|---|---:|---:|---:|
| Pages | 110 | 10 | 110 |
| Nodes / edges | 398 / 1557 | 84 / 135 | 1466 / 4518 |
| LLM calls | 0 | 10 | 100 |
| Tokens in / out | 0 / 0 | 4287 / 3268 | 134144 / 71872 |
| LLM seconds / USD | 0 / 0 | 56.3 / 0.0069 | 1177.3 / 0.1687 |

**Nodes:** Page 110, Section 11, Symbol 266, Object 11; Feature 327, Option 265, Value 209, Method 99, Event 49, Library 49, Component 42, Mode 28.

| Layer | Edges | Relationships (count) |
|---|---:|---|
| Deterministic | 1401 | MENTIONS 434; MEMBER_OF 415; LINKS_TO 347; IN_SECTION 110; NEXT 95 |
| Extracted | 1050 | CONFIGURED_BY 377; REQUIRES 214; PART_OF 171; DEFAULT_IS 149; ALTERNATIVE_TO 54; IGNORES 54; INCOMPATIBLE_WITH 21; REPLACED_BY 10 |
| Derived | 2067 | MENTIONED_IN 1487; RELATED 580 |

Ba triple hữu ích đã quan sát: `bind()` → REPLACED_BY → `on()` (events-basics); `pan()` → REPLACED_BY → Leaflet `flyTo` (map-mode); `map mode` → INCOMPATIBLE_WITH → `view3d` (3d-view). Ví dụ quan hệ đáng nghi: `Chart.layout` → REQUIRES → `loaded data` trong layout-basics, trong khi evidence chỉ nói gọi layout sau load thường là ý hay. Evidence có thật nhưng không chứng minh quan hệ bắt buộc; bộ lọc evidence chưa kiểm tra đầy đủ ngữ nghĩa. Tỉ lệ loại do ontology/evidence chưa đo, vì log hiện có chỉ cho biết triples được giữ lại.

Các cạnh semantic và MENTIONED_IN nối concepts với nguồn; RELATED mở rộng sang trang có concepts chung. CP5: 3/3 tests pass; toàn suite 16/20. Graph JSON/GraphML được tạo. Chi phí hai lần chạy LLM: $0.1756, 110 calls; full build tái sử dụng 10 trang smoke. Stretch SIMILAR_TO chưa triển khai.

## 6. GraphRAG

Seed matching + BM25, BFS hai chiều với hop limit, relation filter và hub cut-off; context gồm graph facts và passages. Hai truy vấn offline `map mode`, `Chart.layout` thành công; CP6: 2/2 tests pass, toàn suite 18/20.

| Câu | Seeds | Subgraph nodes / edges | Pages graph / hybrid |
|---|---:|---:|---:|
| 3D + Map | 6 | 301 / 603 | 6 / 6 |
| q06 | 9 | 233 / 430 | 6 / 7 |

Cả bốn lần sinh câu trả lời thành công, có citations. Hybrid bổ sung `graph-nexus-features-graph-centrality` ở q06. Seed chung như `view`, `mode`, `chart` có thể tăng noise; alias Leaflet/Leaflet.js chưa hợp nhất. q11: Flat, Graph và Hybrid đều recall 100% nhưng score 0.5; chưa có danh sách page cụ thể của q11 để đối chiếu top-6 và subgraph. Thí nghiệm bỏ hub cut-off chưa thực hiện, nên chưa kết luận mức tăng nodes hay chất lượng.

## 7. Benchmark

6 systems × 25 questions = 150 evaluations, 0 errors; 20/20 offline tests pass (0.72s), 4 workers. Generator và judge cùng strong model. Giá cấu hình strong $0.4/$1.6, fast $0.15/$0.6 mỗi triệu token vào/ra.

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 36% | 0% | 1.69 | 1.0 | 52 / 47 | 0.0001 | 0 |
| flat | 96% | 93% | 2.01 | 1.0 | 1000 / 87 | 0.0005 | 0 |
| agentic | 98% | 92% | 4.72 | 2.4 | 1950 / 126 | 0.0006 | 0 |
| wiki | 78% | 98% | 1.90 | 1.0 | 1970 / 71 | 0.0009 | 0 |
| graph | 94% | 77% | 2.34 | 1.0 | 2601 / 82 | 0.0012 | 0 |
| hybrid | 96% | 96% | 2.12 | 1.0 | 2718 / 87 | 0.0012 | 0 |

| Type | Closed | Flat | Agentic | Wiki | Graph | Hybrid |
|---|---:|---:|---:|---:|---:|---:|
| Aggregation (2) | 25% | 75% | 100% | 75% | 50% | 75% |
| Conflict (1) | 50% | 50% | 50% | 50% | 50% | 50% |
| Cross-component (3) | 83% | 100% | 100% | 50% | 100% | 100% |
| Multi-hop (4) | 62% | 100% | 100% | 75% | 100% | 100% |
| Single-hop (13) | 23% | 100% | 100% | 85% | 100% | 100% |
| Unanswerable (2) | 0% | 100% | 100% | 100% | 100% | 100% |

Agentic đứng đầu aggregation; q07 đạt 1.0 so với Flat/Hybrid 0.5 và Graph 0.0 (recall 0). Các hệ thống RAG đều đạt 1.0 ở q24/q25. Wiki recall 98% nhưng accuracy 78%; q01, q09, q15 đều recall 1.0 nhưng score 0, cho thấy coverage không bảo đảm câu trả lời chính xác; mất chi tiết khi compilation là một giả thuyết. Hybrid cải thiện recall từ 77% lên 96% so với Graph, accuracy từ 94% lên 96%. q11 cả sáu hệ thống đạt 0.5; nguyên nhân cụ thể cần đọc candidate answers và judge reasons, chưa có trong log được cung cấp.

**Điểm hòa vốn:** Index wiki $0.0559 (22 calls), graph $0.1687 (100 calls), tổng $0.2246. So với Flat, công thức N = indexing cost / (cost_flat − cost_indexed/query). Với giá đã làm tròn, wiki: mẫu số 0.0005 − 0.0009 < 0; graph: 0.0005 − 0.0012 < 0. Không có điểm hòa vốn dương theo chi phí truy vấn hiện tại. Chưa tính lợi ích nghiệp vụ hoặc chi phí cập nhật index.

**Kiểm tra tay judge:** Chưa xác nhận số câu đồng ý /5 do chưa có candidate answers và judge reasons. Có thể kiểm tra q01, q07, q09, q11, q24 từ `out/bench_results.jsonl` đối chiếu reference và nguồn. Judge cùng model với generator có thể thiên lệch theo cách diễn đạt hoặc bỏ sót lỗi chung.

**Giới hạn:** 25 câu, một lần benchmark (có resume/cache); accuracy là điểm trung bình 0/0.5/1, không phải tỷ lệ câu đúng hoàn toàn. Giá theo cấu hình, chưa đối soát hóa đơn; query cost không gồm judge. Cache replay latency; indexing cost không gồm mọi lần chạy trước. Không suy rộng kết quả cho mọi SDK.

## 8. Khuyến nghị

Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn Flat RAG làm kiến trúc mặc định vì đạt accuracy 96%, recall 93%, latency 2.01 giây và chi phí 0.0005 USD/câu hỏi. Với câu hỏi phức tạp, tôi sẽ cân nhắc Agentic RAG vì đạt accuracy cao nhất (98%) nhưng latency tăng lên 4.72 giây. Hybrid RAG phù hợp khi cần kết hợp truy xuất văn bản và quan hệ ngữ nghĩa, với accuracy và recall đều 96%, nhưng chi phí cao hơn Flat. Tôi sẽ triển khai Flat trước, rồi bổ sung kiến trúc phức tạp khi yêu cầu thực tế chứng minh cần thiết. Khuyến nghị dựa trên 25 câu benchmark và cần được kiểm chứng trên dữ liệu công ty.
