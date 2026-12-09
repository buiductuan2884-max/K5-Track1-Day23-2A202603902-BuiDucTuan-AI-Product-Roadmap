# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Việc chìm xong chưa: 2 người chấm khớp ≥ 85% trên 200 ca bộ đề; ≥ 99/100 lượt thử có sự kiện kết quả hiểu bài; 100% lượt AI có nhật ký; chi phí thật mỗi lượt so với ước lượng 80 đồng (mô hình và hạ tầng) | Bật Mức 0 cho lớp thử đúng ngày 45, hoặc lùi 2 tuần nếu bộ đề chưa khớp; chi phí thật vượt 2 lần ước lượng thì tính lại bảng C trước khi bật | Trưởng nhóm sản phẩm |
| Ngày 60 | Lớp thử: tỷ lệ người hoạt động trả lời câu hỏi ngược ≥ 10% (dưới là chạm điều kiện dừng); coach sửa < 15% nhận xét (trên 30% là dừng); từ chối nhầm trên bộ đề ≤ 2% | Lên Mức 1 nếu qua cổng; giữ Mức 0 và sửa câu hỏi nếu ở giữa hai ngưỡng; dừng và đổi hướng sang hỏi giữa video nếu chạm điều kiện dừng | Trưởng nhóm coach xác nhận cổng, trưởng nhóm sản phẩm quyết |
| Ngày 90 | Tỷ lệ người hoạt động trả lời câu hỏi ngược ≥ 15%; Sao Bắc Đẩu của lớp thử so với 4 tuần trước khi thử; người học bấm "sai" < 2% | Đi tiếp sang tầng Tiếp theo (A/B cho mọi lớp) / sửa và thử thêm 1 tháng / đổi hướng / dừng | Trưởng nhóm sản phẩm cùng giảng viên phụ trách học liệu |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề 200 ca trên mô hình mới: tỷ lệ đạt không giảm quá 2 điểm %, 0 sai kiến thức; tính lại chi phí mỗi việc | Đổi mô hình nếu đạt bằng hoặc hơn và rẻ hơn; giữ mô hình cũ nếu tỷ lệ đạt giảm quá 2 điểm %; mô hình bị ngừng thì phải chọn xong trước ngày ngừng 30 ngày | Kỹ sư chạy bộ đề, trưởng nhóm sản phẩm quyết |
| Giá mô hình thay đổi | Chi phí mô hình mỗi việc so với 50 đồng; biên Mức 1 so với ngưỡng 60% | Biên Mức 1 dưới 60% thì đổi sang mô hình rẻ hơn hoặc rút ngắn câu lời giảng đưa vào; giá giảm trên 50% thì xét mở rộng lớp thử sớm hơn | Trưởng nhóm sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Chạy tính năng đó trên bộ đề 200 ca: tỷ lệ đạt so với bản của nhóm | Đạt bằng hoặc hơn bản của nhóm thì chuyển việc 3 sang Mua và bỏ phần tự xây; kém hơn từ 5 điểm % thì giữ Tự làm | Trưởng nhóm sản phẩm |
| Quy định mới hoặc hạn tuân thủ | Văn bản hướng dẫn mới của Luật Trí tuệ nhân tạo hoặc quy định dữ liệu cá nhân: 100% màn hình có dòng báo AI, phân loại rủi ro cập nhật trong 30 ngày | Tạm dừng lên mức cho tới khi đáp ứng; ghi hạn tuân thủ thành mốc cứng trong tầng Bây giờ | Người phụ trách pháp chế cùng trưởng nhóm sản phẩm |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Người học bỏ qua câu hỏi ngược như bỏ qua một cửa sổ bật lên, nên tỷ lệ trả lời không tăng | Điều kiện dừng | Dòng 8 tầng Bây giờ (dưới 10% vào ngày 60 thì dừng, đổi hướng) và dòng Ngày 60 của lịch rà soát |
| 2 | Nhận xét của AI sai kiến thức, người học tin theo và hiểu sai bài | Việc tầng Bây giờ | Việc 1 (bộ đề 200 ca) ở dòng 6 tầng Bây giờ, và cổng 0 sai kiến thức trên 300 ca ở dòng 5 tầng Bây giờ |
| 3 | Nhà cung cấp mô hình hoặc nền tảng học tập ra tính năng hỏi ngược miễn phí, phần nhóm tự xây thành thừa | Rủi ro theo dõi | Dòng "Đối thủ hoặc nền tảng lớn ra tính năng tương tự" của lịch rà soát, và dòng 8 tầng Sau này |
