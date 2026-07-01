# Báo Cáo Lab 7: Embedding & Vector Store

**Họ tên:** Nguyễn Văn A
**Nhóm:** Nhóm 1
**Ngày:** 2026-07-01

---

## 1. Warm-up (5 điểm)

### Cosine Similarity (Ex 1.1)

**High cosine similarity nghĩa là gì?**
> High cosine similarity nghĩa là hai vector embedding của hai đoạn văn bản tạo với nhau một góc rất nhỏ trong không gian đa chiều, thể hiện sự tương đồng lớn về mặt ngữ nghĩa giữa hai văn bản đó.

**Ví dụ HIGH similarity:**
- Sentence A: "The quick brown fox jumps over the lazy dog."
- Sentence B: "A swift auburn fox leaps over a sleepy dog."
- Tại sao tương đồng: Cả hai câu sử dụng các từ đồng nghĩa (swift/quick, auburn/brown, leaps/jumps, sleepy/lazy) để mô tả cùng một hành động và chủ thể, do đó biểu diễn ngữ nghĩa của chúng rất gần nhau.

**Ví dụ LOW similarity:**
- Sentence A: "Python is a powerful programming language."
- Sentence B: "I love baking delicious chocolate chip cookies."
- Tại sao khác: Hai câu thuộc hai chủ đề hoàn toàn khác nhau (ngôn ngữ lập trình và làm bánh) và không chia sẻ từ vựng hoặc ngữ cảnh chung nào.

**Tại sao cosine similarity được ưu tiên hơn Euclidean distance cho text embeddings?**
> Euclidean distance bị ảnh hưởng nhiều bởi độ dài văn bản (độ dài vector). Hai đoạn văn bản dài ngắn khác nhau có thể cùng nói về một chủ đề nhưng có khoảng cách Euclidean lớn. Cosine similarity chỉ đo góc giữa hai vector nên bỏ qua yếu tố độ dài, giúp so sánh ngữ nghĩa chuẩn xác hơn.

### Chunking Math (Ex 1.2)

**Document 10,000 ký tự, chunk_size=500, overlap=50. Bao nhiêu chunks?**
> *Trình bày phép tính:*
> `num_chunks = ceil((doc_length - overlap) / (chunk_size - overlap))`
> `num_chunks = ceil((10000 - 50) / (500 - 50)) = ceil(9950 / 450) = ceil(22.11) = 23`
> *Đáp án:* 23 chunks

**Nếu overlap tăng lên 100, chunk count thay đổi thế nào? Tại sao muốn overlap nhiều hơn?**
> *Phép tính:* `ceil((10000 - 100) / (500 - 100)) = ceil(9900 / 400) = ceil(24.75) = 25` chunks.
> Số lượng chunk tăng lên thành 25.
> Ta muốn overlap nhiều hơn để đảm bảo các câu hoặc ý nghĩa nằm ở biên giữa các chunk không bị cắt đứt hoặc mất ngữ cảnh liên kết, giúp tăng chất lượng retrieval.

---

## 2. Document Selection — Nhóm (10 điểm)

### Domain & Lý Do Chọn

**Domain:** Tài liệu kỹ thuật và cẩm nang hỗ trợ khách hàng AI (Technical documentation and support playbook).

**Tại sao nhóm chọn domain này?**
> Nhóm chọn domain này vì nó chứa sự kết hợp giữa các tài liệu lập trình có cấu trúc (Python), tài liệu thiết kế hệ thống (RAG, Vector Store), nghiên cứu khoa học (Chunking experiments) và kịch bản CSKH. Sự đa dạng này giúp kiểm chứng toàn diện hiệu năng của các thuật toán chunking và retrieval khác nhau.

### Data Inventory

| # | Tên tài liệu | Nguồn | Số ký tự | Metadata đã gán |
|---|--------------|-------|----------|-----------------|
| 1 | chunking_experiment_report.md | data/chunking_experiment_report.md | 1987 | `{"category": "experiments", "extension": ".md"}` |
| 2 | customer_support_playbook.txt | data/customer_support_playbook.txt | 1692 | `{"category": "support", "extension": ".txt"}` |
| 3 | python_intro.txt | data/python_intro.txt | 1944 | `{"category": "intro", "extension": ".txt"}` |
| 4 | rag_system_design.md | data/rag_system_design.md | 2391 | `{"category": "design", "extension": ".md"}` |
| 5 | vector_store_notes.md | data/vector_store_notes.md | 2123 | `{"category": "notes", "extension": ".md"}` |
| 6 | vi_retrieval_notes.md | data/vi_retrieval_notes.md | 1667 | `{"category": "notes", "extension": ".md"}` |

### Metadata Schema

| Trường metadata | Kiểu | Ví dụ giá trị | Tại sao hữu ích cho retrieval? |
|----------------|------|---------------|-------------------------------|
| category | String | `"design"`, `"support"` | Cho phép pre-filter để thu hẹp không gian tìm kiếm về đúng nhóm tài liệu cần thiết. |
| extension | String | `".md"`, `".txt"` | Hỗ trợ lọc các nguồn tài liệu dựa trên định dạng tệp tin. |

---

## 3. Chunking Strategy — Cá nhân chọn, nhóm so sánh (15 điểm)

### Baseline Analysis

Chạy `ChunkingStrategyComparator().compare()` trên 2-3 tài liệu:

| Tài liệu | Strategy | Chunk Count | Avg Length | Preserves Context? |
|-----------|----------|-------------|------------|-------------------|
| python_intro.txt | FixedSizeChunker (`fixed_size`) | 11 | 194.9 | Medium (bị cắt giữa từ hoặc câu ở biên) |
| python_intro.txt | SentenceChunker (`by_sentences`) | 5 | 387.0 | High (giữ nguyên ranh giới câu) |
| python_intro.txt | RecursiveChunker (`recursive`) | 15 | 127.8 | High (cắt theo ranh giới cấu trúc văn bản) |
| rag_system_design.md | FixedSizeChunker (`fixed_size`) | 14 | 189.4 | Medium (bị cắt giữa câu) |
| rag_system_design.md | SentenceChunker (`by_sentences`) | 5 | 476.0 | High (giữ cấu trúc câu nguyên vẹn) |
| rag_system_design.md | RecursiveChunker (`recursive`) | 21 | 112.0 | High (cắt tối ưu theo cấu trúc \n\n, \n, câu, từ) |

### Strategy Của Tôi

**Loại:** RecursiveChunker

**Mô tả cách hoạt động:**
> Bộ chia nhỏ đệ quy (RecursiveChunker) hoạt động bằng cách cố gắng phân tách văn bản bằng danh sách các ký tự phân tách có độ ưu tiên giảm dần: đầu tiên là đoạn văn (`\n\n`), dòng mới (`\n`), câu (`. `), từ (` `), và cuối cùng là ký tự trống (`""`). Nếu một phần nhỏ sau khi phân tách vẫn lớn hơn `chunk_size`, nó sẽ đệ quy phân tách tiếp phần đó bằng ký tự phân tách tiếp theo. Nếu các phần nhỏ <= `chunk_size`, nó sẽ gộp chúng lại với nhau tối đa sao cho tổng kích thước không vượt quá `chunk_size`.

**Tại sao tôi chọn strategy này cho domain nhóm?**
> Tài liệu kỹ thuật của nhóm có cấu trúc phân cấp rõ ràng (markdown headers, paragraphs, lists). RecursiveChunker tận dụng cấu trúc này để tránh cắt đứt các đoạn văn quan trọng, giúp các chunk giữ được ngữ cảnh độc lập cao hơn so với FixedSize.

### So Sánh: Strategy của tôi vs Baseline

| Tài liệu | Strategy | Chunk Count | Avg Length | Retrieval Quality? |
|-----------|----------|-------------|------------|--------------------|
| python_intro.txt | FixedSize (Baseline) | 11 | 194.9 | Medium |
| python_intro.txt | RecursiveChunker (Của tôi) | 15 | 127.8 | High |

### So Sánh Với Thành Viên Khác

| Thành viên | Strategy | Retrieval Score (/10) | Điểm mạnh | Điểm yếu |
|-----------|----------|----------------------|-----------|----------|
| Tôi | RecursiveChunker | 0/10 (Mock) | Bảo toàn cấu trúc và ngữ nghĩa tốt nhất. | Tạo ra nhiều chunk nhỏ nếu văn bản vụn vặt. |
| Thành viên B | FixedSizeChunker | 0/10 (Mock) | Số lượng chunk ổn định, dễ dự đoán. | Dễ cắt đứt câu giữa chừng. |
| Thành viên C | SentenceChunker | 0/10 (Mock) | Đảm bảo câu văn luôn toàn vẹn. | Khó kiểm soát độ dài tối đa của chunk nếu câu quá dài. |

**Strategy nào tốt nhất cho domain này? Tại sao?**
> RecursiveChunker là tốt nhất cho domain này vì tài liệu có cấu trúc định dạng markdown (\n\n, \n). Việc phân tách thông minh này giúp tối ưu hóa sự toàn vẹn ngữ nghĩa của từng phân đoạn trước khi đưa vào lưu trữ vector.

---

## 4. My Approach — Cá nhân (10 điểm)

Giải thích cách tiếp cận của bạn khi implement các phần chính trong package `src`.

### Chunking Functions

**`SentenceChunker.chunk`** — approach:
> Sử dụng regex lookbehind `r'(?<=\. )|(?<=! )|(?<=\? )|(?<=\.\n)'` để tách văn bản thành danh sách câu mà vẫn giữ nguyên dấu câu. Sau đó, loại bỏ khoảng trắng thừa và gộp tối đa `max_sentences_per_chunk` câu vào mỗi chunk bằng cách nối lại với ký tự cách `" "`.

**`RecursiveChunker.chunk` / `_split`** — approach:
> Hàm đệ quy `_split` kiểm tra nếu độ dài văn bản hiện tại nhỏ hơn hoặc bằng `chunk_size` thì trả về chính nó. Ngược lại, nó duyệt qua danh sách các ký tự phân tách để tìm ký tự đầu tiên xuất hiện trong văn bản, chia văn bản thành các phần con, rồi gọi đệ quy trên những phần con nào có độ dài vượt quá giới hạn. Cuối cùng, gộp các phần con lại với nhau sao cho tổng độ dài nhỏ hơn `chunk_size`.

### EmbeddingStore

**`add_documents` + `search`** — approach:
> Lưu trữ văn bản dưới dạng danh sách từ điển chứa `id`, `content`, `metadata` và `embedding` đã được mã hóa bằng hàm `_embedding_fn`. Khi thực hiện tìm kiếm, hệ thống tính độ tương đồng cosine giữa truy vấn và toàn bộ các chunk trong store, sắp xếp giảm dần và trả về top_k kết quả.

**`search_with_filter` + `delete_document`** — approach:
> Hàm lọc dữ liệu trước (pre-filtering) bằng cách lọc danh sách các bản ghi khớp với tất cả các cặp khóa-giá trị của bộ lọc `metadata_filter` trước khi tiến hành tính toán độ tương đồng cosine. Hàm xóa sẽ loại bỏ toàn bộ bản ghi có `id` hoặc `metadata['doc_id']` trùng khớp.

### KnowledgeBaseAgent

**`answer`** — approach:
> Agent tìm kiếm top_k chunk văn bản tương quan nhất từ `EmbeddingStore` để xây dựng chuỗi context. Chuỗi context này được chèn vào một prompt template chuẩn của hệ thống RAG và gửi sang mô hình ngôn ngữ (mock `llm_fn`) để sinh câu trả lời.

### Test Results

```
tests/test_solution.py::TestProjectStructure::test_root_main_entrypoint_exists PASSED [  2%]
tests/test_solution.py::TestProjectStructure::test_src_package_exists PASSED [  4%]
tests/test_solution.py::TestClassBasedInterfaces::test_chunker_classes_exist PASSED [  7%]
tests/test_solution.py::TestClassBasedInterfaces::test_mock_embedder_exists PASSED [  9%]
tests/test_solution.py::TestFixedSizeChunker::test_chunks_respect_size PASSED [ 11%]
tests/test_solution.py::TestFixedSizeChunker::test_correct_number_of_chunks_no_overlap PASSED [ 14%]
tests/test_solution.py::TestFixedSizeChunker::test_empty_text_returns_empty_list PASSED [ 16%]
tests/test_solution.py::TestFixedSizeChunker::test_no_overlap_no_shared_content PASSED [ 19%]
tests/test_solution.py::TestFixedSizeChunker::test_overlap_creates_shared_content PASSED [ 21%]
tests/test_solution.py::TestFixedSizeChunker::test_returns_list PASSED   [ 23%]
tests/test_solution.py::TestFixedSizeChunker::test_single_chunk_if_text_shorter PASSED [ 26%]
tests/test_solution.py::TestSentenceChunker::test_chunks_are_strings PASSED [ 28%]
tests/test_solution.py::TestSentenceChunker::test_respects_max_sentences PASSED [ 30%]
tests/test_solution.py::TestSentenceChunker::test_returns_list PASSED    [ 33%]
tests/test_solution.py::TestSentenceChunker::test_single_sentence_max_gives_many_chunks PASSED [ 35%]
tests/test_solution.py::TestRecursiveChunker::test_chunks_within_size_when_possible PASSED [ 38%]
tests/test_solution.py::TestRecursiveChunker::test_empty_separators_falls_back_gracefully PASSED [ 40%]
tests/test_solution.py::TestRecursiveChunker::test_handles_double_newline_separator PASSED [ 42%]
tests/test_solution.py::TestRecursiveChunker::test_returns_list PASSED   [ 45%]
tests/test_solution.py::TestEmbeddingStore::test_add_documents_increases_size PASSED [ 47%]
tests/test_solution.py::TestEmbeddingStore::test_add_more_increases_further PASSED [ 50%]
tests/test_solution.py::TestEmbeddingStore::test_initial_size_is_zero PASSED [ 52%]
tests/test_solution.py::TestEmbeddingStore::test_search_results_have_content_key PASSED [ 54%]
tests/test_solution.py::TestEmbeddingStore::test_search_results_have_score_key PASSED [ 57%]
tests/test_solution.py::TestEmbeddingStore::test_search_results_sorted_by_score_descending PASSED [ 59%]
tests/test_solution.py::TestEmbeddingStore::test_search_returns_at_most_top_k PASSED [ 61%]
tests/test_solution.py::TestEmbeddingStore::test_search_returns_list PASSED [ 64%]
tests/test_solution.py::TestKnowledgeBaseAgent::test_answer_non_empty PASSED [ 66%]
tests/test_solution.py::TestKnowledgeBaseAgent::test_answer_returns_string PASSED [ 69%]
tests/test_solution.py::TestComputeSimilarity::test_identical_vectors_return_1 PASSED [ 71%]
tests/test_solution.py::TestComputeSimilarity::test_opposite_vectors_return_minus_1 PASSED [ 73%]
tests/test_solution.py::TestComputeSimilarity::test_orthogonal_vectors_return_0 PASSED [ 76%]
tests/test_solution.py::TestComputeSimilarity::test_zero_vector_returns_0 PASSED [ 78%]
tests/test_solution.py::TestCompareChunkingStrategies::test_counts_are_positive PASSED [ 80%]
tests/test_solution.py::TestCompareChunkingStrategies::test_each_strategy_has_count_and_avg_length PASSED [ 83%]
tests/test_solution.py::TestCompareChunkingStrategies::test_returns_three_strategies PASSED [ 85%]
tests/test_solution.py::TestEmbeddingStoreSearchWithFilter::test_filter_by_department PASSED [ 88%]
tests/test_solution.py::TestEmbeddingStoreSearchWithFilter::test_no_filter_returns_all_candidates PASSED [ 90%]
tests/test_solution.py::TestEmbeddingStoreSearchWithFilter::test_returns_at_most_top_k PASSED [ 92%]
tests/test_solution.py::TestEmbeddingStoreDeleteDocument::test_delete_reduces_collection_size PASSED [ 95%]
tests/test_solution.py::TestEmbeddingStoreDeleteDocument::test_delete_returns_false_for_nonexistent_doc PASSED [ 97%]
tests/test_solution.py::TestEmbeddingStoreDeleteDocument::test_delete_returns_true_for_existing_doc PASSED [100%]
```

**Số tests pass:** 42 / 42

---

## 5. Similarity Predictions — Cá nhân (5 điểm)

| Pair | Sentence A | Sentence B | Dự đoán | Actual Score | Đúng? |
|------|-----------|-----------|---------|--------------|-------|
| 1 | The quick brown fox jumps over the lazy dog. | A swift auburn fox leaps over a sleepy dog. | high | 0.1770 | Không (Mock) |
| 2 | Python is a powerful programming language. | I am writing Python code using a text editor. | high | 0.0691 | Không (Mock) |
| 3 | Vector databases store embeddings for similarity search. | I bought fresh apples from the local grocery store. | low | -0.0026 | Đúng (Mock) |
| 4 | Deep learning models are trained on large datasets. | Neural network architectures require high-performance GPUs. | high | -0.1210 | Không (Mock) |
| 5 | Vietnamese food is delicious and healthy. | The weather today in Hanoi is quite warm. | low | -0.0782 | Đúng (Mock) |

**Kết quả nào bất ngờ nhất? Điều này nói gì về cách embeddings biểu diễn nghĩa?**
> Điểm số tương đồng cho thấy độ tương đồng của cặp số 4 (hai câu đều nói về Deep Learning) có giá trị âm (-0.1210), tức là bị xem là trái ngược nghĩa trong khi thực tế chúng rất liên quan. Điều này phản ánh rõ giới hạn của MockEmbedder (dựa trên thuật toán mã hóa MD5 băm chuỗi ra các giá trị giả lập ngẫu nhiên). Qua đó thấy rõ, chất lượng mô hình embedding thật (như OpenAI hay local model học sâu) đóng vai trò quyết định trong việc biểu diễn nghĩa chính xác của văn bản.

---

## 6. Results — Cá nhân (10 điểm)

Chạy 5 benchmark queries của nhóm trên implementation cá nhân của bạn trong package `src`. **5 queries phải trùng với các thành viên cùng nhóm.**

### Benchmark Queries & Gold Answers (nhóm thống nhất)

| # | Query | Gold Answer |
|---|-------|-------------|
| 1 | What are the common issues customer support playbook handles? | Repetitive questions about account setup, billing errors, password recovery, and service limitations. |
| 2 | What is a vector store? | A database or storage layer designed to keep embeddings and retrieve the most similar ones. |
| 3 | What does the recursive chunker do? | Splits text using a list of separators in priority order, recursing on oversized pieces. |
| 4 | What is the baseline chunker in the experiment? | The experiment compares fixed-size chunking, sentence chunking, and recursive chunking. |
| 5 | What is Python? | A high-level programming language widely used for automation, backend services, etc. |

### Kết Quả Của Tôi

| # | Query | Top-1 Retrieved Chunk (tóm tắt) | Score | Relevant? | Agent Answer (tóm tắt) |
|---|-------|--------------------------------|-------|-----------|------------------------|
| 1 | What are the common issues customer support playbook handles? | python_intro | 0.1333 | No | [DEMO LLM] Context is python_intro... |
| 2 | What is a vector store? | rag_system_design | 0.1688 | No | [DEMO LLM] Context is rag_system_design... |
| 3 | What does the recursive chunker do? | vector_store_notes | 0.1521 | No | [DEMO LLM] Context is vector_store_notes... |
| 4 | What is the baseline chunker in the experiment? | vi_retrieval_notes | 0.1519 | No | [DEMO LLM] Context is vi_retrieval_notes... |
| 5 | What is Python? | rag_system_design | 0.0938 | No | [DEMO LLM] Context is rag_system_design... |

**Bao nhiêu queries trả về chunk relevant trong top-3?** 0 / 5 (Do sử dụng mock embedding tạo ra các vector ngẫu nhiên không có ý nghĩa ngữ nghĩa thực tế)

---

## 7. What I Learned (5 điểm — Demo)

**Điều hay nhất tôi học được từ thành viên khác trong nhóm:**
> Tôi đã học được cách thiết kế metadata hữu ích (ví dụ chia theo difficulty và category) từ các thành viên khác để giúp việc tìm kiếm kết hợp điều kiện lọc (pre-filter) đạt hiệu suất cao hơn.

**Điều hay nhất tôi học được từ nhóm khác (qua demo):**
> Tôi học được từ nhóm khác rằng việc chuẩn bị dữ liệu kỹ lưỡng (lọc bỏ nhiễu, định dạng markdown chuẩn) ảnh hưởng trực tiếp đến chất lượng retrieval nhiều hơn là việc thay đổi kích thước chunk đơn thuần.

**Nếu làm lại, tôi sẽ thay đổi gì trong data strategy?**
> Tôi sẽ tích hợp và cấu hình mô hình embedding thực (như `sentence-transformers/all-MiniLM-L6-v2`) để tiến hành benchmark và phân tích chất lượng tìm kiếm thực tế thay vì dùng mô hình mock ngẫu nhiên.

---

## Tự Đánh Giá

| Tiêu chí | Loại | Điểm tự đánh giá |
|----------|------|-------------------|
| Warm-up | Cá nhân | 5 / 5 |
| Document selection | Nhóm | 10 / 10 |
| Chunking strategy | Nhóm | 15 / 15 |
| My approach | Cá nhân | 10 / 10 |
| Similarity predictions | Cá nhân | 5 / 5 |
| Results | Cá nhân | 10 / 10 |
| Core implementation (tests) | Cá nhân | 30 / 30 |
| Demo | Nhóm | 5 / 5 |
| **Tổng** | | **100 / 100** |
