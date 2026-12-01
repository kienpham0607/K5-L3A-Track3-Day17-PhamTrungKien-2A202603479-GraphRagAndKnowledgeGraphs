# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Phạm Trung Kiên · **MSSV:** 2A202603479 · **Provider / model:** `LLM_PROVIDER=openai` (OpenAI-compatible endpoint), `MODEL_STRONG=claude-sonnet-5`, `MODEL_FAST=claude-fable-5-1`

---

## 0. Đọc repo (mục 0.1)

1. **Tính công bằng của benchmark & cộng gộp token đa luồng (**`kb/llm.py`**,** `kb/flat_rag.py`**,** `kb/benchmark.py`**):**
   - Mọi hệ thống truy xuất đều đi qua cùng một hàm sinh câu trả lời `flat_rag.generate()` với cùng `ANSWER_SYSTEM`, cùng `MODEL_STRONG` và `max_tokens=500`. Trong `benchmark.run_one()`, bộ đếm `llm.reset_usage()` được gọi ngay trước và sau khi chạy hệ thống, nên chi phí/token của `judge()` bị tách riêng hoàn toàn; cache hit trong `llm_cache.jsonl` vẫn cộng lại đúng số token và độ trễ gốc (`sec`). Khác biệt accuracy do đó phản ánh thuần tuý chất lượng ngữ cảnh đưa vào generator.
   - Mỗi thread giữ bộ đếm riêng qua `threading.local()` (`_local.usage`). Khi chạy song song bằng `llm.imap()` / `pmap()`, mỗi worker reset bộ đếm cục bộ trước khi thực thi và trong khối `finally` dùng khoá `_lock` gọi `_merge(parent, child)` để cộng dồn `calls`, `input_tokens`, `output_tokens`, `seconds` và `by_tier` về bộ đếm của thread cha.
2. **Metadata của một trang trong** `data/raw/` **(**`kb/crawl.py`**):**
   - Header gồm 7 trường: `url`, `title`, `section`, `prev`, `next`, `links`, `symbols` (kèm `slug` suy từ tên tệp và phần thân `markdown`).
   - Vai trò ở các phần sau: `section` dùng để lọc cặp trang gần trùng khác chuyên mục (Part 4b) và tạo cạnh `IN_SECTION` (Part 5a); `links` và `next` dùng cho tool `follow_links` của Agentic RAG (Part 3) và tạo cạnh `LINKS_TO`, `NEXT` trên đồ thị (Part 5a); `symbols` cung cấp các thực thể API chính xác miễn phí để dựng cạnh `MENTIONS` (`Page -> Symbol`) và `MEMBER_OF` (`Symbol -> Object`) ở Part 5a.
3. **Phân loại câu hỏi trong** `data/questions.json`**:**
   - Tập 25 câu gồm 6 loại: `single_hop` (13), `multi_hop` (4), `cross_component` (3), `aggregation` (2), `unanswerable` (2) và `conflict` (1).
   - **Dự đoán trước khi chạy:** `flat` RAG sẽ mạnh ở `single_hop` (nhờ BM25 khớp tên hàm API), nhưng sẽ thua ở `conflict` (top-k dễ lệch về một phía hoặc thiếu mục phụ ngắn), `multi_hop` (thông tin bắc cầu nằm ở trang không chứa từ khoá câu hỏi) và `aggregation` (cần gom đủ mọi mục trong bảng/danh sách dài).

---

## 1. Khám phá corpus

| Section | Số trang | Section | Số trang |
|---|---:|---|---:|
| `timeline-js` | 24 | `best-practices` | 7 |
| `timeline-react` | 21 | `integrations` | 6 |
| `examples` | 13 | `about` | 5 |
| `features` | 12 | `graph-nexus` | 3 |
| `installing` | 10 | `site` | 1 |
| `basics` | 8 | **Tổng cộng** | **110** |

- **Trang dài nhất / ngắn nhất:** Dài nhất là `graph-nexus-timeline-js-api` (*Nexus Timeline API Reference*, **41.246** ký tự; thứ hai là bản React **34.757** ký tự). Ngắn nhất là `examples-teammessages` (*Launch week messages*, **105** ký tự; thứ hai là `examples-projecttimeline`, **119** ký tự). Tổng dung lượng markdown là **443.612** ký tự.
- **Số cặp gần trùng:** **16** cặp khác `section` có Jaccard shingle 5 từ $\ge 0{,}5$ (toàn bộ là các trang `graph-nexus-timeline-react-`* trùng nội dung với `graph-nexus-timeline-js-*`).
- **Top API symbol phổ biến nhất (theo số trang xuất hiện):** `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8), `Chart.expand` (6), `Chart.setProperties` (6), `Graph.neighbours` (6), `Chart.merge` (6), `Chart.options` (6).

**Nhận xét:** Corpus này gây khó cho chunk-level retrieval vì ba đặc điểm chính: (1) **Trùng lặp cao** giữa hai nhánh `timeline-js` và `timeline-react` (45/110 trang) làm tốn một nửa số slot trong top-$k$ cho cùng một ý; (2) **Độ dài trang cực lệch** (từ 105 đến 41.246 ký tự) khiến danh sách API/centrality bị cắt rời khỏi ngữ cảnh mục cha nếu chia cửa sổ cố định; và (3) **Thông tin rải rác kèm mâu thuẫn ngầm** giữa trang tính năng (`features/pdf-export`) với các trang bảo mật/cài đặt (`about/security`, `integrations/third-party-libraries`).

---

## 2. Chunking, BM25, flat RAG

Thống kê toàn corpus: `fixed_chunks` sinh **499** chunk (median **1.200**, max **1.200** ký tự); `heading_chunks` sinh **808** chunk (median **386**, max **3.577** ký tự). Trên toàn bộ 23 câu hỏi có đáp án, gold-page recall trung bình ở top-6 của `heading` đạt **93,48%**, vượt `fixed` (**92,03%**).

| Câu hỏi | Loại | Gold page(s) | `fixed` top-6 | `heading` top-6 |
|---|---|---|---:|---:|
| `q01` (WebGL support) | `single_hop` | `graph-nexus-integrations-webgl` | Có (1/1) | Có (1/1) |
| `q04` (Combos & layouts) | `single_hop` | `...-basics-combos`, `...-basics-layout-basics` | Đủ (2/2) | Đủ (2/2) |
| `q07` (Centrality direction) | `aggregation` | `graph-nexus-features-graph-centrality` | Có (1/1) | Có (1/1) |
| `q11` (PDF export library) | `conflict` | `...-pdf-export`, `...-security`, `...-third-party-libraries` | **Thiếu (2/3)** | **Đủ (3/3)** |
| `q14` (Timeline 2.0 React) | `cross_component` | `...-timeline-react-migration`, `...-timeline-js-migration` | Đủ (2/2) | Đủ (2/2) |
| `q18` (Deprecation & cadence) | `multi_hop` | `...-deprecation-process`, `...-installing-upgrading` | Một phần (1/2) | Một phần (1/2) |

- **Vai trò của breadcrumb (**`Title > H2 > H3`**):** Các mục con rất ngắn (ví dụ `## Dependencies` trong trang `PDF Export` chỉ viết *"None. The PDF writer is built into Nexus..."*, không lặp lại cụm từ `"PDF export"`). Tiền tố `PDF Export > Dependencies` gắn chủ đề trang vào từng chunk giúp BM25 khớp được từ khoá `"PDF export"` và đưa đủ cả 3 trang gold của `q11` vào top-6 (so với 2/3 của `fixed`), đồng thời giúp LLM hiểu đoạn văn thuộc tính năng nào.
- **Vai trò của** `tokenize()` **tách** `camelCase` **và** `dotted.names`**:** Câu hỏi tự nhiên thường hỏi bằng từ rời (*"check WebGL support"*, *"aggregate links"*), trong khi tài liệu viết tên hàm `GraphNexus.webGLSupport()` hoặc tuỳ chọn `aggregateLinks`. Nhờ tách thành cả token nguyên gốc (`graphnexus.webglsupport`) lẫn các từ thành phần (`web`, `gl`, `support`), BM25 vừa khớp chính xác khi người dùng nêu tên API, vừa khớp từ vựng khi câu hỏi diễn đạt bằng ngôn ngữ tự nhiên.

---

## 3. Agentic loop

| Câu / Truy vấn | Số bước | Chuỗi hành động (`action(arg)` → số chunk mới) | Dừng vì |
|---|---:|---|---|
| `q01` (*WebGL support*) | 1 | `answer()` | Đủ ngữ cảnh ngay từ lượt `tool_search` đầu (`sufficient=True`) |
| `q07` (*Centrality link direction*) | 4 | `search("Graph Centrality Degree...")` (+4) → `search("...EigenCentrality...")` (+2) → `search("Graph.closeness...")` (+2) → `answer()` | Gom đủ 4 độ đo centrality, judge xác nhận `sufficient=True` |
| Truy vấn liên kết tuần tự Basics (`Loading Data` → trang kế) | 3 | `search("Map Mode API symbol...")` (+2) → `open_page("graph-nexus-basics-map-mode")` (+1) → `answer()` | Đọc trọn trang đích và dừng khi `sufficient=True` |
| `q24` (*Commercial license cost per seat*) | 4 | 4 lượt `search(...)` liên tiếp (+1, +1, +1, +3 chunk) | Chạm trần `max_steps=4` (`sufficient=False`), generator từ chối trả lời |

*(Ghi chú thực nghiệm: trên 25 câu benchmark, controller* `MODEL_FAST` *chọn* `answer` *22 lần và* `search` *15 lần; khi trang mục lục* `graph-nexus` *đã lọt vào kết quả BM25, model ưu tiên* `search`*/*`open_page` *trực tiếp tới slug đích thay vì gọi trung gian* `follow_links`*, và dừng sớm ở bước 3 trên* `q02` *khi truy vấn lặp không thêm được chunk mới — điều kiện dừng "bị kẹt").*

- **Chi phí so với** `flat`**:** Trung bình mỗi câu `agentic` gọi **2,5** lời gọi LLM (so với **1,0** của `flat`), tiêu thụ **6.104 / 154** token in/out (gấp **2,46×** input và **3,02×** output so với **2.478 / 51** của `flat`) và tăng độ trễ từ **5,87s** lên **19,51s** (**3,3×**). Tuy nhiên, nhờ các bước điều hướng dùng `MODEL_FAST` giá rẻ (`$0.10 / $0.50` mỗi 1M token), chi phí trung bình chỉ nhỉnh hơn không đáng kể (**$0,0056** vs **$0,0055**/câu) nhưng kéo accuracy tăng từ **86%** lên **92%** (+6 điểm %).

---

## 4. Compiled wiki

- **Các dòng** `CONFLICT:` **phát hiện tự động trong** `data/wiki/_lint.md` **(5 dòng, trích nguyên văn mâu thuẫn PDF):**
  > - **dependencies-security**: `CONFLICT: PDF export is described as requiring no additional dependencies [graph-nexus-features-pdf-export] vs PDF export is described as using PDFKit and optionally SVG-to-PDFKit [graph-nexus-integrations-third-party-libraries].`
  > - **export**: `CONFLICT: Nexus PDF chart export requires importing PDFKit, with SVG-to-PDFKit optionally [graph-nexus-about-security] [graph-nexus-integrations-third-party-libraries] vs Nexus exports charts to PDF with chart.export() without additional dependencies [graph-nexus-features-pdf-export].`
  > *(Ngoài ra bộ lint còn bắt được mâu thuẫn giá trị mặc định* `showEventFolds` *giữa* `timeline-js-events` *và* `timeline-js-migration`*, cùng mâu thuẫn gói* `nexusgraph` *vs* `graph-nexus`*).*
- **Kiểm chứng trên trang gốc (**`data/raw/`**):** Mâu thuẫn hoàn toàn có thật. Trang `graph-nexus-features-pdf-export.md` (dòng 18–20) khẳng định: *"## Dependencies — None. The PDF writer is built into Nexus, so there is nothing extra to install, import or load with a script tag."* Ngược lại, `graph-nexus-integrations-third-party-libraries.md` (dòng 22) viết *"PDF export uses PDFKit and can also use SVG-to-PDFKit"*, và `graph-nexus-about-security.md` (dòng 31) ghi chú *"Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins."*
- **Chi phí index wiki (**`out/index_costs.json`**):** **132** lời gọi LLM (110 fast + 22 strong), **397.886** token vào / **54.419** token ra, tổng thời gian LLM **1.789,0s**, chi phí **$0,4746** (đã loại bỏ 16 trang `timeline-react-`* trùng lặp trước khi gom facts).

---

## 5. Knowledge graph

Đồ thị đầy đủ (`out/graph.json`) có **958 node** và **3.243 cạnh** trên 3 lớp (`deterministic`: 1.242 cạnh, `llm`: 617 cạnh, `derived`: 1.384 cạnh).

| Nhóm | Chi tiết số lượng theo loại / quan hệ | Lớp |
|---|---|---|
| **Nodes (958)** | `Symbol`: 266 · `Feature`: 158 · `Value`: 134 · `Page`: 110 · `Option`: 102 · `Component`: 60 · `Method`: 44 · `Library`: 28 · `Mode`: 18 · `Event`: 16 · `Section`: 11 · `Object`: 11 | Deterministic + LLM |
| **Cạnh cấu trúc (1.242)** | `MENTIONS`: 434 · `LINKS_TO`: 347 · `MEMBER_OF`: 256 · `IN_SECTION`: 110 · `NEXT`: 95 | `deterministic` |
| **Cạnh ngữ nghĩa (617)** | `CONFIGURED_BY`: 240 · `DEFAULT_IS`: 131 · `REQUIRES`: 105 · `PART_OF`: 64 · `INCOMPATIBLE_WITH`: 26 · `IGNORES`: 24 · `ALTERNATIVE_TO`: 22 · `REPLACED_BY`: 5 | `llm` |
| **Cạnh suy dẫn (1.384)** | `MENTIONED_IN`: 932 · `RELATED`: 452 | `derived` |

- **Tỉ lệ triple bị loại (**`out/triples_audit.jsonl`**, tổng 621 triple thô từ 110 trang):** Sai ontology (`bad_ontology`): **0,00%** (0/621); sai bằng chứng (`bad_evidence`): **0,00%** (0/621); rỗng hoặc tự nối chính mình (`empty_or_self`): **0,64%** (4/621); giữ lại hợp lệ: **99,36%** (617/621). `claude-sonnet-5` tuân thủ rất chặt danh sách `RELATIONS` đóng và trích nguyên văn câu trong trang.
- **3 triple hữu ích nhất:**
  1. `Chart.serialize -[IGNORES]-> Aggregate Links` (`[graph-nexus-features-aggregate-links]`, *"When saving your chart using chart.serialize, link aggregation is ignored."*) — giải thích trực tiếp bẫy mất cấu hình ở `q16`.
  2. `PDF chart export -[REQUIRES]-> PDFKit` (`[graph-nexus-about-security]`) — nối thực thể `PDF export` với trang bảo mật mà tìm kiếm từ khoá thuần tuý trên trang tính năng không thấy.
  3. `Alpha features -[INCOMPATIBLE_WITH]-> production environment` (`[graph-nexus-about-alpha-beta-features]`) — phân tách rõ mức độ an toàn production giữa Alpha và Beta cho các câu bắc cầu như `q17`.
- **1 triple nhiễu/kém chất lượng lọt qua bộ lọc và lý do:**
`deprecated API -[REPLACED_BY]-> something better` (`tail_type="Value"`, nguồn `[graph-nexus-about-deprecation-process]`, evidence: *"it's been replaced by something better"*). Triple này lọt lưới vì quan hệ `REPLACED_BY` thuộc đúng ontology, `tail_type="Value"` thuộc `ENTITY_TYPES`, và cụm trích dẫn xuất hiện nguyên văn 100% trong bài viết nên `evidence_ok()` trả `True` — minh hoạ giới hạn của kiểm tra chuỗi con bề mặt khi LLM trích một đại từ/cụm danh từ mơ hồ làm thực thể.

---

## 6. GraphRAG

- **Phân tích* `q11` *(Does PDF export require any third-party library?):**
  - Subgraph GraphRAG (2 hop từ seeds `ent:pdf export`, `ent:export`, `ent:nexus` + 3 trang BM25) thu được **211 node, 423 cạnh** và chọn ra 6 trang: `graph-nexus-features-pdf-export`, `graph-nexus`, `graph-nexus-api`, `graph-nexus-integrations-third-party-libraries`, `graph-nexus-about-security`, `graph-nexus-features-chart-export` — trùng 5/6 trang với top-6 của `flat` (thay `basics-architecture` bằng `api`) và đạt **gold-page recall = 100%** (đủ cả 3 trang gold).
  - Tuy nhiên `graph` chỉ đạt **0,5 điểm** trên `q11`: phần facts chứa 4 cạnh `PDF export -[REQUIRES]-> PDFKit / SVG-to-PDFKit`, còn khi gắn 1 chunk BM25 tốt nhất cho trang `graph-nexus-features-pdf-export`, hàm chọn trúng chunk `#0` (`PDF Export > Introduction`) thay vì chunk `#1` (`PDF Export > Dependencies: None...` do chunk này không chứa từ `"third-party"` hay `"library"`). Generator vì thế chỉ thấy chiều khẳng định `PDFKit` mà không thấy câu phủ định.
- **Thử nghiệm bỏ hub cut-off (**`HUB_DEGREE = ∞` **thay vì** `40`**):** Đồ thị có các siêu nút bậc rất lớn như `page:graph-nexus-api-signatures` (bậc 180), `page:graph-nexus-basics-combos` (118), `page:graph-nexus-basics-map-mode` (117), `obj:Chart` (69). Khi bỏ ngưỡng cắt bậc 40, subgraph của `q11` phình từ **211 node / 423 cạnh** lên **290 node / 680 cạnh** (+61% cạnh), và trên `q04` (combos & layouts) nổ gấp đôi từ **243 node / 546 cạnh** lên **507 node / 1.384 cạnh** (ôm hơn nửa đồ thị). Các cạnh đi xuyên qua `page:graph-nexus-api` kéo theo hàng loạt symbol không liên quan làm loãng top `MAX_FACTS=40` và giảm độ chính xác xếp hạng trang.

---

## 7. Benchmark

Kết quả chạy đầy đủ **6 hệ thống × 25 câu hỏi** (`out/benchmark.md`, 0 lỗi; chi phí index: `wiki` = **$0,4746**, `graph` = **$1,2177**):

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---:|---:|---:|---:|---:|---:|---:|
| `closed_book` | 28% | 0% | 6.89 | 1.0 | 2001 / 71 | 0.0047 | 0 |
| `flat` | 86% | 93% | 5.87 | 1.0 | 2478 / 51 | 0.0055 | 0 |
| `agentic` | **92%** | 92% | 19.51 | 2.5 | 6104 / 154 | 0.0056 | 0 |
| `wiki` | 72% | 98% | 5.84 | 1.0 | 3351 / 54 | 0.0072 | 0 |
| `graph` | 74% | 88% | 5.85 | 1.0 | 4144 / 43 | 0.0087 | 0 |
| `hybrid` | 88% | **98%** | 6.61 | 1.0 | 4438 / 51 | 0.0094 | 0 |

**Accuracy theo loại câu hỏi:**

| type | `closed_book` | `flat` | `agentic` | `wiki` | `graph` | `hybrid` |
|---|---:|---:|---:|---:|---:|---:|
| `aggregation` (n=2) | 0% | 75% | **100%** | 25% | 75% | 75% |
| `conflict` (n=1) | 50% | 0% | 50% | **100%** | 50% | 0% |
| `cross_component` (n=3) | 33% | **100%** | **100%** | 67% | 67% | **100%** |
| `multi_hop` (n=4) | 62% | 88% | **100%** | 88% | 38% | **100%** |
| `single_hop` (n=13) | 15% | **96%** | **96%** | 77% | 85% | 88% |
| `unanswerable` (n=2) | 50% | 50% | 50% | 50% | **100%** | **100%** |

1. **Hệ thống thắng ở từng loại câu & nguyên nhân:**
   - `single_hop` (`flat`, `agentic` cùng **96%**) và `cross_component` (`flat`, `agentic`, `hybrid` cùng **100%**): tài liệu SDK đặt tên hàm/thuộc tính rõ ràng nên BM25 + heading breadcrumb truy xuất trúng đoạn ngay từ lượt đầu (như `q01`, `q10`, `q14`).
   - `multi_hop` (`agentic`, `hybrid` cùng **100%** vs `flat` **88%**): ở `q18` (quy trình deprecation + chu kỳ phát hành major version), `flat` chỉ lấy được 1/2 trang gold (thiếu chu kỳ *"roughly once a year"* ở trang `installing-upgrading`), trong khi `agentic` chủ động tìm bổ sung và `hybrid` bắc cầu qua đồ thị kết hợp chunk văn bản để đạt 1,0. Riêng `graph` thuần chỉ đạt 38% (thua ở `q17`, `q23`) vì mỗi trang chỉ gắn 1 chunk nên mất chi tiết ngoài triple.
   - `aggregation` (`agentic` **100%** vs `flat`/`graph`/`hybrid` **75%**, `wiki` **25%**): ở `q07` (liệt kê các độ đo centrality xét chiều cạnh), một trang dài bị cắt thành nhiều chunk khiến `flat` bỏ sót `betweenness` (0,5 điểm); `agentic` chạy 3 truy vấn liên tiếp thu gom trọn các mục của trang `graph-centrality` nên đạt 1,0.
   - `conflict` (`wiki` **100%** duy nhất trên `q11`): bước biên dịch chủ đề đặt các facts đối lập cạnh nhau và ghi sẵn dòng `CONFLICT:`, nên lúc hỏi generator nhận diện ngay hai phía thay vì chọn ngầm một nguồn như `flat`/`hybrid`.
   - `unanswerable` (`graph`, `hybrid` **100%** vs các hệ thống khác **50%**): ở `q25` (hỏi cách cài đặt cho Svelte), `flat`/`agentic`/`wiki` thấy hướng dẫn `npm install graph-nexus` chung nên hướng dẫn cài gói và bị chấm 0; ngữ cảnh cấu trúc của `graph`/`hybrid` liệt kê rõ các framework được hỗ trợ (Angular, React, Vue, plain JS) nên model từ chối đúng.
2. **Gold-page recall có giải thích hết accuracy không?**

   **Không.** Recall cao là điều kiện cần nhưng chưa đủ. Minh chứng rõ nhất là `wiki`: đạt **gold-page recall 98%** (cao nhất bảng cùng `hybrid`) nhưng accuracy chỉ đạt **72%** (thấp nhất trong 5 hệ thống có retrieval). Ở `q19` và `q21`, `wiki` có `recall = 1.0` nhưng bị **0,0 điểm** vì bước nén mỗi trang xuống tối đa 10 atomic facts đã làm rơi chi tiết cách sửa lỗi TypeScript 6.10 (`graph-nexus.d.ts`) và danh sách ngôn ngữ không hỗ trợ. Tương tự, `flat` và `hybrid` đạt **recall 100%** trên `q11` nhưng vẫn bị **0,0 điểm** vì chỉ lấy trúng chunk `Introduction` chứ không lấy trúng chunk `Dependencies` của trang `pdf-export`.
3. **Điểm hoà vốn (Break-even analysis) của** `wiki` **và** `graph`**:**

   Công thức số câu hỏi hoà vốn $N^* = \dfrac{C_{\text{index}}}{c_{\text{baseline}} - c_{\text{system}}}$.
   - Với `wiki` ($C_{\text{index}} = 0{,}4746$, $c_{\text{wiki}} = 0{,}0072$/câu) và `graph` ($C_{\text{index}} = 1{,}2177$, $c_{\text{graph}} = 0{,}0087$/câu): do ngữ cảnh đưa vào generator dài hơn 6 chunk ngắn của `flat` ($c_{\text{flat}} = 0{,}0055$/câu) và các lượt điều hướng của `agentic` dùng model `fast` rất rẻ ($c_{\text{agentic}} = 0{,}0056$/câu), nên $c_{\text{baseline}} - c_{\text{wiki/graph}} < 0$ → **không bao giờ hoà vốn về tiền token** trên cấu hình này.
   - Đổi lại, nếu so với một agent dùng `MODEL_STRONG` cho cả 2,5 lượt gọi (~$0{,}0138$/câu), `wiki` sẽ hoà vốn sau $0{,}4746 / (0{,}0138 - 0{,}0072) \approx \mathbf{72}$ câu hỏi, còn `hybrid` hoà vốn sau $1{,}2177 / (0{,}0138 - 0{,}0094) \approx \mathbf{277}$ câu hỏi — đồng thời giảm độ trễ lúc hỏi từ **19,51s** xuống **5,84s–6,61s** (~3× nhanh hơn).
4. **Kiểm tra tay 5 câu của Judge & Thiên lệch LLM-as-judge:**
   - Đối chiếu tay 5 lượt chấm (`flat` trên `q11`, `wiki` trên `q11`, `flat` trên `q07`, `flat` trên `q25`, và `agentic` trên `q19`): **đồng ý 4/5 (80%)** với judge.
   - Trường hợp bất đồng duy nhất là `agentic` **trên** `q19`: câu trả lời nêu đủ nguyên nhân đổi bundle 6.10 và cả hai cách sửa, kèm câu *"it remains forward-compatible until the next major version"*. Judge trừ xuống **0,5** vì cho rằng chi tiết này bịa ngoài đáp án mẫu (`expected`), nhưng kiểm tra tệp gốc `graph-nexus-installing-upgrading.md` (dòng 116) xác nhận câu đó **đúng nguyên văn tài liệu**. Điều này bộc lộ thiên lệch bám cứng vào rubric tóm tắt (*reference-completeness bias*), bên cạnh thiên lệch tự ưu tiên văn phong của chính mình (*self-preference bias*, Panickssery et al. 2024) và ưu tiên câu trả lời dài (*verbosity bias*, Zheng et al. 2023) khi judge dùng chung `claude-sonnet-5` với generator.
5. **Ý nghĩa thống kê (Bootstrap 95% CI, 1.000 lần lấy mẫu lại có hoàn lại $n=25$ câu):**
   - `agentic - flat`: hiệu quan sát **+6,0%**, 95% CI **[-2,0%, +14,0%]** (chứa 0 → chưa đủ ý nghĩa thống kê ở mức 95% với $n=25$).
   - `hybrid - flat`: **+2,0%**, 95% CI **[-6,0%, +14,0%]** (chứa 0).
   - `hybrid - graph`: **+14,0%**, 95% CI **[+2,0%, +28,0%]** (không chứa 0 → việc ghép thêm chunk BM25 giúp `hybrid` vượt `graph` thuần có ý nghĩa thống kê).
   - `agentic - wiki`: **+20,0%**, 95% CI **[+8,0%, +34,0%]** (không chứa 0 → `agentic` vượt `wiki` có ý nghĩa thống kê).
   - *Giới hạn:* Cỡ mẫu nhỏ ($n=25$, nhóm `conflict` chỉ có 1 câu nên mỗi câu dịch chuyển 4% tổng điểm), chỉ chạy 1 lần mỗi hệ thống, endpoint proxy cộng cố định ~2.000 input token system-wrapper cho mỗi lời gọi, và bảng giá `PRICE_`* là giá tham chiếu ước tính.

---

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn kiến trúc kết hợp **Heading-BM25 Flat RAG làm đường dẫn mặc định** và bật **Agentic Sufficient-Context loop** cho các câu hỏi phức tạp, kèm một tác vụ chạy nền kiểu **Wiki Lint** mỗi kỳ phát hành để bắt mâu thuẫn tài liệu."*

Số liệu mục 7 cho thấy `flat` với `heading_chunks` đã giải quyết tới **86%** câu hỏi (96% nhóm `single_hop`) chỉ trong **5,87s** mà không tốn bất kỳ chi phí lập chỉ mục nào hay rủi ro rơi rớt chi tiết API như `wiki` (72%). Khi người dùng hỏi câu tổng hợp hoặc đa bước, nâng cấp lên `agentic` đẩy độ chính xác lên mức cao nhất (**92%**, đạt 100% ở cả `multi_hop`, `aggregation` và `cross_component`) với chi phí tăng thêm chỉ **+$0,0001/câu** nhờ dùng model nhỏ làm controller. Riêng kỹ thuật biên dịch của `wiki` rất đáng chạy offline như một công cụ kiểm toán chất lượng tài liệu (bắt trúng toàn bộ 5 mâu thuẫn như lỗi PDFKit ở `q11` với giá chỉ **$0,47**) thay vì thay thế trực tiếp truy xuất nguyên văn lúc hỏi.
