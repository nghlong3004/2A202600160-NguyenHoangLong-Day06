# Bug Log — Integration Bugs phát hiện và sửa trong Hackathon Day 6

> Ghi chép các bug quan trọng đã phát hiện khi tích hợp các node với nhau và với UI.

---

## Bug #1: NameError `parse_attachment_node` tại graph.py:97

**Triệu chứng:**
```
File "graph.py", line 97, in <module>
    workflow.add_node("parse_attachment", parse_attachment_node)
                                          ^^^^^^^^^^^^^^^^^^^^^
NameError: name 'parse_attachment_node' is not defined
```

**Nguyên nhân gốc:** Line 19 import với alias:
```python
from nodes.file_parser import parse_attachment_node as parse_attachment
```
Nhưng line 97 vẫn dùng tên cũ `parse_attachment_node` — tên này không tồn tại trong scope.

**Fix:** Đổi thành `parse_attachment` (alias đã import).

**Thời gian debug:** ~2 phút. Lỗi rõ ràng từ traceback.

---

## Bug #2: File upload không đọc bytes thực

**Triệu chứng:** Upload file PDF qua Teacher Portal → AI xử lý xong nhưng summary không chứa nội dung file.

**Nguyên nhân gốc:** `app.py` chỉ lưu metadata file, không đọc bytes:
```python
# ❌ Chỉ lưu metadata
attachment_list.append({
    "name": uploaded_file.name,
    "type": uploaded_file.type,
    "size": uploaded_file.size
})
```
Nhưng `parse_attachment_node` cần:
```python
# ✅ Cần bytes thực
attachment.get("file", b"")      # bytes
attachment.get("mime_type", "")   # key khác "type"
```

**Fix 2 vấn đề cùng lúc:**
1. Gọi `uploaded_file.read()` để lấy bytes thực
2. Đổi key `"type"` → `"mime_type"`, thêm key `"file"` chứa bytes
3. Đổi từ `"attachments"` (list) sang `"attachment"` (dict đơn) theo spec

**Thời gian debug:** ~10 phút. Trace từ UI → graph_runner → parse_attachment_node.

---

## Bug #3: Key mismatch `attachment_text` vs `extracted_text`

**Triệu chứng:** File PDF được parse thành công (log ghi `status=success`, `len=1234`), nhưng:
- Prioritizer chỉ dùng `teacher_note` để classify → kết quả không phản ánh nội dung file
- Summarizer tóm tắt không chứa nội dung file

**Nguyên nhân gốc:**
- `parse_attachment_node` trả key `"attachment_text"` 
- `extract_text_from_state()` (prioritizer) đọc key `"extracted_text"` → không match!
- `notification_text()` (summarizer) đọc `notification.title/content` + state keys cố định → không có `"attachment_text"`

**Root cause sâu hơn:** Mỗi người code node riêng, không có spec chung về output key mapping. Node A output key X, node B đọc key Y → silent data loss.

**Fix:** `parse_attachment_node` trả thêm `"extracted_text"` (key chính cho downstream). Thêm field vào `AgentState` TypedDict.

**Thời gian debug:** ~15 phút. Phải trace 3 file: file_parser.py → prioritizer rules.py → summarization io_utils.py.

---

## Bug #4: Mock path hiển thị placeholder thay vì nội dung thật

**Triệu chứng:** Summary hiển thị: `"1234 (Parsed attachment text)"` — `"1234"` là title giáo viên nhập, phần sau là chuỗi cứng.

**Nguyên nhân gốc:** `graph_runner.py` mock path chỉ nối placeholder:
```python
# ❌ Không đọc file thật
text += " (Parsed attachment text)"
```

**Fix:** Thay bằng gọi `parse_attachment()` thật:
```python
from nodes.file_parser import parse_attachment
parse_result = parse_attachment(file=att.get("file", b""), ...)
extracted = parse_result.get("content", "")
text = teacher_note + "\n" + extracted
```

**Thời gian debug:** ~3 phút. Lỗi hiển thị trên UI rất rõ ràng.

---

## Bug #5: `PDFDocument.is_encrypted` AttributeError

**Triệu chứng:**
```
⚠️ Không đọc được nội dung từ 579_.pdf: Tệp bị hỏng hoặc không thể mở được.
Chi tiết: 'PDFDocument' object has no attribute 'is_encrypted'
```

**Nguyên nhân gốc:** `pdfminer` (backend của pdfplumber) thay đổi API giữa các version:
- pdfminer < 20201018: `pdf.doc.is_encrypted` (bool)
- pdfminer ≥ 20201018: `pdf.doc.encryption` (None nếu không mã hóa)

Phiên bản cài trong project dùng API mới nhưng code check API cũ.

**Fix:** Version-safe check:
```python
if hasattr(doc, "is_encrypted"):
    is_encrypted = bool(doc.is_encrypted)
else:
    is_encrypted = doc.encryption is not None
```

**Thời gian debug:** ~5 phút. Error message rõ ràng, search nhanh thấy pdfminer changelog.

---

## Tổng kết

| Bug | Loại | Thời gian fix | Bài học |
|-----|------|--------------|---------|
| #1 NameError | Import/scope | 2 phút | Review import khi rename/alias |
| #2 File upload | Data flow | 10 phút | Đọc spec input của node trước khi truyền data |
| #3 Key mismatch | Integration | 15 phút | **Cần spec output key mapping giữa các node** |
| #4 Mock placeholder | UI logic | 3 phút | Mock nên gọi function thật nếu có thể |
| #5 API compat | Dependency | 5 phút | Pin version + defensive coding với hasattr() |

**Tổng thời gian debug:** ~35 phút

**Insight quan trọng:** Bug #3 (key mismatch) là bug nguy hiểm nhất — silent data loss, không có error message, chỉ phát hiện khi output AI "nhẹ hơn mong đợi". Nếu không trace toàn bộ pipeline sẽ không bao giờ thấy.
