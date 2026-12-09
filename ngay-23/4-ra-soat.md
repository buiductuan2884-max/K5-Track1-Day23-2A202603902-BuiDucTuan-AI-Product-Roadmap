# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Kết quả pilot ở ngày quyết định 05/01/2027: chỉ số chính nhóm trợ lý so với đối chứng (cần hơn ≥ 6 điểm); chi phí mỗi việc thành công từ phút đo thật (≤ 8.000 đ); 0 ca hoàn trùng trên 1.000 lệnh kiểm thử; bộ đề 300 ca khớp ≥ 95% | Go cho Mức 1 nếu qua cổng / giữ Mức 0 thêm 2 tuần / thu hẹp về noi_dia nếu chi phí trên 8.000 đ / dừng nếu chạm luật dừng an toàn | Giám đốc vận hành LogiX-VN |
| Ngày 60 | Tỷ lệ sửa hoặc bỏ gợi ý < 15%; % yêu cầu được xem lại ≤ 50%; đơn lệch tiền ≤ 1% ở 4 tuần kiểm mẫu; phút xem lại đo thật ≤ 5 phút | Giảm xem lại thêm một bậc / giữ mức hiện tại / lùi về Mức 0 nếu tỷ lệ sửa hoặc bỏ vượt 40% | Trưởng nhóm CSKH |
| Ngày 90 | Chỉ số chính giữ mức hơn đối chứng ≥ 6 điểm; mở lại 7 ngày ≤ 3,97%; chi phí mỗi việc so với 6.164 đ của Mức 1 | Đi tiếp sang tầng Tiếp theo (Mức 2 cho cả 12 depot) / sửa và chạy thêm 1 tháng / đổi hướng chỉ giữ noi_dia / dừng | Giám đốc vận hành cùng PM trợ lý hoàn phí |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề 300 ca (và ca quoc_te): tỷ lệ đúng số tiền không giảm quá 1 điểm %, 0 ca sai tiền mới; tính lại chi phí token mỗi việc so với 205 đ | Đổi mô hình nếu đạt; giữ mô hình cũ nếu tỷ lệ đúng giảm; mô hình bị ngừng thì chọn xong trước ngày ngừng 30 ngày; xem lại việc 8 nếu quoc_te đạt ≥ 80% | Kỹ sư trưởng agent chạy bộ đề, PM trợ lý hoàn phí quyết |
| Giá mô hình thay đổi | Chi phí mô hình mỗi việc so với 205 đ; Lab Day13 cho biết giá token gấp đôi chỉ làm chi phí tăng 5,6% [simulated] | Giá tăng dưới 2 lần thì giữ kế hoạch; tăng từ 2 lần trở lên thì tính lại bảng C và xét giới hạn 2 lần chạy | PM trợ lý hoàn phí |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Chạy sản phẩm đó trên bộ đề 300 ca: tỷ lệ đúng số tiền và chi phí mỗi việc so với trợ lý của mình | Rẻ hơn và đúng bằng thì chuyển phần soạn tin sang Mua, giữ phần tra bảng giá và sổ cái tự làm; kém hơn thì giữ nguyên | PM trợ lý hoàn phí |
| Quy định mới hoặc hạn tuân thủ | Văn bản hướng dẫn mới về AI hoặc dữ liệu cá nhân: 100% tin gửi khách có dòng báo AI; phân loại rủi ro cập nhật trong 30 ngày; số tài khoản chỉ hiện cho người duyệt | Tạm dừng lên mức cho tới khi đáp ứng; ghi hạn tuân thủ thành mốc cứng của tầng Bây giờ | Pháp chế cùng Giám đốc vận hành |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Nhân viên không bớt xem lại được, mỗi lần xem lại vẫn trên 5 phút, nên trợ lý tốn ngang hoặc hơn nhân viên tự làm (xem lại 100% đã là 0,98–1,03× [simulated]) | Điều kiện dừng | Dòng 8 tầng Bây giờ: chi phí mỗi việc thành công trên 8.000 đ hai tuần liền vào ngày 05/01/2027 thì thu hẹp về noi_dia |
| 2 | Trợ lý hoàn sai tiền âm thầm như ca 17 (212 đơn lệch), công ty mất tiền và khách mất niềm tin | Việc tầng Bây giờ | Việc 2 (kiểm mẫu 100 đơn mỗi tuần, phiên bản bảng giá trong trace) ở dòng 1 tầng Bây giờ, và cổng 0 ca sai tiền trên 300 ca ở dòng 5 |
| 3 | Nhà cung cấp ngừng hoặc đổi mô hình, tỷ lệ đúng tụt mà không ai đo | Rủi ro theo dõi | Dòng "Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng" của lịch rà soát: chạy lại bộ đề 300 ca trước khi đổi |
