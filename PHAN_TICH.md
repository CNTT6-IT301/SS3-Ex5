# Phân tích và thiết kế: nhật ký quẹt thẻ Viettel Tower

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Số lượt k (chuỗi, đổi sang số nguyên dương) | k lượt mới nhất trước, mỗi dòng `số thứ tự. HH:MM \| mã thẻ`; k lớn hơn số lượt thì in tất cả | k sai: `Lỗi: Số lượt phải là số nguyên dương` |
| 2 | Mã thẻ (chuỗi), giờ quẹt `HH:MM` (chuỗi) | `Đã ghi lượt VT5000 lúc 14:00. Tổng 9 lượt.`; bằng giờ lượt cuối vẫn ghi được | Mã sai: `Lỗi: Mã thẻ phải gồm VT và 4 chữ số`; giờ sai (7:05, 24:00, 08:60, 08-30): `Lỗi: Giờ quẹt phải có dạng HH:MM từ 00:00 đến 23:59`; giờ lùi: `Lỗi: Giờ quẹt không được sớm hơn lượt trước (<HH:MM>)`; nhật ký giữ nguyên |
| 3 (2 tra cứu) | Chọn "1" hoặc "2"; với "1" nhập thêm mã thẻ | "1": `Thẻ VT1024 quẹt 3 lượt.`; "2": `Giờ đông nhất: 08:00-08:59 với 3 lượt.` (bằng nhau lấy giờ sớm hơn) | Chọn sai: `Lựa chọn không hợp lệ.`; nhật ký rỗng: `Nhật ký chưa có lượt quẹt nào.` |
| 4 | Không nhập | Bảng n, thời gian (ms) của hai thao tác, kèm tỉ lệ so với n trước đó | Không có |
| Menu chính, menu phụ | Chuỗi lựa chọn | Chạy chức năng 1-4; "5" in `Đã lưu nhật ký. Tạm biệt!` rồi thoát | Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`; menu phụ sai: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

```
logs = make_logs()
lặp mãi:
    in menu chính, đọc lựa chọn
    "1": hỏi k; k sai thì in lỗi; ngược lại in latest(logs, k) có số thứ tự
    "2": hỏi mã thẻ, giờ quẹt; add_swipe kiểm tra theo thứ tự: mã thẻ, dạng giờ, giờ không lùi
         đúng thì ghi vào cuối và in kết quả; bắt ValueError thì in "Lỗi: ..."
    "3": hỏi tra cứu: 1 hỏi mã thẻ, in count_card; 2 in busiest_hour; khác thì báo sai
    "4": benchmark(SIZES), in bảng và tỉ lệ so với dòng trước
    "5": in lời tạm biệt, thoát vòng lặp
    khác: in thông báo menu chính sai
```

## 3. Big-O

| Thao tác | Thời gian | Bộ nhớ phụ | Lý do |
|---|---|---|---|
| Xem k lượt (`latest`) | O(k) | O(k) | Cắt k phần tử cuối rồi đảo, không duyệt cả nhật ký |
| Ghi lượt (`add_swipe`) | O(1) | O(1) | Chỉ so với lượt cuối và `append` vào cuối list |
| Đếm theo thẻ (`count_card`) | O(n) | O(1) | Duyệt n lượt một lần, một biến đếm |
| Giờ đông nhất (`busiest_hour`) | O(n) | O(1) | Duyệt n lượt vào list 24 bộ đếm, rồi duyệt 24 giờ; 24 là hằng số |

## 4. Số đo trên máy của bạn

Phiên bản Python: 3.12.3, máy đo: môi trường Linux chạy thử (máy bạn sẽ khác, hãy chạy lại chức năng 4 và ghi số của bạn).

| n | Đếm lượt một thẻ (ms) | Giờ đông nhất (ms) |
|---|---|---|
| 20.000 | 0.60 | 1.51 |
| 40.000 | 1.26 (x2.1) | 2.97 (x2.0) |
| 80.000 | 2.47 (x2.0) | 5.87 (x2.0) |

Nhận xét: n gấp đôi thì thời gian tăng khoảng 2 lần, khớp với O(n). Giờ đông nhất chậm hơn đếm thẻ khoảng 2 đến 2,5 lần vì mỗi lượt phải chia, lấy chỉ số và tăng bộ đếm. Không kết luận từ một lần chạy vì thời gian đo bị nhiễu bởi các tiến trình khác, bộ nhớ đệm và bộ thu gom rác. Ở một lần chạy khác, n = 20.000 lên 40.000 chỉ tăng x1.5 và x1.7. Vì vậy cần chạy nhiều lần (tham số `number` của `timeit`), lấy trung bình hoặc nhỏ nhất rồi mới so sánh.
