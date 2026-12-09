# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

Ngày 0 của lộ trình: thứ Hai 14/12/2026. Ngày 30 = 13/01/2027, ngày 60 = 12/02/2027, ngày 90 = 14/03/2027, ngày 180 = 12/06/2027. Số có nguồn lấy từ bài Lab 20 (xem [NV0](0-dau-vao.md)).

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Xây bộ đề chuẩn 200 câu hỏi tự viết của người học (lấy từ log, đã ẩn danh) có tiêu chí đạt, cho đội sản phẩm | Đo được chất lượng câu trả lời và nhận xét của AI trước khi đổi gì cho người học (chỉ số đầu vào 2, 3) | Ta tin rằng bộ đề 200 ca có tiêu chí chấm cho đội sản phẩm sẽ thay mốc 14/20 quá nhỏ bằng một phép đo đủ tin để đặt cổng | 2 người chấm độc lập khớp ≥ 85% trên 200 ca, trước ngày 30 (13/01/2027) |
| 2 | Sửa việc Snoop từ chối nhầm câu hỏi về nội dung bài, cho người học tự hỏi Snoop | Câu hỏi đúng bài được trả lời, người học không bỏ hỏi (chỉ số đầu vào 2) | Ta tin rằng sửa luật phạm vi bài của Snoop cho người học đang hỏi sẽ giảm từ chối nhầm mà không làm Snoop trả lời lan man ngoài bài | Tỷ lệ từ chối nhầm trên bộ đề ≤ 2% và tỷ lệ câu trả lời đạt ≥ 85% (mốc 14/20 = 70%), trước ngày 60 (12/02/2027) |
| 3 | Bạn học AI hỏi ngược một câu mở ở cuối mỗi video và nhận xét câu trả lời, cho người học nhóm Học đều và Ghé qua | Nhiều người tự diễn đạt hơn, tức tăng Sao Bắc Đẩu (chỉ số đầu vào 1) | Ta tin rằng được hỏi ngược ở cuối video, người học sẽ tự diễn đạt nhiều hơn, vì tin trả lời bạn học AI sâu gấp đôi tin tự hỏi (42,5% so với 21,5%) nhưng mới 6,9% người từng trả lời | Ở lớp thử, tỷ lệ người hoạt động trả lời câu hỏi ngược ≥ 15% (mốc 6,9%), trước ngày 90 (14/03/2027) |
| 4 | Ghi kết quả hiểu bài: sự kiện trả lời câu hỏi giữa video (đúng/sai, số lần thử) và mức đánh giá Sổ hiểu bài, cho đội sản phẩm | Có chỉ số kết quả gần "hiểu bài" thay cho suy ra từ hành vi | Ta tin rằng ghi hai trường dữ liệu này cho đội sản phẩm sẽ cho phép đo hiểu bài trực tiếp, điều Lab 20 chưa làm được | Kiểm tay 100 lượt trả lời thử: ≥ 99 lượt có sự kiện khớp màn hình, trước ngày 30 (13/01/2027) |
| 5 | Phân loại rủi ro, báo người học đang trò chuyện với AI, xin đồng ý xử lý dữ liệu, cho người học và nhà trường | Đủ điều kiện tuân thủ để được lên Mức 2 | Ta tin rằng làm xong phân loại rủi ro và danh sách rủi ro cho người học và nhà trường sẽ giúp tính năng lên Mức 2 mà không bị chặn vì tuân thủ | Hồ sơ phân loại rủi ro được người phụ trách pháp chế ký và 100% màn hình chat có dòng báo AI, trước ngày 45 (28/01/2027) |
| 6 | Nhật ký từng lượt AI (câu hỏi, câu trả lời, mô hình, token, chi phí, độ trễ) và báo cáo chạy thử hằng tuần, cho đội sản phẩm | Có bộ bằng chứng và chi phí thật mỗi lượt thay cho ước lượng | Ta tin rằng ghi đủ từng lượt AI cho đội sản phẩm sẽ cho ta chi phí thật mỗi việc và báo cáo chạy thử để duyệt cổng | 100% lượt AI của lớp thử có nhật ký đủ 6 trường và báo cáo tuần đầu xuất được, trước ngày 30 (13/01/2027) |
| 7 | Nút "tóm tắt phần đang xem", cho người học ôn bài hoặc xem bù | Bớt tin xin tóm tắt, người học quay lại video nhanh hơn | Ta tin rằng một nút tóm tắt sẵn cho người học xem bù sẽ thay phần lớn tin "tóm tắt phần này" gửi Snoop | Tin xin tóm tắt gửi Snoop giảm ≥ 50% so với 4 tuần trước khi có nút, trước ngày 180 (12/06/2027) |
| 8 | Mở Snoop thành trợ lý trả lời mọi câu hỏi, kể cả ngoài bài, cho mọi người học | Người học hỏi gì cũng được trả lời | Ta tin rằng trả lời cả câu ngoài bài cho mọi người học sẽ giữ người học ở lại app lâu hơn | Tỷ lệ câu ngoài bài được trả lời đạt ≥ 80% trên 100 ca chấm tay, trước ngày 90 (14/03/2027) |
| 9 | Nhắc người học xem bài trước buổi lớp 1 ngày, cho người học hay xem bù | Nhiều người học trước buổi lớp hơn | Ta tin rằng nhắc trước buổi lớp 1 ngày cho người học sẽ kéo lượt xem về sát buổi học, vì 43% lượt mở video đang muộn từ 3 ngày | Tỷ lệ lượt mở video trong ±1 ngày quanh ngày học đông nhất đạt ≥ 60% (mốc 49%), trước ngày 180 (12/06/2027) |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 4 | 3 | 0,8 | 2 | 0,6 | 0,7 | 0,1 | 3,76 | 2 | Tự làm | Việc chìm cho dòng 4 NV0; câu hỏi lấy từ log riêng của Preclass nên rủi ro bị nuốt 0,1; dữ liệu 0,6 vì phải ẩn danh trước khi dùng |
| 2 | 3 | 3 | 0,8 | 2 | 0,7 | 0,3 | 0,2 | 2,43 | 5 | Tự làm | Lỗi đã đo được (10,1% bị từ chối, có ca từ chối nhầm cụ thể ở Lab 20); luật phạm vi bài là của riêng khóa học. Đánh giá 0,3 vì bộ đề mới có 20 ca. Làm trong tầng Bây giờ dù hạng 5 vì dùng chung bộ đề với việc 1 và Snoop phải trả lời đúng trước khi mời người học nói nhiều hơn |
| 3 | 4 | 4 | 0,8 | 3 | 0,6 | 0,2 | 0,2 | 2,69 | 4 | Tự làm | Gắn với nội dung bài và luồng app riêng nên rủi ro bị nuốt 0,2. Tự tin 0,8 vì 42,5% so với 21,5% mới là tương quan, chưa thử nhân quả. Đánh giá 0,2 vì chưa có tiêu chí chấm nhận xét |
| 4 | 3 | 2 | 1 | 1 | 0,9 | 0,9 | 0 | 5,70 | 1 | Tự làm | Lab 20 đã chứng minh log thiếu sự kiện này (lý do rất chắc nên Tự tin 1); dữ liệu của chính app; kiểm được bằng 100 lượt thử |
| 5 | 5 | 2 | 0,8 | 2 | 0,5 | 0,5 | 0 | 3,00 | 3 | Tự làm | Hạn cứng: phải xong trước khi lên Mức 2 (phân loại rủi ro theo Luật Trí tuệ nhân tạo, Điều 9); báo đang trò chuyện với AI cần ngay từ Mức 0 (Điều 11) |
| 6 | 3 | 3 | 0,8 | 2 | 0,7 | 0,6 | 0,5 | 2,23 | 7 | Mua | Ghi nhật ký lượt gọi mô hình là việc chung, đã có công cụ sẵn nên rủi ro bị nuốt 0,5. Đưa vào tầng Bây giờ trước việc 7 dù hạng thấp hơn, vì là điều kiện cần của cổng Mức 1 và thay ước lượng chi phí ở NV3 |
| 7 | 3 | 2 | 0,8 | 1 | 0,8 | 0,4 | 0,8 | 2,30 | 6 | Mua | Rủi ro bị nuốt 0,8: tóm tắt là việc mô hình nền làm khá tốt; dùng tính năng tóm tắt sẵn của nhà cung cấp, không tự xây. Để tầng Tiếp theo |
| 8 | 2 | 1 | 0,5 | 3 | 0,3 | 0,1 | 0,9 | 0,11 | 9 | Không làm | Rủi ro bị nuốt 0,9: trợ lý chung miễn phí đã làm việc này; lệch core job học bài; Lab 20 thấy người hỏi ngoài bài nhiều là người xem hết ít video |
| 9 | 4 | 2 | 0,5 | 2 | 0,4 | 0,6 | 0,3 | 1,28 | 8 | Chờ | Lịch buổi lớp không có trong dữ liệu (dữ liệu 0,4); chờ việc 4 xong để đo được việc nhắc có làm tăng hiểu bài không. Xem lại ngày 90 (14/03/2027) |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: việc 4 (ghi kết quả hiểu bài) có Công sức 1 và Tự tin 1, nên điểm cơ bản 6,00; hai hệ số AI gần như không trừ (Sẵn sàng dữ liệu 0,9, Sẵn sàng đánh giá 0,9, Rủi ro bị nuốt 0) nên còn 5,70. Việc AI làm trực tiếp có hạng cao nhất là việc 3 (hạng 4), bị kéo xuống vì Sẵn sàng đánh giá 0,2: chưa có tiêu chí chấm nhận xét. Vì vậy việc 1 (bộ đề) và việc 4 phải xong trước.
