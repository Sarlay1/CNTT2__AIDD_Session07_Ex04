# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm: chỉ cho đặt trong tối đa 14 ngày kể từ hôm nay, tính cả ngày thứ 14; hiện lời báo ghi rõ ngày xa nhất còn đặt được khi vượt.
- Không làm: hạn mức theo người; duyệt ngoại lệ.
- Không làm: thêm màn quản trị để đổi số ngày.

## Hành vi
Hôm nay đặt được. Ngày đã qua không được.
Khi đặt phòng với ngày quá xa hoặc ngày đã qua, máy chủ từ chối; màn hình có thể hiện lời báo nhưng không phải là nơi chặn duy nhất.
Lời báo phải ghi rõ ngày xa nhất còn đặt được.
Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày.

## Trường hợp biên
- Ngày thứ 14 của khoảng cho phép được tính là ngày cuối cùng còn đặt được.
- Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.
- Giới hạn được kiểm ở máy chủ; màn Đặt phòng có thể kiểm tra để báo sớm.

## Tiêu chí nghiệm thu
1. Đặt hôm nay hoặc một ngày trong 14 ngày kể từ hôm nay, tính cả ngày thứ 14, thì thành công.
2. Đặt một ngày đã qua thì máy chủ từ chối và lời báo ghi rõ ngày xa nhất còn đặt được.
3. Đặt một ngày quá xa thì máy chủ từ chối và lời báo ghi rõ ngày xa nhất còn đặt được.
4. Lịch đã đặt từ trước xa hơn 14 ngày được giữ nguyên.
