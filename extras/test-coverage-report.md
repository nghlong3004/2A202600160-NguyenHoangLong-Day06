# Test Coverage Report — parse_attachment node

> Tóm tắt test coverage và kết quả chạy test cho `nodes/file_parser.py`

---

## Tổng quan

| Metric | Giá trị |
|--------|---------|
| Test file | `tests/test_file_parser.py` |
| Số dòng test | 552 |
| Số test class | 9 |
| Số test case | 33 |
| Test framework | pytest |

---

## Chi tiết từng test class

### 1. TestParseResult (6 tests)
Data model — ParseResult dataclass và factory methods.

| Test | Mô tả | Kịch bản |
|------|--------|----------|
| `test_success_factory` | Factory method tạo success result | Happy path |
| `test_fail_factory` | Factory method tạo error result | Error path |
| `test_fail_defaults` | Default values khi không truyền file_type/parser_used | Edge case |
| `test_to_dict_success` | Serialize thành dict (success) | Serialization |
| `test_to_dict_error` | Serialize thành dict (error) | Serialization |
| `test_frozen` | Dataclass frozen — không thể mutate | Immutability |

### 2. TestHelpers (4 tests)
Helper functions: `_is_pdf`, `_is_image`, `_table_to_markdown`.

| Test | Mô tả | Kịch bản |
|------|--------|----------|
| `test_is_pdf` | Nhận diện MIME type PDF | Happy + negative |
| `test_is_image` | Nhận diện MIME type ảnh (png, jpeg, webp) | Happy + negative |
| `test_table_to_markdown` | Convert bảng → Markdown table | Happy path |
| `test_table_to_markdown_none_cells` | Cells chứa None → xử lý thành chuỗi rỗng | Edge case |

### 3. TestImageParser (3 tests)
Parser cho file ảnh (JPEG, PNG).

| Test | Mô tả | Kịch bản |
|------|--------|----------|
| `test_happy_path` | Ảnh → base64 → Vision LLM → text thành công | Happy path |
| `test_vision_returns_empty` | Vision LLM trả về chuỗi rỗng | Low-confidence |
| `test_vision_raises_exception` | Vision LLM timeout/API error | Failure path |

### 4. TestPdfVisionParser (5 tests)
Fallback parser: PDF scan → render thành ảnh → Vision LLM.

| Test | Mô tả | Kịch bản |
|------|--------|----------|
| `test_happy_path` | PDF scan → render → Vision OK | Happy path |
| `test_vision_empty_response` | Vision trả rỗng sau render | Low-confidence |
| `test_vision_api_error` | Vision LLM lỗi sau render | Failure path |
| `test_no_pages_rendered` | PDF có 0 trang → NO_CONTENT_FOUND | Edge case |
| `test_pymupdf_not_installed` | PyMuPDF chưa cài → FILE_CORRUPTED | Dependency missing |

### 5. TestPdfPlumberParser (7 tests)
Primary parser cho PDF chuẩn.

| Test | Mô tả | Kịch bản |
|------|--------|----------|
| `test_happy_path_with_text` | PDF chuẩn có text → extract thành công | Happy path |
| `test_pdf_no_text_fallback` | PDF scan (no text) → delegate sang fallback | Fallback chain |
| `test_password_protected_pdf` | PDF có mật khẩu → PDF_PASSWORD_PROTECTED | Failure path |
| `test_encrypted_but_no_password_needed` | PDF encrypted nhưng empty password OK | Edge case |
| `test_pdfplumber_not_installed` | pdfplumber chưa cài → fallback | Dependency missing |
| `test_corrupted_pdf_exception` | PDF hỏng → FILE_CORRUPTED | Failure path |
| `test_pdf_with_tables` | PDF có bảng biểu → trích xuất Markdown | Happy path + table |

### 6. TestParserFactory (5 tests)
Factory tạo parser dựa trên MIME type.

| Test | Mô tả | Kịch bản |
|------|--------|----------|
| `test_pdf_returns_pdfplumber_parser` | PDF → PdfPlumberParser | Routing |
| `test_image_returns_image_parser` | Image (4 loại MIME) → ImageParser | Routing |
| `test_unsupported_raises_valueerror` | MIME không hỗ trợ → ValueError | Error path |
| `test_default_vision_client` | Không truyền client → tạo OpenAIVisionClient | Default behavior |
| `test_custom_vision_client` | Truyền custom client → dùng đúng cái đó | DI |

### 7. TestParseAttachment (4 tests)
Public API — entry point chính.

| Test | Mô tả | Kịch bản |
|------|--------|----------|
| `test_empty_file` | File rỗng (0 bytes) → FILE_CORRUPTED | Edge case |
| `test_unsupported_mime` | MIME zip → UNSUPPORTED_FILE_TYPE | Error path |
| `test_returns_dict` | Kết quả là dict (không phải ParseResult) | Contract |
| `test_delegates_to_parser` | Mock factory → verify delegation flow | Integration |

### 8. TestParseAttachmentNode (5 tests)
LangGraph node adapter.

| Test | Mô tả | Kịch bản |
|------|--------|----------|
| `test_no_attachment_in_state` | State rỗng → error | Edge case |
| `test_empty_attachment` | Attachment = None → error | Edge case |
| `test_with_valid_attachment` | Attachment hợp lệ → extract thành công | Happy path |
| `test_attachment_missing_fields` | Attachment thiếu file bytes | Edge case |
| `test_output_keys` | Output đúng 2 keys | Contract |

### 9. TestErrorCode (2 tests)
Error code enum validation.

| Test | Mô tả | Kịch bản |
|------|--------|----------|
| `test_all_codes_defined` | Đủ 5 mã lỗi theo spec | Completeness |
| `test_string_value` | ErrorCode kế thừa str → so sánh trực tiếp | Type check |

---

## Mapping theo User Story 4 Paths

| Path | Test coverage |
|------|--------------|
| **Happy** | PDF chuẩn + ảnh → extract thành công (7 tests) |
| **Low-confidence** | Vision LLM trả rỗng, PDF scan fallback (4 tests) |
| **Failure** | File hỏng, mật khẩu, MIME không hỗ trợ, Vision timeout (8 tests) |
| **Correction** | *(Nằm ở feedback node, không thuộc scope file_parser)* |
