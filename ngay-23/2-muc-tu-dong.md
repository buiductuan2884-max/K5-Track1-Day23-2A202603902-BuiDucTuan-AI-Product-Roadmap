# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

Việc chính: **việc 3, bạn học AI hỏi ngược một câu mở ở cuối video và nhận xét câu trả lời của người học**. Đây là việc AI làm trực tiếp có hạng cao nhất (hạng 4); ba việc xếp trên là việc chìm. Một "việc" = một lượt hỏi ngược kèm một nhận xét. Người duyệt là coach (trợ giảng) của lớp.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Soạn câu hỏi mở cho từng video và soạn nháp nhận xét cho mỗi câu trả lời | Coach đọc, sửa, quyết định gửi mọi câu hỏi và mọi nhận xét; người học nhận nhận xét trong 24 giờ | Không cần: điểm xuất phát | Dữ liệu: lời giảng các video của 1 lớp thử. Hạ tầng: hàng chờ duyệt cho coach, nhật ký từng lượt (việc 6). Tuân thủ: dòng báo "bạn đang trò chuyện với AI" ở mọi màn hình (Điều 11). Con người: 2 coach duyệt, trưởng nhóm sản phẩm có quyền tắt tính năng | 100% | Coach của lớp thử |
| Mức 1 · Hỗ trợ có duyệt | Tự gửi câu hỏi mở đã được duyệt trước cho từng video; tự gửi nhận xét cho câu trả lời rõ ràng; ca không chắc (câu trả lời ngoài bài, độ tin thấp) vào hàng chờ | Coach duyệt mẫu 20% nhận xét đã gửi và mọi ca không chắc, sửa trong 24 giờ | Coach phải sửa < 15% nhận xét trên ≥ 500 nhận xét (gộp bộ đề 200 ca và nhận xét thật ở Mức 0); 0 nhận xét sai kiến thức trên 300 ca hai người chấm (lỗi thật < 1%). Mốc hiện tại để so: Snoop đạt 14/20 câu trả lời khi nhóm chấm tay. Người xác nhận: trưởng nhóm coach, ghi ngày và bộ đề đã dùng | Dữ liệu: bộ đề chuẩn 200 ca (việc 1), sự kiện kết quả hiểu bài (việc 4). Hạ tầng: luật chuyển ca không chắc vào hàng chờ, nút "nhận xét này sai" cho người học. Tuân thủ: đồng ý xử lý câu trả lời của người học. Con người: coach có giờ duyệt cố định mỗi ngày | 30% | Coach của lớp thử |
| Mức 2 · Tự động một phần | Tự hỏi và tự nhận xét cho mọi lớp, tự chuyển coach khi không chắc hoặc khi người học bấm "sai" | Coach xử lý ca chuyển lên, kiểm tra ngẫu nhiên 5% nhận xét | Nhận xét đạt ≥ 97% trên ≥ 500 ca của bộ đề (đủ chắc trên 95%); 0 nhận xét sai kiến thức trên 1.000 nhận xét đã gửi ở Mức 1 (lỗi thật < 0,3%); người học bấm "sai" < 2% trên ≥ 500 lượt. Người xác nhận: giảng viên phụ trách học liệu cùng trưởng nhóm sản phẩm | Dữ liệu: bộ đề mở rộng lên 500 ca. Hạ tầng: bảng giám sát theo ngày. Tuân thủ: phân loại rủi ro và danh sách rủi ro đã ký (việc 5). Con người: coach trực ca chuyển lên; mỗi tháng cài 20 nhận xét sai vào hàng chờ, coach phải bắt được ≥ 18 ca | 10% | Coach trực ca, giảng viên phụ trách học liệu |
| Mức 3 · Tự động có giám sát | Làm trọn việc hỏi ngược và nhận xét trong phạm vi bài đã học | Theo dõi bảng số liệu, xử lý ngoại lệ, kiểm tra ngẫu nhiên 3% | 0 nhận xét sai nghiêm trọng trên 3.000 nhận xét đã gửi ở Mức 2 (lỗi thật < 0,1%); người học bấm "sai" < 1% trên ≥ 3.000 lượt; Sao Bắc Đẩu của nhóm bật không thấp hơn nhóm tắt trong A/B 4 tuần. Người xác nhận: trưởng khoa học liệu cùng trưởng nhóm sản phẩm | Dữ liệu: bộ đề cập nhật mỗi khi thêm bài mới. Hạ tầng: cảnh báo tự động khi tỷ lệ bấm "sai" vượt 1%, đường lùi về Mức 2 trong 1 ngày. Tuân thủ: rà soát lại phân loại rủi ro mỗi 6 tháng. Con người: 1 người trực bảng số liệu, kế hoạch giữ kỹ năng chấm cho coach | 3% | Người trực bảng số liệu |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 50
- Chi phí hạ tầng, công cụ khác mỗi việc: 30
- Số phút mỗi lần duyệt: 2
- Chi phí một giờ của người duyệt: 120.000
- Doanh thu hoặc giá trị mỗi việc: 10.000
- Nguồn các số trên: ước lượng của nhóm, vì nhóm chưa có CS9 và Preclass không thu tiền theo lượt. Mô hình: khoảng 3.000 token vào (đoạn lời giảng, câu hỏi, câu trả lời của người học) và 300 token ra, giả định mô hình cỡ vừa giá 0,4 USD mỗi triệu token vào và 1,6 USD mỗi triệu token ra, 1 USD ≈ 26.000 đồng, ra ≈ 44 đồng, làm tròn 50. Hạ tầng: lưu nhật ký và máy chủ chia theo lượt, đoán 30 đồng. Duyệt: coach đọc một câu trả lời ngắn và một nhận xét mất khoảng 2 phút; chi phí giờ của coach đoán 120.000 đồng. Giá trị mỗi việc: không có doanh thu nên tính bằng thời gian coach tiết kiệm, coach tự viết một nhận xét mất khoảng 5 phút, 5 ÷ 60 × 120.000 = 10.000 đồng. Việc 6 sẽ thay hai số mô hình và hạ tầng bằng số thật trước ngày 30.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 4.080 | 59% |
| Mức 1 | 30% | 1.280 | 87% |
| Mức 2 | 10% | 480 | 95% |
| Mức 3 | 3% | 200 | 98% |

- Kết luận từ bảng C: nhóm cần biên ≥ 60%. Mức 0 chỉ đạt 59% (4.080 đồng mỗi nhận xét, gần nửa công coach tự viết), nên Mức 0 phải ngắn, chỉ chạy với 1 lớp thử để gom nhận xét cho cổng Mức 1. Từ Mức 1 biên đạt 87% (1.280 đồng). Đích của 12 tháng là Mức 2 (95%, 480 đồng): phần lợi thêm từ Mức 2 lên Mức 3 chỉ 280 đồng mỗi việc, không đáng đổi lấy rủi ro bỏ gần hết người duyệt. Mọi số ở mục B là ước lượng, nên kết luận này phải tính lại khi việc 6 có chi phí thật.
