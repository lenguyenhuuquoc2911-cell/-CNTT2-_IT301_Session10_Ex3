# Phân tích lỗi: hoàn tác, làm lại trong trình soạn mô tả

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | `parts` | `undo_stack` | `redo_stack` |
|---|---|---|---|
| Khởi tạo `ed = DescriptionEditor()` | `[]` | `[]` | `[]` |
| `ed.write("Tai nghe")` | `['Tai nghe']` | `['Tai nghe']` | `[]` |
| `ed.write("không dây")` | `['Tai nghe', 'không dây']` | `['Tai nghe', 'không dây']` | `[]` |
| `ed.write("chống ồn")` | `['Tai nghe', 'không dây', 'chống ồn']` | `['Tai nghe', 'không dây', 'chống ồn']` | `[]` |
| `ed.undo()` (lần 1) | `['Tai nghe', 'không dây']` | `['Tai nghe', 'không dây']` | `['chống ồn']` |
| `ed.redo()` (lần 1) | `['Tai nghe', 'không dây', 'chống ồn']` | `['Tai nghe', 'không dây']` | `[]` |
| `ed.undo()` (lần 2) | `['Tai nghe', 'không dây']` | `['Tai nghe']` | `['không dây']` |
| `ed.write("pin 30 giờ")` | `['Tai nghe', 'không dây', 'pin 30 giờ']` | `['Tai nghe', 'pin 30 giờ']` | `['không dây']` |
| `ed.redo()` (lần 2) | `['Tai nghe', 'không dây', 'pin 30 giờ', 'không dây']` | `['Tai nghe', 'pin 30 giờ']` | `[]` |
| `ed.undo()` (vòng lặp lần 1/5) | `['Tai nghe', 'không dây', 'pin 30 giờ']` | `['Tai nghe']` | `['pin 30 giờ']` |
| `ed.undo()` (vòng lặp lần 2/5) | `['Tai nghe', 'không dây']` | `[]` | `['pin 30 giờ', 'Tai nghe']` |
| `ed.undo()` (vòng lặp lần 3/5) | **Lỗi `IndexError: pop from empty list`** tại dòng `part = self.undo_stack.pop()` | `[]` | `['pin 30 giờ', 'Tai nghe']` |

**Vì sao `undo_stack` rỗng dù mô tả (`parts`) vẫn còn hai cụm?**
- Trong phương thức `redo()` hiện tại, cụm từ được lấy ra từ `redo_stack` chỉ được thêm lại vào `self.parts` mà **quên không đẩy ngược trở lại `self.undo_stack`**.
- Sau 2 lần gọi `redo()` (một lần khôi phục `"chống ồn"`, một lần khôi phục `"không dây"`), danh sách `parts` có nhiều hơn `undo_stack` đúng 2 phần tử. Do đó, khi hoàn tác liên tiếp, `undo_stack` bị rút cạn sớm hơn `parts` 2 bước, dẫn đến lỗi `IndexError` khi `parts` vẫn còn `['Tai nghe', 'không dây']`.

## 2. Sửa redo; kiểm tra lại

**Sửa phương thức `redo`:**
```python
def redo(self):
    if self.redo_stack:
        part = self.redo_stack.pop()
        self.parts.append(part)
        self.undo_stack.append(part)