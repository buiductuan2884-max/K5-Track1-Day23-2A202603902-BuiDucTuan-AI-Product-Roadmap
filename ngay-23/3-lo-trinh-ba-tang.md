# 4 · Bảng Bây giờ / Tiếp theo / Sau này

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md). Mỗi tầng 1–2 việc lấy từ [danh sách việc](1-danh-sach-viec.md) và [các mức tự động](2-muc-tu-dong.md).
>
> - **Bây giờ (0–3 tháng):** cam kết, có ngày giao. Đủ **8/8 dòng**.
> - **Tiếp theo (3–6 tháng):** định hướng. Có giả thuyết, chỉ số và **ngày ra quyết định**; chưa hứa ngày giao.
> - **Sau này (6–12 tháng):** khám phá. Ít chi tiết, **không ghi ngày**; ghi điều kiện để xem lại hoặc bỏ.

Ngày 0 = 07/12/2026, ngày bắt đầu pilot noi_dia + hang_nang, chia theo nhân viên 20 + 20 (hồ sơ Gate 2a của Lab Day13).

| Dòng | Bây giờ (0–3 tháng) | Tiếp theo (3–6 tháng) | Sau này (6–12 tháng) |
|---|---|---|---|
| 1. Việc chính | Việc 3 trong pilot noi_dia + hang_nang: Mức 0, qua cổng thì lên Mức 1. Làm kèm việc 1 (chống hoàn trùng, sổ cái), việc 2 (kiểm mẫu bảng giá), việc 5 (tin ghi cách tính). Việc chìm: việc 4 (bộ đề 300 ca), việc 7 (phân loại rủi ro) | Việc 3 lên Mức 2 cho cả 40 nhân viên và 12 depot; việc 6: mua dịch vụ kiểm số tài khoản | Xem lại việc 8 (quoc_te) khi có mô hình mới; xét Mức 3 cho noi_dia |
| 2. Giả thuyết | Ta tin rằng trợ lý gợi ý rồi tự gửi ca chắc chắn sẽ tăng tỷ lệ yêu cầu đóng trong 24 giờ, không mở lại 7 ngày, mà chi phí mỗi việc thấp hơn 12.000 đ nhân viên tự làm | Ta tin rằng chỉ giữ người cho ca chuyển lên và kiểm mẫu sẽ giữ chất lượng như Mức 1 với chi phí khoảng một phần tư mức nhân viên tự làm | Ta tin rằng mô hình mới có thể làm được quoc_te, loại hiện tốn 1,88× [simulated] |
| 3. Chỉ số và ngưỡng | Chỉ số chính nhóm trợ lý cao hơn đối chứng ≥ 6 điểm (mốc 0,70); tỷ lệ sửa hoặc bỏ gợi ý < 15% (mốc 27,12%); % yêu cầu được xem lại ≤ 50% | % yêu cầu được xem lại ≤ 20%; mở lại 7 ngày ≤ 3,97%; đơn lệch tiền ≤ 1% ở kiểm mẫu hằng tuần | quoc_te trên bộ đề: thành công ≥ 80%, chi phí ≤ 0,8 × 12.000 đ |
| 4. Mức tự động | Mức 0 → Mức 1 | Mức 1 → Mức 2 | Giữ Mức 2; quoc_te bắt đầu lại từ Mức 0 |
| 5. Cổng đánh giá | Lên Mức 1: sửa hoặc bỏ gợi ý < 15% trên ≥ 500 yêu cầu được xem lại; 0 ca sai tiền trên 300 ca bộ đề (lỗi thật < 1%); trưởng nhóm CSKH xác nhận | Lên Mức 2: chỉ số chính hơn đối chứng ≥ 6 điểm trên ≥ 859 ca mỗi nhóm; 0 đơn sai tiền trên 1.000 ca kiểm mẫu (lỗi thật < 0,3%); Giám đốc vận hành xác nhận | Lên Mức 3: 0 đơn sai tiền nghiêm trọng trên 3.000 ca kiểm mẫu (lỗi thật < 0,1%) |
| 6. Điều kiện cần | Dữ liệu: bộ đề 300 ca, bảng giá có phiên bản. Hạ tầng: 11 event có trace_id, phút xem lại đo thật, khoá chống trùng, cờ tắt trong 30 phút. Tuân thủ: dòng báo AI ngay từ Mức 0, phân loại rủi ro xong trước ngày 45. Con người: 20 nhân viên nhóm trợ lý, 20 nhân viên đối chứng, kế toán kiểm 100 đơn mỗi tuần | Bộ đề 500 ca; đối soát sổ cái mỗi giờ; nhân viên trực ca chuyển lên; kiểm người kiểm bằng 20 đơn sai cài sẵn mỗi tháng | Bộ đề riêng 300 ca quoc_te có số tiền đúng |
| 7. Căn cứ kinh tế | Lab Day13: chi phí mỗi việc thành công trong phạm vi 3.414 đ so với 12.000 đ nhân viên tự làm, nhưng xem lại 100% tốn 11.743 đ = 0,98× [simulated]. Bảng C: Mức 0 biên 7%, Mức 1 biên 49%, nên phải giảm xem lại mới có lợi | Mức 2 tốn 3.164 đ mỗi việc, biên 74%; ở 45.000 yêu cầu mỗi tháng, cộng chi phí cố định vẫn chỉ 4.599 đ mỗi việc thành công = 0,38× [simulated] | quoc_te hiện 22.515 đ mỗi việc thành công [simulated]; chỉ làm nếu xuống ≤ 9.600 đ |
| 8. Điều kiện dừng | NẾU trong 3 ngày liên tiếp tỷ lệ mở lại 7 ngày của nhóm trợ lý cao hơn đối chứng ≥ 2 điểm hoặc vượt 6%, hoặc có ≥ 1 ca hoàn trùng, THÌ Giám đốc vận hành tắt trợ lý trong 30 phút. NẾU vào ngày quyết định 05/01/2027 chi phí mỗi việc thành công trên 8.000 đ hai tuần liền, THÌ thu hẹp về chỉ noi_dia, tối đa 2 lần chạy | NẾU kiểm mẫu có đơn lệch tiền trên 1% hai tuần liền, hoặc mở lại 7 ngày vượt 5%, THÌ lùi về Mức 1 | Bỏ quoc_te nếu mô hình mới vẫn dưới 80% thành công trên bộ đề; bỏ Mức 3 nếu kiểm mẫu còn đơn lệch tiền |

- Ngày giao của tầng Bây giờ: ngày 30 (06/01/2027) xong việc 1 và việc 4; ngày 45 (21/01/2027) xong việc 7; ngày 60 (05/02/2027) xong việc 2 và việc 5. Ngày 05/01/2027 là ngày quyết định của pilot (Go, sửa hay dừng). Lên Mức 1 theo cổng, không theo ngày.
- Ngày ra quyết định của tầng Tiếp theo: ngày 150 (06/05/2027), quyết định giữ Mức 2 cho cả 12 depot hay lùi về Mức 1.
