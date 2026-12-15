# Phân tích lỗi: tính năng "Phát ngay"

## 1. Vì sao số bài thành 5 sau lần gọi đầu? Thiếu dòng lệnh nào?

Dòng `playlist.add_first(code)` làm `size` tăng thêm 1 (trong `add_first` có `self.size += 1`), nên từ 4 bài thành 5 bài.

Khi gỡ node `ZM003` ở giữa bằng `prev.next = prev.next.next`, mã cũ thiếu dòng `playlist.size -= 1` để giảm `size` đi 1 trước khi gọi `add_first`, nên số bài bị tăng dư lên 5.

## 2. Lần gọi thứ hai: tail trỏ tới node nào sau khi gỡ? Lệnh cần thêm

Ở lần gọi thứ hai (`ZM004` đang đứng cuối), sau khi gỡ `ZM004` ra bằng `prev.next = prev.next.next` (lúc đó `prev` là `ZM002`), `playlist.tail` vẫn trỏ tới node `ZM004` cũ vừa bị tách ra khỏi danh sách chứ không lùi về `ZM002`.

Lệnh cần thêm ngay khi gỡ node: kiểm tra nếu node bị gỡ là `playlist.tail` thì cập nhật `playlist.tail = prev`:

```python
if target is playlist.tail:
    playlist.tail = prev
```

## 3. Lần gọi thứ ba: vì sao có hai bài ZM004?

Vòng `while prev.next is not None:` bắt đầu từ `prev = playlist.head` và chỉ so sánh `prev.next.value`, nên không bao giờ xét tới chính node `head`.

Khi `ZM004` đang ở đầu danh sách, vòng lặp đi hết phần sau mà không tìm thấy `ZM004` để gỡ. Sau đó mã cũ vẫn chạy `playlist.add_first("ZM004")` nên chèn thêm một node `ZM004` nữa lên đầu, thành ra có hai bài `ZM004`.

## 4. Lần gọi với ZM999: vì sao bài vẫn được thêm và hàm trả True?

Khi tìm `ZM999`, vòng `while` duyệt đến node cuối cùng (`prev.next is None`) rồi tự thoát mà không gặp `break`.

Do mã cũ không phân biệt trường hợp tìm thấy hay không tìm thấy (không `return True` trong nhánh `if` và không `return False` khi hết vòng lặp), sau khi thoát `while` nó vẫn chạy tiếp `playlist.add_first("ZM999")` rồi `return True`.

## 5. Vì sao ZM005 không xuất hiện?

Vì ở lần gọi thứ hai, `playlist.tail` bị bỏ quên nên vẫn trỏ tới node `ZM004` cũ đã tách khỏi danh sách chính.

Khi gọi `playlist.add_last("ZM005")`, hàm `add_last` gắn `ZM005` vào `self.tail.next` (tức nối sau node `ZM004` đã bị tách rời đó). Vì vậy khi duyệt từ `head` để in danh sách, đường đi kết thúc ở `ZM002 -> None` và không đi tới được `ZM005`.

## 6. Vì sao danh sách rỗng báo AttributeError?

Trên danh sách rỗng, `playlist.head` bằng `None`, nên `prev = playlist.head` cũng là `None`.
Ngay dòng tiếp theo `while prev.next is not None:` truy cập thuộc tính `.next` của `None`, nên Python báo `AttributeError: 'NoneType' object has no attribute 'next'`.

## 7. Các trường hợp play_now phải kiểm tra và giá trị trả về

| Trường hợp | Việc cần làm | Trả về |
|---|---|---|
| Danh sách rỗng | Kiểm tra `playlist.head is None`, dừng ngay không duyệt | False |
| Bài đã ở đầu | Kiểm tra `playlist.head.value == code`, không làm gì thêm | True |
| Bài ở giữa | Nối `prev.next = target.next`, giảm `size` đi 1, gọi `playlist.add_first(code)` | True |
| Bài ở cuối | Nối `prev.next = None`, cập nhật `playlist.tail = prev`, giảm `size` đi 1, gọi `playlist.add_first(code)` | True |
| Không có bài | Duyệt hết danh sách không thấy, giữ nguyên danh sách | False |

## 8. Big-O thời gian của play_now và lý do

Big-O thời gian của `play_now` là O(n), với n là số bài trong danh sách phát.

Phần quyết định chi phí là vòng lặp `while` duyệt tuần tự từ `head` để tìm bài có mã `code` (trường hợp xấu nhất bài ở cuối hoặc không có trong danh sách phải duyệt qua hết n node). Các bước còn lại như nối lại con trỏ, cập nhật `tail`, giảm `size` và gọi `add_first` đều tốn O(1).
