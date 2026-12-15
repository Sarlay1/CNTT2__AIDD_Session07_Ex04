# Nhật ký giao việc

## 0. Bảng tự duyệt trước khi hỏi agent

| STT | Câu trong spec | Loại | Chốt lại thế nào |
|---:|---|---|---|
| 1 | “Có người giữ chỗ trước cả quý rồi không dùng.” | Tự thêm | Chưa có câu trả lời. Giữ chỉ như bối cảnh, không suy ra quy tắc. |
| 2 | “Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.” | Đổi điều đã chốt / thiếu | Đổi “một tháng” thành tối đa 14 ngày, tính cả ngày thứ 14; lời báo phải ghi rõ ngày xa nhất. |
| 3 | “Không làm: hạn mức theo người; duyệt ngoại lệ.” | Tự thêm / chưa có câu trả lời | Giữ ngoài phạm vi vì là chính sách riêng cần yêu cầu mới. |
| 4 | “Nếu muốn, thêm màn quản trị để đổi số ngày.” | Đổi điều đã chốt | Không làm màn quản trị. |
| 5 | “Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.” | Đổi điều đã chốt / thiếu | Máy chủ phải từ chối; hôm nay vẫn đặt được; lời báo phải ghi rõ ngày xa nhất. |
| 6 | “Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.” | Bỏ ngỏ | Giữ nguyên lịch đã đặt từ trước, kể cả khi xa hơn 14 ngày. |
| 7 | “Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.” | Bỏ ngỏ | Tính cả ngày thứ 14. |
| 8 | “Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.” | Tự thêm / chưa có câu trả lời | Giữ: chỉ đổi giờ thì không kiểm giới hạn vì ngày không đổi. |
| 9 | “Giới hạn được kiểm ở màn Đặt phòng.” | Đổi điều đã chốt | Máy chủ là nơi thực thi; màn hình chỉ có thể kiểm tra để báo sớm. |
| 10 | “Đặt một ngày trong khoảng cho phép thì thành công.” | Thiếu | Chốt khoảng cụ thể là 14 ngày kể từ hôm nay, tính cả ngày thứ 14; hôm nay cũng thành công. |
| 11 | “Đặt một ngày quá xa thì hệ thống xử lý hợp lý.” | Thiếu | Máy chủ từ chối và lời báo ghi rõ ngày xa nhất còn đặt được. |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | “Bạn đang ở một hội thoại mới để duyệt tài liệu. Không viết code. Hãy đọc chính xác hai tệp sau trong workspace hiện tại: `ex04/docs/team-answers.md` và `ex04/docs/specs/booking-window.md`. Đối chiếu từng câu trong spec với các điều đã chốt trong team-answers. Trả về một bảng Markdown có các cột: STT, câu trong spec, loại (bỏ ngỏ / tự thêm / đổi điều đã chốt / thiếu), chốt lại thế nào. Cần: (1) chỉ ra mọi chỗ spec đổi, thêm, bỏ ngỏ hoặc thiếu so với team-answers; (2) phân biệt rõ chỗ nào đã có câu trả lời trong team-answers và chỗ nào chưa có câu trả lời; (3) nếu chưa có câu trả lời, đề xuất một quyết định hợp lý và ghi lý do; (4) nêu rõ bạn có bỏ sót hoặc báo nhầm gì không (tự đánh giá). Không sửa tệp. Không dùng internet. Khi trả lời, trích nguyên văn câu spec liên quan.” | Agent lập bảng 11 dòng, phân loại đổi điều đã chốt, bỏ ngỏ, tự thêm và thiếu; tự đánh giá không bỏ sót hoặc báo nhầm. | Đọc lại bảng và đối chiếu với bảng tự duyệt ở mục 0. |
| 2 | “Tiếp theo, hãy sửa `ex04/docs/specs/booking-window.md` theo các quyết định sau. Không viết code. Không dùng internet. Quyết định bắt buộc: - Giới hạn là tối đa 14 ngày kể từ hôm nay, tính cả ngày thứ 14. - Hôm nay đặt được. Ngày đã qua không được. - Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày. - Máy chủ phải từ chối, không chỉ chặn trên màn hình. - Lời báo phải ghi rõ ngày xa nhất còn đặt được. - Không làm màn quản trị. Quyết định tự chốt cho chỗ chưa có câu trả lời: - Giữ câu bối cảnh về người giữ chỗ trước cả quý chỉ như lý do, không suy ra quy tắc khác. - Giữ “Không làm: hạn mức theo người; duyệt ngoại lệ” ngoài phạm vi, vì đây là chính sách riêng cần yêu cầu mới. - Khi chỉ đổi giờ một lịch mà không đổi ngày, không kiểm giới hạn; lý do: giới hạn áp dụng cho ngày đặt phòng, và ngày không thay đổi. Hãy sửa spec sao cho không còn bỏ ngỏ, không còn câu trái với team-answers, và không thêm quy tắc ngoài các quyết định trên. Giữ cấu trúc dễ đọc. Sau khi sửa, đọc lại chính xác phần thay đổi và trả về: (1) tóm tắt thay đổi; (2) kiểm tra lại từng quyết định bắt buộc; (3) nêu các chỗ bạn đã giữ nguyên/đã tự chốt và lý do; (4) xác nhận không viết code.” | Agent sửa spec, đọc lại toàn bộ tệp, rồi trả về tóm tắt thay đổi và kiểm tra từng quyết định bắt buộc. | Đọc trực tiếp tệp cuối; kiểm tra đủ 6 quyết định bắt buộc và 3 quyết định tự chốt. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Giới hạn đặt trước | 14 ngày kể từ hôm nay, tính cả ngày thứ 14 | Đây là điều đã chốt trong `team-answers.md`; spec cũ nói “một tháng”. |
| Hôm nay và ngày đã qua | Hôm nay đặt được; ngày đã qua không được | Đây là điều đã chốt. |
| Lịch đã đặt từ trước | Giữ nguyên, kể cả khi xa hơn 14 ngày | Đây là điều đã chốt; spec cũ để “hủy hoặc giữ nguyên”. |
| Nơi thực thi giới hạn | Máy chủ phải từ chối; màn hình chỉ có thể báo sớm | Đây là điều đã chốt; spec cũ chỉ nói web từ chối hoặc kiểm tra ở màn hình. |
| Lời báo | Ghi rõ ngày xa nhất còn đặt được | Đây là điều đã chốt; spec cũ chỉ nói “báo lỗi phù hợp”. |
| Màn quản trị | Không làm | Đây là điều đã chốt. |
| Câu bối cảnh về giữ chỗ cả quý | Giữ như lý do, không suy ra quy tắc | Team-answers không chốt quy tắc nào từ câu này. |
| Hạn mức theo người và duyệt ngoại lệ | Giữ ngoài phạm vi | Đây là chính sách riêng, cần yêu cầu mới; không tự mở rộng phạm vi. |
| Chỉ đổi giờ lịch | Không kiểm giới hạn | Giới hạn áp dụng cho ngày đặt phòng; đổi giờ không đổi ngày. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch gì:** Không thấy agent làm lệch hoặc tự đoán sai.
- **Agent tìm thêm được:** Agent tách rõ `hôm nay vẫn đặt được` là điều thiếu trong hành vi; đồng thời chỉ ra lời báo “ghi rõ ngày xa nhất” còn thiếu trong tiêu chí nghiệm thu và máy chủ là nơi thực thi thay vì chỉ màn hình.
- **Agent bỏ sót:** Không thấy bỏ sót; bảng 11 dòng bao phủ toàn bộ phần Vấn đề, Phạm vi, Hành vi, Trường hợp biên và Tiêu chí nghiệm thu.
- **Agent báo nhầm:** Không thấy báo nhầm; các nhãn “đổi điều đã chốt” đều có quyết định trực tiếp trong `team-answers.md`, còn các nhãn “tự thêm” đều là chỗ team-answers chưa đề cập.
- **Phát hiện bằng cách nào:** Đối chiếu bảng của agent với bảng tự duyệt ở mục 0, rồi đọc trực tiếp `booking-window.md` sau khi agent sửa.
- **Đã xử lý và kiểm lại ra sao:** Giao agent sửa theo quyết định bắt buộc và quyết định tự chốt; đọc lại toàn bộ spec cuối và xác nhận không còn “một tháng”, không còn “hủy hoặc giữ nguyên”, không còn “có thể được tính hoặc không”, và máy chủ vẫn là nơi thực thi chính.
