# Phân tích và thiết kế: hàng đợi thanh toán MoMo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem hàng đợi | Không nhập | Mỗi dòng `YCxxxxx \| số điện thoại \| số tiềnđ`, cuối `Đang chờ: k yêu cầu` | Không có |
| Gửi yêu cầu | Chuỗi số điện thoại và chuỗi số tiền | `Đã nhận YCxxxxx: số tiềnđ.` | SĐT sai: `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`; tiền sai: `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 50.000.000` |
| Xử lý yêu cầu | Chuỗi k nguyên dương | In từng yêu cầu `Đã xử lý YCxxxxx: số tiềnđ` theo thứ tự gửi | k sai: `Lỗi: Số yêu cầu phải là số nguyên dương`; hàng rỗng: `Lỗi: Không có yêu cầu đang chờ`; k lớn hơn size: xử lý hết |
| Đo ba cách | Không nhập | Bảng thời gian 20k/40k/80k và hai giá trị byte của list/deque 80k phần tử | Không có |
| Thoát | Không nhập | `MoMo cảm ơn bạn!` | Menu sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Tạo `PaymentQueue` mẫu bằng `make_queue()` với bốn yêu cầu YC00001 đến YC00004.
2. In menu chính và đọc lựa chọn.
3. Chức năng xem duyệt `deque` từ đầu đến cuối.
4. Chức năng gửi kiểm tra số điện thoại, số tiền, cấp mã tăng dần rồi `append` vào cuối.
5. Chức năng xử lý kiểm tra k, kiểm tra hàng rỗng, sau đó dùng `popleft` tối đa k lần.
6. Chức năng đo dựng ba hàng đợi bên ngoài phần tính giờ; rồi mới đo từng thao tác lấy hết.
7. Chức năng thoát kết thúc vòng lặp.

Mã giả:

```text
kiểm tra phone gồm 10 chữ số và bắt đầu 0
kiểm tra amount là số nguyên trong [1000,50000000]
nếu sai: báo lỗi tương ứng
issued = issued + 1
append((YC + mã 5 chữ số, phone, amount))

kiểm tra k là số nguyên dương
nếu hàng rỗng: báo Không có yêu cầu đang chờ
lặp tối đa k và tối đa size():
    popleft() và lưu kết quả
trả về danh sách theo thứ tự
```

## 3. Thời gian

| Cách | Lấy một phần tử (Big-O) | Lấy hết n phần tử (Big-O) |
|---|---|---|
| list.pop(0) | O(n) do dời phần tử còn lại | O(n²) |
| LinkedQueue | O(1) do sửa head và _size | O(n) |
| deque.popleft | O(1) | O(n) |

Phiên bản Python, máy đo:

| n | list.pop(0) (ms) | LinkedQueue (ms) | deque (ms) |
|---|---|---|---|
| 20.000 | 27.57 | 2.10 | 0.67 |
| 40.000 | 99.40 | 6.31 | 1.02 |
| 80.000 | 454.59 | 8.28 | 2.11 |

Khi n gấp đôi:

| Khoảng n | list.pop(0) | LinkedQueue | deque |
|---|---|---|---|
| 20k -> 40k | tăng khoảng 3.61 lần | tăng khoảng 3.01 lần | tăng khoảng 1.52 lần |
| 40k -> 80k | tăng khoảng 4.57 lần | tăng khoảng 1.31 lần | tăng khoảng 2.06 lần |

Tăng trên LinkedQueue và deque phụ thuộc nhiễu đo; `deque` gần tuyến tính và là cách ổn định nhất.

## 4. Bộ nhớ

Kết quả đo bằng `sys.getsizeof` trên chính máy:

| n | list  | deque |
|---|---:|---:|
| 80.000 | 640.056 byte | 660.760 byte |

`list` ít byte hơn khoảng 20.704 byte ở mẫu 80.000 phần tử. Tuy nhiên mỗi phần tử trong list/deque là tham chiếu, và `sys.getsizeof` chưa tính memory của các đối tượng được tham chiếu. `deque` tốn một phần trăm nhỏ hơn nhưng đổi lại có thao tác hai đầu ổn định.

## 5. Kết luận

Ưu của `LinkedQueue`: triển khai dequeue O(1), không phụ thuộc `collections.deque`, lưu giá trị ở node.

Nhược của `LinkedQueue`: mỗi yêu cầu sinh ra Node riêng, tự quản lý head/tail/size, dễ lỗi con trỏ và tốn bộ nhớ/chi phí bảo trì.

Ưu của `deque`: enqueue/popleft O(1), code ngắn, thư viện chuẩn đã tối ưu, phù hợp hàng đợi MoMo.

Nhược của `deque`: truy cập theo index chậm hơn list và tăng chi phí lưu trữ so với list theo kết quả đo.

Kết luận: dùng `deque` làm hàng đợi thanh toán trong hệ thống. Tác vụ xử lý thực tế là lấy ở đầu liên tục; `list.pop(0)` không phù hợp khi n lớn. `LinkedQueue` có thể dùng trong môi trường giáo trình hoặc để hiểu cấu trúc dữ liệu, nhưng `deque` cân bằng tốt nhất tốc độ, độ tin cậy và công sức bảo trì.
