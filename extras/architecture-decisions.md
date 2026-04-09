# Architecture Decision Records — parse_attachment node

> Ghi chép các quyết định thiết kế trong quá trình xây dựng file parser

---

## ADR-1: Chọn SOLID architecture thay vì monolithic function

**Bối cảnh:** Ban đầu định viết 1 hàm `parse_attachment()` duy nhất xử lý tất cả: check mime → đọc PDF → OCR ảnh → trả kết quả. Đơn giản nhưng sẽ rất khó mở rộng nếu sau này thêm DOCX, XLSX.

**Quyết định:** Tách thành architecture SOLID:
- `BaseParser` (interface) → `PdfPlumberParser`, `PdfVisionParser`, `ImageParser` (concrete)
- `ParserFactory` → chọn parser dựa trên mime_type
- `VisionClient` (interface) → `OpenAIVisionClient` (concrete) — swap provider dễ

**Lý do:**
- **Open/Closed Principle:** Thêm parser mới (DOCX) chỉ cần tạo class mới + thêm 1 branch trong Factory. Không sửa parser cũ.
- **Dependency Inversion:** `PdfVisionParser` và `ImageParser` phụ thuộc `VisionClient` interface, không phụ thuộc OpenAI SDK trực tiếp → đổi sang Gemini Vision chỉ cần viết `GeminiVisionClient`.
- **Testability:** Mock `VisionClient` dễ dàng, test từng parser độc lập.

**Trade-off:** Code dài hơn (~450 dòng vs ~150 dòng monolithic). Nhưng đổi lại test coverage cao và mở rộng không đau.

---

## ADR-2: Chain of Responsibility cho PDF fallback

**Bối cảnh:** PDF có 2 loại:
1. **PDF chuẩn (text-based):** Word/Excel export → pdfplumber đọc được text trực tiếp
2. **PDF scan:** Ảnh chụp/scan → pdfplumber chỉ thấy trang trống, cần Vision LLM

**Quyết định:** `PdfPlumberParser` giữ reference đến `PdfVisionParser` (fallback). Nếu pdfplumber extract text rỗng → tự động delegate sang fallback.

```python
class PdfPlumberParser(BaseParser):
    def __init__(self, fallback: BaseParser):
        self._fallback = fallback

    def parse(self, file, mime_type):
        result = self._extract(file, pdfplumber)
        if result is None:  # PDF scan → no text
            return self._fallback.parse(file, mime_type)
        return result
```

**Lý do:**
- Transparent cho caller — gọi `parser.parse()` 1 lần, fallback tự xảy ra
- Phụ huynh không cần biết file PDF gốc là scan hay text-based
- Phù hợp Failure Mode #2 trong SPEC: "Lỗi xử lý tệp đính kèm"

---

## ADR-3: Chọn GPT-4o-mini Vision thay vì Tesseract OCR

**Bối cảnh:** Hai lựa chọn cho OCR:
- **Tesseract (pytesseract):** Miễn phí, chạy local, nhưng cần cài binary riêng + config PATH trên Windows
- **GPT-4o-mini Vision:** Trả tiền ($0.005/req), gọi API, nhưng chất lượng OCR tiếng Việt tốt hơn nhiều

**Quá trình thử nghiệm:**
1. Thử cài Tesseract trên Windows — mất ~1 tiếng config PATH, binary version
2. Chạy thử với ảnh thông báo tiếng Việt — kết quả sai nhiều dấu (ă→a, ơ→o, ê→e)
3. Chuyển sang GPT-4o-mini Vision — kết quả chính xác hơn đáng kể, đặc biệt với bảng biểu

**Quyết định:** Dùng GPT-4o-mini Vision làm primary OCR. Tesseract bị loại.

**Trade-off:**
- Chi phí: ~$0.005/request (chấp nhận được theo SPEC Feasibility)
- Phụ thuộc network: cần internet → nếu offline thì OCR fail (nhưng đây là SaaS product, assume luôn có mạng)

---

## ADR-4: Error code chuẩn hóa thay vì exception

**Bối cảnh:** Khi file lỗi (hỏng, sai format, mật khẩu), có 2 cách xử lý:
- Raise exception → caller phải try/catch
- Trả error code trong response → caller check `status == "error"`

**Quyết định:** Dùng `ParseResult` dataclass với `status: "success" | "error"` + `ErrorCode` enum (5 mã). Không raise exception ra ngoài.

**Lý do:**
- LangGraph node trả về dict update state — exception sẽ crash cả graph
- Error code giúp downstream node (prioritizer, summarizer) biết nguyên nhân cụ thể và xử lý phù hợp
- UI có thể hiển thị message tiếng Việt thân thiện với phụ huynh thay vì stack trace

---

## ADR-5: `extracted_text` là key chính cho downstream

**Bối cảnh (phát hiện muộn — integration bug):**
- `parse_attachment_node` ban đầu trả `"attachment_text"` 
- `extract_text_from_state()` trong prioritizer đọc `"extracted_text"`
- `notification_text()` trong summarizer cũng không đọc `"attachment_text"`
- → File content bị extract thành công nhưng downstream bỏ mất!

**Quyết định:** `parse_attachment_node` trả cả 2 key:
- `"extracted_text"` — key chính, được prioritizer + summarizer đọc
- `"attachment_text"` — alias, để hiển thị trên UI / audit

**Bài học:** Cần spec rõ output key mapping giữa các node ngay từ đầu. Integration test > unit test cho pipeline.
