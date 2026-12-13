# Phân tích lỗi: hoàn tác, làm lại trong trình soạn mô tả

## 1. Chạy tay kịch bản (mã hiện tại)

Kịch bản chạy đến dòng gây lỗi (IndexError):

1. Khởi tạo ed = DescriptionEditor()
2. Vòng lặp write: "Tai nghe", "không dây", "chống ồn"
3. ed.undo() -> in "Hoàn tác: Tai nghe không dây"
4. ed.redo()
5. ed.undo() -> gây IndexError: pop from empty list tại part = self.undo_stack.pop()

| Thao tác | parts | undo_stack | redo_stack | Ghi chú |
| --- | --- | --- | --- | --- |
| Khởi tạo DescriptionEditor() | \[\] | \[\] | \[\] | Trạng thái rỗng ban đầu |
| write("Tai nghe") | \["Tai nghe"\] | \["Tai nghe"\] | \[\] | Thêm cụm 1 |
| write("không dây") | \["Tai nghe", "không dây"\] | \["Tai nghe", "không dây"\] | \[\] | Thêm cụm 2 |
| write("chống ồn") | \["Tai nghe", "không dây", "chống ồn"\] | \["Tai nghe", "không dây", "chống ồn"\] | \[\] | Thêm cụm 3 |
| undo() (lần 1) | \["Tai nghe", "không dây"\] | \["Tai nghe", "không dây"\] | \["chống ồn"\] | Gỡ "chống ồn", chuyển sang redo_stack |
| redo() (lần 1) | \["Tai nghe", "không dây", "chống ồn"\] | \["Tai nghe", "không dây"\] | \[\] | Lỗi: redo() thêm vào parts nhưng không push lại vào undo_stack |
| undo() (lần 2) | \["Tai nghe", "không dây"\] | \["Tai nghe"\] | \["chống ồn", "không dây"\] | Pop "không dây" khỏi undo_stack |
| (Tiếp theo) undo() (lần 3) | \["Tai nghe"\] | \[\] | \["chống ồn", "không dây", "không dây"\] | Pop "Tai nghe" khỏi undo_stack, undo_stack rỗng |
| (Tiếp theo) undo() (lần 4) | \["Tai nghe"\] | \[\] | \["chống ồn", "không dây", "không dây"\] | Lỗi IndexError: gọi self.undo_stack.pop() trên danh sách rỗng |

Vì sao undo_stack rỗng dù mô tả còn hai cụm (hoặc vẫn còn cụm trong parts)?

* Ở bước redo(), mã cũ chỉ self.parts.append(part) mà quên đẩy part trở lại undo_stack. Do đó số lần pop khỏi undo_stack nhiều hơn số lần push thực tế vào undo_stack sau khi làm lại. Khi undo() được gọi thêm một lần nữa (như trong kịch bản đầy đủ khi undo() chạy 5 lần), undo_stack cạn kiệt sớm hơn parts và gọi .pop() trên list rỗng gây IndexError.

## 2. Sửa redo; kiểm tra lại

Theo quy tắc ngăn xếp đôi: khi làm lại (redo), ta pop phần tử trên cùng của redo_stack, thêm lại vào parts, đồng thời push phần tử đó về undo_stack (tất nhiên chỉ thực hiện khi self.redo_stack không rỗng):

```
def redo(self):
    if self.redo_stack:
        part = self.redo_stack.pop()
        self.parts.append(part)
        self.undo_stack.append(part)
```

Kiểm tra lại bằng chuỗi thao tác "viết A, B; hoàn tác; làm lại; hoàn tác":

| Thao tác | parts | undo_stack | redo_stack | text() |
| --- | --- | --- | --- | --- |
| write("A") | \["A"\] | \["A"\] | \[\] | "A" |
| write("B") | \["A", "B"\] | \["A", "B"\] | \[\] | "A B" |
| undo() | \["A"\] | \["A"\] | \["B"\] | "A" |
| redo() | \["A", "B"\] | \["A", "B"\] | \[\] | "A B" |
| undo() | \["A"\] | \["A"\] | \["B"\] | "A" |

Kết quả cuối cùng là "A", đúng như kỳ vọng.

## 3. Viết mới rồi làm lại; sửa write

Với mã hiện tại (đã sửa redo), chạy tay chuỗi "viết A, B; hoàn tác; viết X; làm lại":

1. write("A") -> parts = \["A"\], undo_stack = \["A"\], redo_stack = \[\]
2. write("B") -> parts = \["A", "B"\], undo_stack = \["A", "B"\], redo_stack = \[\]
3. undo() -> parts = \["A"\], undo_stack = \["A"\], redo_stack = \["B"\]
4. write("X") -> parts = \["A", "X"\], undo_stack = \["A", "X"\], redo_stack = \["B"\] (vì write không xóa redo_stack)
5. redo() -> pop "B" từ redo_stack, đẩy vào parts và undo_stack -> parts = \["A", "X", "B"\], undo_stack = \["A", "X", "B"\], redo_stack = \[\].

Kết quả sai thế nào? Thay vì giữ nguyên "A X" (do không còn thao tác nào để làm lại sau khi viết cụm mới "X"), cụm "B" đã bị hoàn tác trước đó lại hiện lại sau cụm mới "X", tạo thành "A X B". Trong nghiệp vụ mô tả sản phẩm Tiki, điều này khiến nội dung/thông số cũ đã bị loại bỏ chui lại vào mô tả mới.

Sửa write: Khi người bán viết cụm mới, nhánh lịch sử làm lại cũ không còn hợp lệ nên cần xóa sạch self.redo_stack:

```
def write(self, part):
    self.parts.append(part)
    self.undo_stack.append(part)
    self.redo_stack.clear()
```

## 4. Sửa undo; vì sao không bao try/except

Sửa undo: Chỉ thực hiện hoàn tác khi self.undo_stack (và self.parts) còn phần tử:

```
def undo(self):
    if self.undo_stack:
        part = self.undo_stack.pop()
        self.parts.pop()
        self.redo_stack.append(part)
```

Vì sao không nên dùng try/except bao quanh toàn bộ hàm?

* Kiểm soát luồng bình thường bằng ngoại lệ là phản mẫu (anti-pattern): Hết lịch sử hoàn tác là trạng thái nghiệp vụ bình thường, không phải lỗi bất thường. Dùng if self.undo_stack: rõ ràng, tường minh và nhanh hơn.
* Che giấu lỗi thật sự (bug masking): Nếu bao try/except IndexError: (hoặc except Exception:) quanh toàn bộ thân hàm undo(), bất kỳ lỗi IndexError nào khác phát sinh bên trong (ví dụ lỗi logic do self.parts và self.undo_stack lệch nhau hoặc lỗi ở câu lệnh sau) cũng bị nuốt mất mà không cảnh báo gì, khiến việc gỡ lỗi rất khó khăn.

## 5. Big-O

Gọi $n$ là số cụm từ hiện có (hoặc tổng số cụm từ đã thao tác trong phiên soạn):

| Phương thức | Thời gian (Time Complexity) | Không gian phụ trợ (Auxiliary Space) | Giải thích |
| --- | --- | --- | --- |
| write(part) | $O(1)$ (amortized) | $O(1)$ (amortized) | append vào cuối list (parts, undo_stack) và clear() redo_stack mất thời gian hằng số (trừ khi list cấp phát lại vùng nhớ theo kiểu amortized $O(1)$). |
| undo() | $O(1)$ | $O(1)$ | pop() và append() trên đỉnh ngăn xếp (cuối list Python) đều là thao tác $O(1)$. |
| redo() | $O(1)$ | $O(1)$ | pop() từ redo_stack và append() vào parts, undo_stack đều là $O(1)$. |
| text() | $O(n)$ | $O(n)$ | " ".join(self.parts) duyệt qua toàn bộ $n$ cụm từ và cấp phát chuỗi kết quả có độ dài tỉ lệ với tổng độ dài các cụm. |

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
| --- | --- | --- |
| 1\. Hoàn tác khi chưa viết: tạo trình soạn mới -> gọi undo() 3 lần -> text() | "" (chuỗi rỗng, không báo lỗi) | Đúng ("", không lỗi) |
| 2\. Làm lại khi chưa hoàn tác: write("A"), write("B") -> gọi redo() 2 lần -> text() | "A B" (giữ nguyên, không báo lỗi) | Đúng ("A B", không lỗi) |
| 3\. Hoàn tác hết rồi làm lại hết: write("A"), write("B") -> undo() 2 lần -> redo() 2 lần -> text() | "A B" | Đúng ("A B") |
| 4\. Viết mới xen giữa: write("A"), write("B"), write("C") -> undo() 2 lần -> write("X") -> redo() -> text() | "A X" (cụm "B", "C" không quay lại) | Đúng ("A X") |

## 7. Vì sao hai ngăn xếp phù hợp với hoàn tác, làm lại hơn là một hàng đợi?

* Thao tác nào được gỡ trước? Thao tác mới nhất / gần nhất (Last-In, First-Out — LIFO) phải được hoàn tác trước. Khi người bán viết "Tai nghe", rồi "không dây", rồi "chống ồn", bấm Hoàn tác phải gỡ "chống ồn" trước, rồi mới tới "không dây". Ngăn xếp (stack) tự nhiên đáp ứng cơ chế LIFO này.
* Vì sao một hàng đợi (FIFO — First-In, First-Out) không phù hợp? Hàng đợi lấy phần tử vào trước ra trước, nên nếu dùng hàng đợi cho hoàn tác sẽ gỡ nhầm cụm đầu tiên ("Tai nghe") thay vì cụm vừa viết gần nhất ("chống ồn"). Ngoài ra, ta cần hai ngăn xếp (undo_stack và redo_stack) để khi hoàn tác một cụm, cụm đó được chuyển sang ngăn xếp làm lại theo đúng thứ tự ngược lại; nếu người dùng bấm Làm lại, cụm vừa bị gỡ gần nhất (đỉnh redo_stack) sẽ được khôi phục trước.
