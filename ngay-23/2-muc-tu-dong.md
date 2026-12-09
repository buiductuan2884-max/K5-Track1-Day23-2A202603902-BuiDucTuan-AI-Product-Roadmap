# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

Việc chính: **việc 3, trợ lý tự gửi kết quả hoàn phí cho ca chắc chắn, giảm xem lại theo bậc**, phạm vi noi_dia + hang_nang. Đây là việc trợ lý làm trực tiếp có hạng cao nhất (hạng 3); việc hạng 1 và 2 là việc chìm. Một "việc" = một yêu cầu hoàn phí. Người duyệt là nhân viên CSKH của LogiX-VN.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Đọc yêu cầu, tra đơn và bảng giá, đề xuất số tiền hoàn, soạn tin trả lời | Nhân viên CSKH xem lại mọi yêu cầu, bấm giữ, sửa hoặc bỏ rồi mới gửi; đây là trạng thái khi bắt đầu pilot 07/12/2026 | Không cần: điểm xuất phát | Dữ liệu: bảng giá có phiên bản. Hạ tầng: 11 event có trace_id, cờ tắt trợ lý trong 30 phút. Tuân thủ: dòng báo khách đang trao đổi với AI (Điều 11). Con người: 20 nhân viên nhóm trợ lý, 20 nhân viên đối chứng | 100% | Nhân viên CSKH nhóm trợ lý |
| Mức 1 · Hỗ trợ có duyệt | Tự gửi kết quả cho yêu cầu noi_dia mà lần chạy đầu ok và số tiền khớp bảng giá; ca hang_nang, ca chạy lại, ca không chắc vào hàng chờ | Xem lại mọi hang_nang và ca không chắc, cộng mẫu ngẫu nhiên 20% ca đã tự gửi | Tỷ lệ sửa hoặc bỏ gợi ý < 15% trên ≥ 500 yêu cầu được xem lại (mốc đợt chạy thử 27,12%, tức 48/177); 0 ca sai tiền trên 300 ca của bộ đề (lỗi thật < 1%). Người xác nhận: trưởng nhóm CSKH, ghi ngày và phiên bản bộ đề | Dữ liệu: bộ đề 300 ca (việc 4). Hạ tầng: khoá chống trùng và chỉ báo theo sổ cái (việc 1), phút xem lại đo thật từ event staff_review_decision. Tuân thủ: số tài khoản của khách chỉ hiện cho người duyệt. Con người: nhân viên được dặn đo phút thật, không bấm giữ cho nhanh | 50% | Nhân viên CSKH nhóm trợ lý |
| Mức 2 · Tự động một phần | Tự xử lý noi_dia và hang_nang, tự chuyển nhân viên khi chạy lỗi, ngoài 12 tháng hoặc số tiền lệch bảng giá | Xử lý ca chuyển lên; kiểm ngẫu nhiên 5% ca đã gửi; kế toán kiểm 100 đơn mỗi tuần | Chỉ số chính nhóm trợ lý cao hơn đối chứng ≥ 6 điểm trên ≥ 859 ca mỗi nhóm (20 nhân viên mỗi nhóm, theo pilot_plan); mở lại 7 ngày không cao hơn đối chứng quá 2 điểm và ≤ 6%; 0 đơn sai tiền trên 1.000 ca kiểm mẫu (lỗi thật < 0,3%). Người xác nhận: Giám đốc vận hành LogiX-VN | Dữ liệu: bộ đề mở rộng 500 ca. Hạ tầng: đối soát sổ cái mỗi giờ, kiểm mẫu bảng giá hằng tuần (việc 2). Tuân thủ: hồ sơ phân loại rủi ro đã ký (việc 7). Con người: nhân viên trực ca chuyển lên; mỗi tháng cài 20 đơn sai vào hàng kiểm, người kiểm phải bắt được ≥ 18 | 20% | Nhân viên trực ca, kế toán kiểm mẫu |
| Mức 3 · Tự động có giám sát | Làm trọn việc hoàn phí noi_dia và hang_nang trong phạm vi bảng giá | Theo dõi bảng số liệu, xử lý ngoại lệ, kế toán kiểm mẫu hằng tuần | 0 đơn sai tiền nghiêm trọng trên 3.000 ca kiểm mẫu (lỗi thật < 0,1%); mở lại 7 ngày ≤ 3,97% (mốc trong phạm vi) trên ≥ 3.000 ca; 0 ca hoàn trùng trong 3 tháng. Người xác nhận: Giám đốc vận hành cùng kế toán trưởng | Dữ liệu: bộ đề cập nhật mỗi lần đổi bảng giá. Hạ tầng: cảnh báo tự động khi đơn lệch tiền vượt 1% hoặc mở lại vượt 6%, lùi về Mức 2 trong 30 phút. Tuân thủ: rà soát phân loại rủi ro mỗi 6 tháng. Con người: 1 người trực bảng số liệu mỗi ca | 5% | Người trực bảng số liệu |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 205
- Chi phí hạ tầng, công cụ khác mỗi việc: 959
- Số phút mỗi lần duyệt: 5
- Chi phí một giờ của người duyệt: 120.000
- Doanh thu hoặc giá trị mỗi việc: 12.000
- Nguồn các số trên: file kinh tế của Lab Day13 (link ở NV0). Mô hình: tiền token 245.585 đ cho 1.200 yêu cầu (bảng A2 của bang_chi_phi.md), tức 204,7 đ mỗi yêu cầu, làm tròn 205. Hạ tầng: tiền tool 84.000 đ cho 1.200 yêu cầu (70 đ mỗi yêu cầu) cộng chi phí cố định 40 triệu đ mỗi tháng chia 45.000 yêu cầu (889 đ), tổng 959. Duyệt: 5 phút mỗi lần xem lại như bảng B4 của bang_chi_phi.md [simulated]. Giờ công: 2.000 đ mỗi phút, tức 120.000 đ mỗi giờ (du_lieu_va_cong_thuc.md). Giá trị mỗi việc: nhân viên tự làm một yêu cầu tốn 6 phút = 12.000 đ, nên giá trị là phần chi phí nhân viên tránh được. Công thức của bài không có khoản làm lại (51,8% chi phí ở Lab Day13 [simulated]), nên bảng C thấp hơn chi phí thật; tính theo việc thành công thì phạm vi noi_dia + hang_nang là 3.414 đ [simulated].

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 11.164 | 7% |
| Mức 1 | 50% | 6.164 | 49% |
| Mức 2 | 20% | 3.164 | 74% |
| Mức 3 | 5% | 1.664 | 86% |

- Kết luận từ bảng C: cần biên ≥ 60% mới đáng thay nhân viên. Mức 0 chỉ còn 7% (11.164 đ, gần bằng 12.000 đ nhân viên tự làm, khớp kết luận 0,98× của Lab Day13), nên Mức 0 chỉ là giai đoạn ngắn của pilot. Mức 1 (49%) vẫn chưa đủ, chỉ là bậc trung gian để gom số cho cổng. Biên đạt từ Mức 2 (74%, 3.164 đ), nên Mức 2 là đích của 6 tháng tới; Mức 3 lợi thêm 1.500 đ mỗi việc nhưng gần như bỏ hết người xem, chỉ xét sau khi Mức 2 chạy ổn.
