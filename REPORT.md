# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Cao Phạm Tấn Khải · **MSSV:** 2A202603883 · **Provider / model:** `LLM_PROVIDER=openai` (OpenRouter), `MODEL_STRONG=anthropic/claude-haiku-5.5`, `MODEL_FAST=anthropic/claude-haiku-5.5` (giá: \$0.10 / \$0.50 mỗi 1M tokens in/out).

## 0. Đọc repo (mục 0.1)

1. **Vì sao benchmark công bằng giữa các hệ thống? Token của các thread song song được cộng vào đâu?**
   - Mọi hệ thống trong benchmark đều gọi chung `kb.llm.chat()` và dùng chung `generate()` cùng `ANSWER_SYSTEM` (`kb/flat_rag.py`) với cùng client, model (`tier="strong"`) và `max_tokens`. Điểm khác biệt duy nhất là phần `context`, nên chênh lệch độ chính xác phản ánh chất lượng retrieval / cấu trúc tri thức chứ không phải chỉnh prompt.
   - `kb/llm.py` lưu bộ đếm token/latency theo từng thread bằng `threading.local()` (`_local.usage`). Khi chạy song song bằng `llm.imap()`, mỗi worker tích luỹ `Usage` cục bộ rồi gọi `_merge(parent, worker_usage)` dưới khoá `_lock` để cộng dồn về thread cha.
2. **Metadata của một trang trong `data/raw/`; `prev/next`, `links`, `symbols` dùng ở phần nào?**
   - Front-matter gồm: `url`, `title`, `section`, `prev`, `next`, `links`, `symbols` (khi đọc có thêm `slug`, `markdown`).
   - `prev/next`: dùng ở **Part 5** (cạnh `NEXT` lớp deterministic).
   - `links`: dùng ở **Part 3** (tool `follow_links`) và **Part 5** (cạnh `LINKS_TO`).
   - `symbols`: dùng ở **Part 1** (khám phá corpus) và **Part 5** (node `sym:`/`obj:`, cạnh `MENTIONS`, `MEMBER_OF`, và gián tiếp tạo `RELATED`).
3. **Các loại câu hỏi trong `questions.json`; loại nào bạn đoán flat RAG sẽ thua?**
   - 25 câu gồm 6 loại: `single_hop` (13), `multi_hop` (4), `cross_component` (3), `aggregation` (2), `unanswerable` (2), `conflict` (1).
   - Dự đoán ban đầu: `flat` RAG sẽ yếu ở `multi_hop`, `cross_component`, `aggregation` và `conflict` (`q11`) do chỉ truy hồi top-6 chunk một lần.

## 1. Khám phá corpus

Tổng số trang trong `data/raw/`: **110 trang**.

| Section | Số trang |
|---|---:|
| `timeline-js` | 24 |
| `timeline-react` | 21 |
| `examples` | 13 |
| `features` | 12 |
| `installing` | 10 |
| `basics` | 8 |
| `best-practices` | 7 |
| `integrations` | 6 |
| `about` | 5 |
| `graph-nexus` | 3 |
| `site` | 1 |

Trang dài nhất / ngắn nhất: `graph-nexus-timeline-js-api` (41.246 ký tự) / `examples-teammessages` (105 ký tự) · Số cặp gần trùng (5-word shingle Jaccard ≥ 0.5): **16 cặp khác section** (đều giữa `timeline-js` và `timeline-react`, cao nhất `handling-time` 0.98, `time-zones` 0.97; thêm 1 cặp cùng section `using-graph-nexus-with-react` ↔ `vue` 0.57) · Top symbol: `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8), `Chart.expand` / `Chart.merge` / `Chart.options` / `Graph.neighbours` / `Chart.setProperties` (6).

Nhận xét: Corpus có **16 cặp trang gần trùng** giữa `timeline-js` và `timeline-react`, khiến top-k retrieval dễ bị chunk lặp chiếm slot. Độ dài trang lệch tới ~400 lần (105–41.246 ký tự), nên cắt cố định dễ làm mất ngữ cảnh ở các trang API dài. Đồng thời, các API cốt lõi (`Chart.load`, `Chart.layout`…) rải ở 8–12 trang, làm các câu hỏi `multi_hop`, `aggregation` và `conflict` khó phủ đủ bằng một lần tìm chunk đơn lẻ.

## 2. Chunking, BM25, flat RAG

Thống kê chunk trên 110 trang: `fixed` tạo **499 chunks** (median 1.200 ký tự, max 1.200), `heading` tạo **808 chunks** (median 386 ký tự, max 3.578). Trên toàn bộ 23 câu hỏi có `gold_pages`, `heading` đạt gold-page recall trung bình **0.935** (đủ 100% ở **20/23** câu), cao hơn `fixed` (**0.920**, đủ ở **19/23** câu).

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| `q01` (single_hop) | `graph-nexus-integrations-webgl` | Có (1/1) | Có (1/1) |
| `q06` (multi_hop) | `features-self-links`, `features-graph-centrality` | Có (2/2) | Có (2/2) |
| `q09` (cross_component) | `basics-map-mode`, `basics-combos` | Một phần (1/2) | Một phần (1/2) |
| `q11` (conflict) | `features-pdf-export`, `about-security`, `integrations-third-party-libraries` | Thiếu (2/3) | **Đủ (3/3)** |
| `q18` (multi_hop) | `about-deprecation-process`, `installing-upgrading` | Một phần (1/2) | Một phần (1/2) |
| `q23` (multi_hop) | `about-performance`, `basics-combos`, `basics-layout-basics` | Có (3/3) | Có (3/3) |

**Vì sao breadcrumb và tokenizer tách `camelCase` giúp BM25?**
- **Breadcrumb** (`Title > H2 > H3`) gắn lại tiêu đề trang và mục lớn vào đầu mỗi chunk, giúp các mục ngắn (như `PDF Export > Dependencies`) không bị mất từ khoá tên tính năng, đồng thời chunk ngắn hơn (median 386 vs 1.200 ký tự) tận dụng chuẩn hoá độ dài của BM25 để đẩy đúng đoạn trọng tâm lên top-6 (như ở `q11`).
- **Tokenizer tách `camelCase` và `dotted.names`** (`GraphNexus.webGLSupport` → `graphnexus.webglsupport`, `graphnexus`, `webglsupport`, `graph`, `nexus`, `web`, `gl`, `support`) giúp BM25 khớp được cả truy vấn gọi đúng tên API lẫn truy vấn ngôn ngữ tự nhiên (*"WebGL support"*, *"self links"*).

## 3. Agentic loop

Phân bố số bước trên 25 câu: 21 câu dừng ở bước 1, 2 câu ở bước 2 (`q07`, `q13`), 2 câu chạy hết 4 bước (`q24`, `q25`).

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| `q01` (dừng ngay bước 1) | 1 | `answer()` | Judge đánh giá đủ ngữ cảnh (`sufficient=True`) ngay sau search ban đầu |
| `q13` (tìm bổ sung) | 2 | `search("Nexus Timeline 2.0 lens replaces closed ...")` (+2) → `answer()` | Đủ ngữ cảnh sau bước search bổ sung (nâng điểm từ 0.5 ở `flat` lên 1.0) |
| `q24` (unanswerable, có `follow_links`) | 4 | `search("commercial license pricing...")` (+1) → `search("Graph Nexus SDK license...")` (+3) → `follow_links("graph-nexus")` (+1) → `search("licence commercial seat fee...")` (+4) | Hết `max_steps=4` (`sufficient=False`) → generator từ chối trả lời chính xác |
| `q25` (unanswerable, có `open_page` & `follow_links`) | 4 | `search("Svelte install...")` (+1) → `search("Svelte framework integration")` (+4) → `open_page("graph-nexus-timeline-js-getting-started")` (+1) → `follow_links("graph-nexus")` (+1) | Hết `max_steps=4` (`sufficient=False`) → generator từ chối trả lời chính xác |

**Chi phí của `agentic` so với `flat`:** `agentic` tốn trung bình **2.3 lời gọi LLM/câu** (thêm +1.3 call so với 1.0 của `flat`), **3.450 in / 530 out tokens** (gấp ~2.1× so với 1.587 / 260 của `flat`), latency tăng từ **1.95s lên 4.46s**, và chi phí tăng gấp đôi (**\$0.0006/câu** vs **\$0.0003/câu**).

## 4. Compiled wiki

- **Dòng `CONFLICT:` tìm được trong `data/wiki/_lint.md` (mục `export`):**
  > `CONFLICT: PDF export requires no extra dependency because the PDF writer is built into Nexus [graph-nexus-features-pdf-export] vs using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins [graph-nexus-about-security].`
  > `CONFLICT: PDF export requires no extra dependency because the PDF writer is built into Nexus [graph-nexus-features-pdf-export] vs PDF export in Nexus uses PDFKit and can also use SVG-to-PDFKit [graph-nexus-integrations-third-party-libraries].`
- **Kiểm chứng trên trang gốc:** Chính xác 100%. Trang `graph-nexus-features-pdf-export` mục `## Dependencies` viết *"None. The PDF writer is built into Nexus, so there is nothing extra to install, import or load with a script tag"*, trong khi `graph-nexus-about-security` viết *"Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins"* và `graph-nexus-integrations-third-party-libraries` viết *"PDF export uses PDFKit and can also use SVG-to-PDFKit"*.
- **Chi phí index wiki:** Toàn bộ 110 trang + 21 chủ đề ở lần chạy đầu tốn **126 lời gọi**, **255.935 token vào / 77.003 token ra** (\$0.0641); sau khi tăng `max_tokens=3000` (áp dụng `THINKING_FLOOR` cho `_openai`) để không cắt cụt mục `Conflicts`, lần compile lại 21 bài chủ đề được ghi trong `out/index_costs.json` là **21 lời gọi**, **54.673 token vào / 56.011 token ra** (\$0.0335).

## 5. Knowledge graph

Tổng cộng: **634 nodes**, **2.045 edges** (105 LLM calls, 176.195 in / 130.280 out tokens, \$0.0828).

| Loại node / quan hệ | Số lượng | Lớp |
|---|---:|---|
| Node: `Symbol` (266), `Page` (110), `Section` (11), `Object` (11) | 398 | `deterministic` |
| Node: `Feature` (84), `Option` (40), `Value` (30), `Method` (27), `Component` (23), `Library` (18), `Mode` (8), `Event` (6) | 236 | `llm` |
| Edge: `MENTIONS` (434), `LINKS_TO` (347), `MEMBER_OF` (256), `IN_SECTION` (110), `NEXT` (95) | 1.242 | `deterministic` |
| Edge: `REQUIRES` (70), `CONFIGURED_BY` (67), `PART_OF` (56), `DEFAULT_IS` (21), `ALTERNATIVE_TO` (17), `IGNORES` (13), `INCOMPATIBLE_WITH` (3), `REPLACED_BY` (3) | 250 | `llm` |
| Edge: `MENTIONED_IN` (343), `RELATED` (210) | 553 | `derived` |

- **Tỉ lệ triple bị loại** (đo trên 232 triple thô được cache của Haiku 5.5): sai ontology **1.3%** (3/232), sai evidence **0.4%** (1/232).
- **3 triple hữu ích nhất:**
  1. `map mode -[REQUIRES]-> Leaflet` (`[graph-nexus-about-security]`)
  2. `PDF chart export -[REQUIRES]-> PDFKit` (`[graph-nexus-about-security]`)
  3. `Creating text versions of charts -[REQUIRES]-> chart.serialize` (`[graph-nexus-about-accessibility]`)
- **1 triple sai lọt qua bộ lọc:** `Nexus -[DEFAULT_IS]-> low-risk, highly secure JavaScript library` (`[graph-nexus-about-security]`, evidence: *"Nexus is a low-risk, highly secure JavaScript library."*). Triple này lọt lưới vì `DEFAULT_IS` nằm trong danh sách quan hệ hợp lệ và câu `evidence` trích nguyên văn từ trang gốc, nhưng về ngữ nghĩa đây là câu mô tả quảng bá chứ không phải giá trị mặc định của một cấu hình.

## 6. GraphRAG

- **`q11` (mâu thuẫn PDF):**
  - Gold pages: `graph-nexus-features-pdf-export`, `graph-nexus-about-security`, `graph-nexus-integrations-third-party-libraries`.
  - `flat` top-6 lấy đủ cả **3/3** trang gold (`third-party-libraries`, `about-security`, `basics-architecture`, `graph-nexus`, `chart-export`, `pdf-export`).
  - `graph` (với `HUB_DEGREE=40`, 2-hop) mở rộng từ 7 seeds (`ent:pdf export`, `ent:require`, `ent:export`, `ent:nexus` và 3 trang BM25) thành **90 nodes, 153 edges**, nhưng top-6 trang giữ lại sau khi xếp hạng theo số fact trích dẫn (`basics-architecture`, `basics-loading-data`, `timeline-react-export`, `about-performance`, `about-security`, `basics-chart-basics`) chỉ giữ được **1/3** trang gold (`about-security`), đánh rơi `pdf-export` và `third-party-libraries` do các trang tổng quan (`basics-architecture`, `basics-loading-data`) có nhiều cạnh `MENTIONS`/`RELATED` hơn.
- **Bỏ hub cut-off (`HUB_DEGREE = ∞`):** Subgraph của `q11` phình gần gấp đôi từ **90 nodes / 153 edges** lên **179 nodes / 299 edges**, kéo theo nhiều node và cạnh không liên quan từ các thực thể/trang hub, làm loãng bảng xếp hạng fact và khiến ngữ cảnh bị nhiễu hơn.

## 7. Benchmark

Bảng chính từ [benchmark.md](file:///c:/lab/lab_day_17/K5-L3B-Track3-Day17-CaoPhamTanKhai-2A202603883-AgentKnowledgeBase/out/benchmark.md) (25 câu · generator & judge = `anthropic/claude-haiku-5.5` · giá \$0.10 / \$0.50 mỗi 1M tokens · 0 errors):

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---:|---:|---:|---:|---:|---:|---:|
| `closed_book` | 8% | 0% | 3.89 | 1.0 | 80 / 417 | 0.0002 | 0 |
| `flat` | **90%** | **93%** | **1.95** | 1.0 | 1587 / 260 | 0.0003 | 0 |
| `agentic` | 88% | 92% | 4.46 | 2.3 | 3450 / 530 | 0.0006 | 0 |
| `wiki` | 40% | 44% | 2.32 | 1.0 | 4316 / 291 | 0.0006 | 0 |
| `graph` | 70% | 61% | 2.20 | 1.0 | 3766 / 294 | 0.0005 | 0 |
| `hybrid` | 82% | 92% | 2.55 | 1.0 | 4092 / 343 | 0.0006 | 0 |

1. **Hệ thống thắng ở từng loại câu (đối chiếu dự đoán mục 0):**
   - `single_hop` (n=13): `agentic` đạt **100%** (nhờ bước search thứ 2 ở `q13`), `flat` sát nút **96%**, `hybrid` **92%**, `graph` **77%**, `wiki` **31%**.
   - `multi_hop` (n=4) & `cross_component` (n=3): trái với dự đoán ban đầu ở mục 0, `flat` lại dẫn đầu (**88%** multi_hop, **100%** cross_component) nhờ `heading_chunks` + tokenizer tách `camelCase` đưa đúng trang vào top-6 (recall 93%).
   - `conflict` (n=1, `q11`): **chỉ có `wiki` ghi điểm (50%)** vì đã biên dịch sẵn mục `CONFLICT:` trong `export.md`, trong khi `flat`, `agentic`, `graph`, `hybrid` đều chọn 1 phía (PDFKit) và nhận `0.0`.
   - `aggregation` (n=2): `flat`, `agentic`, `wiki`, `hybrid` ngang nhau (**75%**), `graph` **50%**.
   - `unanswerable` (n=2): cả 5 hệ thống có retrieval đều đạt **100%** (từ chối đúng trên `q24`, `q25`), còn `closed_book` chỉ **50%**.
2. **Recall có giải thích được accuracy không? Trường hợp recall cao mà vẫn sai:**
   - Nhìn chung recall tương quan rất mạnh với accuracy (`flat` 93%→90%, `agentic` 92%→88%, `graph` 61%→70%, `wiki` 44%→40%).
   - Trường hợp **recall 100% nhưng vẫn sai/thiếu**: ở `q11`, `flat` có recall **1.0** (lấy đủ cả 3 trang gold) nhưng vẫn bị `0.0` vì generator chọn phía PDFKit thay vì chỉ ra mâu thuẫn; ở `q07`, `flat` recall **1.0** nhưng chỉ đạt `0.5` vì bỏ sót mục `betweenness` nằm ở chunk khác trên cùng trang `graph-centrality`.
3. **Điểm hoà vốn của `wiki` / `graph`:**
   - Chi phí index một lần: `wiki` = **\$0.0335** (riêng 21 bài compile, hoặc ~\$0.08 tính cả 110 page notes), `graph` = **\$0.0828**.
   - Tuy nhiên, chi phí mỗi câu hỏi của `wiki` (\$0.0006/q), `graph` (\$0.0005/q) và `hybrid` (\$0.0006/q) đều **đắt hơn** `flat` (\$0.0003/q) do prompt đầu vào dài gấp 2.4–2.7 lần (3.766–4.316 tokens vs 1.587 của `flat`). Vì `cost_flat − cost_sys < 0`, **không tồn tại điểm hoà vốn thuần về chi phí**; chi phí index chỉ có giá trị khi cần tính năng đặc thù như kiểm lỗi mâu thuẫn toàn bộ tài liệu (`wiki/_lint.md`).
4. **Kiểm tra tay 5 câu của judge (đồng ý 3/5):**
   - `flat / q11` (judge `0.0`): **Đồng ý** — `flat` khẳng định dùng PDFKit mà không nêu mâu thuẫn.
   - `wiki / q11` (judge `0.5`): **Không đồng ý** — `wiki` chỉ rõ *"The sources conflict on this point"* và trích đủ hai phía (`pdf-export` vs `about-security`), xứng đáng `1.0`.
   - `flat / q07` (judge `0.5`): **Đồng ý** — đúng PageRank & EigenCentrality nhưng thiếu Betweenness (`directed: true`).
   - `hybrid / q14` (judge `0.0`, `reason=""`): **Không đồng ý** — câu trả lời của `hybrid` đúng hoàn toàn (*"React component's Timeline 2.0 migration changes are the same as plain JavaScript..."*), nhưng judge trả JSON rỗng nên bị clamp về `0.0`.
   - `agentic / q17` (judge `0.5`): **Đồng ý (hơi nghiêm)** — đủ 3 ý chính nhưng thêm chi tiết *"fully tested"* không có trong đáp án mẫu.
   - **Thiên lệch khi judge cùng model với generator:** cùng một model (`claude-haiku-5.5`) có thể dễ ưu ái văn phong/lập luận giống chính nó, hoặc gặp lỗi cắt JSON đồng loạt ở các câu khó khi thinking tokens tăng cao.

**Giới hạn của kết quả:** Bộ đánh giá nhỏ (25 câu, nhóm `conflict` chỉ có 1 câu `q11`), chạy một lần duy nhất, judge dùng chung model với generator, và giá token lấy theo bảng giá niêm yết của OpenRouter cho `claude-haiku-5.5` (\$0.10/\$0.50).

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn **Flat RAG với `heading_chunks` + BM25 tách `camelCase`** làm hệ thống phục vụ hỏi đáp chính, kết hợp chạy định kỳ **Compiled Wiki lint** offline để kiểm tra mâu thuẫn tài liệu, vì số liệu mục 7 cho thấy `flat` đạt độ chính xác cao nhất (**90%**), nhanh nhất (**1.95s**) và rẻ nhất (**\$0.0003/câu**, không tốn phí index)."*

`agentic` chỉ nên bật khi độ tin cậy đầu ra thấp hoặc câu hỏi dài nhiều vế (tốn gấp đôi chi phí và latency 4.46s nhưng giúp nâng `single_hop` lên 100% như ở `q13`). Trong khi đó, `wiki` tuy chỉ đạt 40% khi trả lời trực tiếp (do mất chi tiết trong quá trình tóm tắt) nhưng lại là hệ thống **duy nhất** tự động phát hiện mâu thuẫn `q11` (PDFKit vs built-in) — cực kỳ hữu ích như một công cụ QA/lint tài liệu chạy mỗi kỳ release hơn là thay thế hoàn toàn bộ tìm kiếm chunk.
