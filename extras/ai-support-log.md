# AI Support Log — Quá trình sử dụng AI trong Hackathon

> Ghi chép trung thực cách sử dụng AI assistant (Google Antigravity / Claude) trong suốt quá trình phát triển.

---

## Tổng quan

| Session | Mục đích | AI Tool | Kết quả |
|---------|----------|---------|---------|
| 1 | Thiết kế kiến trúc file_parser.py | Antigravity | ✅ Scaffold SOLID architecture, tiết kiệm ~2h |
| 2 | Viết unit test | Antigravity | ✅ 552 dòng test, 30+ test cases |
| 3 | Debug integration bugs (Day 6) | Antigravity | ✅ Fix 5 bugs trong ~35 phút |
| 4 | Viết spec tài liệu | Antigravity | ✅ parse_attachment.md với schema + error codes |

---

## Session 1: Thiết kế kiến trúc

**Prompt gốc (ý chính):** "Implement parse_attachment node for LangGraph notification system. Handle PDF and image attachments with graceful fallbacks."

**AI đề xuất:**
- BaseParser interface → PdfPlumberParser, PdfVisionParser, ImageParser
- ParserFactory pattern (Open/Closed)
- Chain of Responsibility: pdfplumber → fallback Vision LLM
- ParseResult dataclass với factory methods (success/fail)
- ErrorCode enum chuẩn hóa

**Đánh giá:**
- ✅ Kiến trúc phù hợp, dễ test, dễ mở rộng
- ✅ Prompt tiếng Việt cho Vision LLM (trích xuất nội dung + giữ nguyên bảng biểu Markdown)
- ⚠️ Ban đầu suggest pytesseract → mất 1h thử trước khi chuyển sang Vision LLM
- ⚠️ Suggest thêm abstract class `VisionProvider` khi chỉ có 1 implementation → scope creep

**Điều mình thay đổi so với AI suggestion:**
- Bỏ pytesseract, chuyển hoàn toàn sang GPT-4o-mini Vision
- Giữ `VisionClient` interface nhưng không tạo thêm abstract layer không cần thiết
- Thêm `_table_to_markdown()` helper để convert bảng biểu — AI không suggest cái này

---

## Session 2: Viết unit test

**Prompt gốc:** "Write comprehensive unit tests for file_parser.py covering happy path, failure path, fallback, and edge cases."

**AI tạo được:**
- 9 test classes, 30+ test cases
- FakeVisionClient / FakeVisionClientEmpty / FakeVisionClientError (mock objects)
- Cover: ParseResult dataclass, helpers, ImageParser, PdfVisionParser, PdfPlumberParser, ParserFactory, public API, LangGraph node adapter, ErrorCode enum

**Đánh giá:**
- ✅ Coverage rất tốt, nhiều edge case mình không nghĩ ra (PDF encrypted nhưng empty password works, pdfplumber chưa cài → fallback)
- ✅ Mock pattern sạch — dùng `patch.dict("sys.modules")` để mock pdfplumber import
- ⚠️ Một số test case quá chi tiết cho hackathon scope (test frozen dataclass, test default vision client) — nhưng không hại gì

---

## Session 3: Debug integration (Day 6)

**Các lỗi AI giúp fix:**

### Bug: `is_encrypted` AttributeError
- **Mình report:** Error message `'PDFDocument' object has no attribute 'is_encrypted'`
- **AI phân tích:** pdfminer đổi API giữa các version, suggest `hasattr()` check
- **Đánh giá:** ✅ Chính xác, fix ngay lần đầu

### Bug: Key mismatch `attachment_text` vs `extracted_text`
- **Mình report:** File upload không tóm tắt được nội dung
- **AI trace:** Đọc 3 file (file_parser → prioritizer rules → summarizer io_utils) → phát hiện key mismatch
- **Đánh giá:** ✅ Impressive — AI trace được cross-file dependency mà mình sẽ mất lâu hơn

### Bug: Mock placeholder
- **Mình report:** Summary hiển thị "1234 (Parsed attachment text)"
- **AI phát hiện:** graph_runner.py nối chuỗi cứng thay vì gọi parser thật
- **Đánh giá:** ✅ Fix hợp lý — gọi parse_attachment() thật kể cả trong mock mode

---

## Session 4: Viết tài liệu + report

**AI giúp:**
- Viết `docs/parse_attachment.md` (input schema, return type, error codes, dependencies)
- Viết `reflection.md` dựa trên git history + conversation context
- Hoàn thiện `prototype-readme.md` (mô tả, tools, kiến trúc, pipeline diagram)

**Đánh giá:**
- ✅ Tiết kiệm thời gian viết doc đáng kể
- ⚠️ Phải review lại reflection để đảm bảo đúng sự thật, không phóng đại

---

## AI sai / mislead ở đâu?

| # | Tình huống | AI suggest | Thực tế |
|---|-----------|------------|---------|
| 1 | OCR engine | pytesseract (Tesseract) | Mất 1h cài đặt trên Windows, OCR tiếng Việt kém → chuyển sang Vision LLM |
| 2 | Architecture depth | Thêm abstract VisionProvider layer | Chỉ có 1 implementation (OpenAI) → over-engineering cho hackathon |
| 3 | Scope | Suggest thêm DOCX parser, retry mechanism | Hackathon chỉ cần PDF + ảnh, không cần phức tạp thêm |

**Kết luận:** AI mạnh ở scaffold nhanh, trace cross-file bugs, và viết test. Yếu ở việc cân scope — không biết deadline hackathon nên hay suggest thêm feature/layer không cần thiết. Mình cần làm "scope filter" khi nhận suggestion từ AI.
