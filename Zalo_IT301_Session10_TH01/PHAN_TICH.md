# Phân tích và thiết kế: soạn tin Zalo

## 1. Input / Output

Chương trình bắt đầu với tin nhắn **Chào anh Hùng**. Mỗi lần gõ hoặc xóa đều được ghi lại để có thể hoàn tác.

| Chức năng | Dữ liệu nhập | Kết quả khi bình thường | Trường hợp biên / báo lỗi |
|---|---|---|---|
| 1. Xem tin nhắn | Chọn `1` | `Tin nhắn: Chào anh Hùng` (hoặc nội dung hiện tại) | Không có từ nào thì `Tin nhắn: (trống)` |
| 2. Gõ một từ | Chọn `2`, nhập từ | Thêm vào cuối, in `Tin nhắn: ...` | Từ rỗng, có khoảng trắng bên trong, dài hơn 20 ký tự: `Lỗi: Mỗi lần gõ một từ, 1 đến 20 ký tự` |
| 3. Xóa từ cuối | Chọn `3` | `Đã xóa "Hùng". Tin nhắn: Chào anh` | Không còn từ nào: `Lỗi: Tin nhắn đang trống` |
| 4. Hoàn tác | Chọn `4` | `Đã hoàn tác (gõ "Lan"). Tin nhắn: Chào anh` | Hết thao tác: `Lỗi: Không có thao tác để hoàn tác` |
| 5. Làm lại | Chọn `5` | `Đã làm lại (xóa "Hùng"). Tin nhắn: Chào anh` | Hết thao tác hoặc đã gõ/xóa mới: `Lỗi: Không có thao tác để làm lại` |
| 6. Thoát | Chọn `6` | `Đã lưu bản nháp. Tạm biệt!` | Kết thúc vòng lặp |
| Chọn menu sai | Ví dụ `x`, `7`, rỗng | Không thực hiện thao tác | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

**Các bẫy cần lưu ý:**
- Hoàn tác lần **xóa**: phải **thêm lại** từ vừa xóa, không phải xóa tiếp.
- Sau khi hoàn tác rồi gõ/xóa mới: phải làm rỗng ngăn xếp làm lại; không được làm lại thao tác thuộc lịch sử cũ.
- Hoàn tác đến khi hết từ: `text()` trả `(trống)`; hoàn tác thêm phải báo lỗi mà chương trình vẫn chạy.
- `peek()` chỉ xem đỉnh, không xóa phần tử và không làm thay đổi `size()`.
- `push`, `pop`, `peek` trên ngăn xếp phải xử lý trường hợp rỗng. `pop`, `peek` khi rỗng báo `IndexError("ngăn xếp rỗng")`.

## 2. Luồng chương trình

1. Khởi tạo `Draft`, thêm lần lượt ba từ `Chào`, `anh`, `Hùng`. Mỗi lần gõ lưu thao tác `(gõ, từ)` vào `undo_stack`.
2. Hiện menu và đọc lựa chọn.
3. Nếu chọn `1` thì hiện tin nhắn hiện tại.
4. Nếu chọn `2` thì đọc từ, bỏ dấu cách hai đầu, kiểm tra độ dài và không có khoảng trắng giữa từ. Nếu hợp lệ, thêm từ vào `words`, đẩy `(gõ, từ)` lên `undo_stack`, xóa lịch sử `redo_stack`.
5. Nếu chọn `3` thì xóa từ cuối trong `words`, đẩy `(xóa, từ)` vào `undo_stack`, xóa lịch sử làm lại.
6. Nếu chọn `4` thì lấy thao tác ở đỉnh `undo_stack`: nếu là `gõ` thì bỏ từ cuối, nếu là `xóa` thì thêm từ trở lại. Chuyển thao tác sang `redo_stack`.
7. Nếu chọn `5` thì lấy thao tác ở đỉnh `redo_stack` và thực hiện lại: `gõ` thì thêm từ, `xóa` thì bỏ từ. Chuyển thao tác về `undo_stack`.
8. Nếu chọn `6` thì thông báo thoát và dừng. Nếu chọn sai thì báo không hợp lệ. Lỗi nghiệp vụ được bắt để hiện `Lỗi: ...` và quay về menu.

Phần xử lý trong `soan_tin.py` chỉ trả kết quả hoặc gây `ValueError`, không đọc `input()` hay gọi `print()`.

## 3. Hai ngăn xếp sau từng thao tác

Quy ước: bảng viết các phần tử từ **đáy sang đỉnh** (phần bên phải là đỉnh). Dùng `G(từ)` = thao tác gõ; `X(từ)` = thao tác xóa.

| Thao tác | Tin nhắn | Ngăn xếp hoàn tác (đáy -> đỉnh) | Ngăn xếp làm lại (đáy -> đỉnh) |
|---|---|---|---|
| Khởi tạo, gõ `Chào` | Chào | G(Chào) | rỗng |
| Gõ `anh` | Chào anh | G(Chào), G(anh) | rỗng |
| Gõ `Hùng` | Chào anh Hùng | G(Chào), G(anh), G(Hùng) | rỗng |
| Xem tin nhắn (menu 1) | Chào anh Hùng | G(Chào), G(anh), G(Hùng) | rỗng |
| Xóa cuối (menu 3) | Chào anh | G(Chào), G(anh), G(Hùng), X(Hùng) | rỗng |
| Gõ `Lan` (menu 2) | Chào anh Lan | G(Chào), G(anh), G(Hùng), X(Hùng), G(Lan) | rỗng |
| Hoàn tác gõ `Lan` (menu 4) | Chào anh | G(Chào), G(anh), G(Hùng), X(Hùng) | G(Lan) |
| Hoàn tác xóa `Hùng` (menu 4) | Chào anh Hùng | G(Chào), G(anh), G(Hùng) | G(Lan), X(Hùng) |
| Làm lại xóa `Hùng` (menu 5) | Chào anh | G(Chào), G(anh), G(Hùng), X(Hùng) | G(Lan) |
| Gõ mới `ơi` (menu 2) | Chào anh ơi | G(Chào), G(anh), G(Hùng), X(Hùng), G(ơi) | **rỗng** (xóa lịch sử cũ) |
| Chọn làm lại (menu 5) | Chào anh ơi | Không đổi | rỗng, báo lỗi |

**Ví dụ kiểm tra hoàn tác đến hết:** Từ trạng thái `Chào anh ơi`, lần lượt hoàn tác `G(ơi)`, `X(Hùng)`, `G(Hùng)`, `G(anh)`, `G(Chào)` thì tin nhắn trở thành `(trống)`. Lúc này `undo_stack` rỗng, không thể hoàn tác tiếp.

## 4. Đỉnh ở cuối hay ở đầu list

| Cách cài đặt | Push | Pop | Lý do |
|---|---|---|---|
| Đỉnh ở **cuối list** (`append`, `pop`) | O(1) trung bình | O(1) | Không cần dịch chuyển các phần tử khác. |
| Đỉnh ở **đầu list** (`insert(0, x)`, `pop(0)`) | O(n) | O(n) | Phải dời các phần tử ở phía sau mỗi lần thêm hoặc lấy. |

Chọn **đỉnh ở cuối** vì thao tác hoàn tác/làm lại rất thường xuyên. `peek()` bằng `self._items[-1]` cũng chỉ mất O(1) và không làm thay đổi ngăn xếp. Với n thao tác được lưu, bộ nhớ lịch sử là O(n).
