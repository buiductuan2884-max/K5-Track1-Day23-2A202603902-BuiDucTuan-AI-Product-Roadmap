# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

Ngày 0 của lộ trình: 07/12/2026, ngày bắt đầu pilot theo hồ sơ Gate 2a. Ngày 30 = 06/01/2027, ngày 45 = 21/01/2027, ngày 60 = 05/02/2027, ngày 90 = 07/03/2027, ngày 150 = 06/05/2027, ngày 180 = 05/06/2027. Số có nguồn lấy từ bài Lab Day13 (link ở [NV0](0-dau-vao.md)); `[simulated]` là số tính từ cột phút giả lập.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Khoá chống hoàn trùng và chỉ báo "đã hoàn" khi sổ cái trả ok (ca 20, ca 7), cho khách và kế toán | Không mất tiền vì hoàn hai lần, khách không nhận tin sai | Ta tin rằng chặn trùng bằng khoá và chỉ báo "đã hoàn" sau khi sổ cái xác nhận sẽ loại hẳn hai lỗi hệ thống đã gặp ở đợt chạy thử | 0 ca hoàn trùng và 0 tin "đã hoàn" thiếu bản ghi sổ cái trên 1.000 lệnh kiểm thử, trước ngày 30 (06/01/2027) |
| 2 | Kiểm mẫu 100 đơn mỗi tuần so với bảng giá hiện hành và ghi phiên bản bảng giá vào trace (ca 17), cho kế toán | Bắt được lỗi sai tiền ngầm trước khi lan rộng | Ta tin rằng kiểm mẫu hằng tuần cho kế toán sẽ phát hiện lỗi kiểu ca 17 (212 đơn lệch tiền không ai biết) trong vòng 1 tuần | Đơn lệch tiền ≤ 1% trên 100 đơn kiểm mỗi tuần, 4 tuần liền, trước ngày 60 (05/02/2027) |
| 3 | Trợ lý tự gửi kết quả hoàn phí cho ca chắc chắn, giảm xem lại theo bậc, cho nhân viên CSKH xử lý noi_dia và hang_nang | Giảm giờ nhân viên mà không làm khách mở lại nhiều hơn | Ta tin rằng chỉ xem lại ca không chắc cho nhân viên CSKH sẽ đưa chi phí mỗi việc xuống dưới một nửa 12.000 đ, vì xem lại chiếm 40,7% chi phí và xem lại 100% tốn 0,98× [simulated] | % yêu cầu được xem lại ≤ 50% và tỷ lệ sửa hoặc bỏ gợi ý < 15% (mốc 27,12%), trước ngày 60 (05/02/2027) |
| 4 | Xây bộ đề chuẩn 300 yêu cầu hoàn phí có số tiền đúng (lấy từ trace đợt chạy thử), cho đội trợ lý | Đo được tỷ lệ đúng của từng lần chạy trước khi bớt người xem lại | Ta tin rằng bộ đề 300 ca có số tiền đúng cho đội trợ lý sẽ cho phép đặt cổng lên mức bằng con số thay vì chỉ nhìn tỷ lệ mở lại | Kế toán và trưởng nhóm CSKH chấm độc lập khớp ≥ 95% trên 300 ca, trước ngày 30 (06/01/2027) |
| 5 | Tin trả lời luôn ghi cách tính số tiền hoàn (ca 18), cho khách hoàn phí | Khách không mở lại vì tưởng tính sai | Ta tin rằng ghi rõ "phí × tỷ lệ = số tiền, theo mục nào" cho khách sẽ giảm yêu cầu mở lại vì hiểu nhầm số tiền | Yêu cầu mở lại với lý do "sai số tiền" mà kiểm lại thấy đúng < 1% số yêu cầu, trước ngày 60 (05/02/2027) |
| 6 | Kiểm số tài khoản ngân hàng trước khi tạo lệnh hoàn (ca 1), cho khách nhập tay số tài khoản | Lệnh hoàn không bị ngân hàng trả về | Ta tin rằng kiểm độ dài và checksum số tài khoản trước khi tạo lệnh cho khách sẽ giảm lệnh hoàn bị ngân hàng từ chối | Lệnh hoàn bị ngân hàng từ chối < 1% số lệnh trong 4 tuần liền, trước ngày 90 (07/03/2027) |
| 7 | Phân loại rủi ro, báo khách đang trao đổi với AI, bảo vệ số tài khoản của khách, cho khách và công ty | Đủ điều kiện tuân thủ để được lên Mức 2 | Ta tin rằng làm xong phân loại rủi ro và quy trình dữ liệu cá nhân cho khách và công ty sẽ giúp trợ lý lên Mức 2 mà không bị chặn vì tuân thủ | Hồ sơ phân loại rủi ro được pháp chế ký và 100% tin gửi khách có dòng báo AI, trước ngày 45 (21/01/2027) |
| 8 | Mở trợ lý cho yêu cầu quoc_te, cho khách gửi hàng quốc tế | Giảm việc tay cho loại yêu cầu khó nhất | Ta tin rằng một mô hình mới có thể xử lý quoc_te đủ rẻ, trong khi hiện tại chi phí 22.515 đ = 1,88× và thành công 27,3% [simulated] | Trên 300 ca quoc_te của bộ đề: thành công ≥ 80% và chi phí mỗi việc ≤ 0,8 × 12.000 đ, trước ngày 180 (05/06/2027) |
| 9 | Mở trợ lý cho yêu cầu doi_tac, cho khách đối tác có điều khoản riêng | Giảm việc tay cho khách đối tác | Ta tin rằng thêm điều khoản riêng của từng đối tác vào ngữ cảnh sẽ đủ để trợ lý xử lý doi_tac | Thành công ≥ 90% và chi phí ≤ 0,5 × 12.000 đ trên 100 ca doi_tac, trước ngày 180 (05/06/2027) |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 4 | 1 | 2 | 0,8 | 0,8 | 0 | 9,00 | 1 | Tự làm | Tự tin 1 vì đã thấy lỗi cụ thể ở ca 20 và ca 7, và hoàn trùng là luật dừng của pilot; sổ cái là hệ thống riêng của công ty nên rủi ro bị nuốt 0; kiểm được bằng 0 ca lệch |
| 2 | 5 | 3 | 1 | 2 | 0,7 | 0,7 | 0 | 6,38 | 2 | Tự làm | Tự tin 1 vì ca 17 đã có 212 đơn lệch tiền không ai biết; bảng giá là dữ liệu riêng của LogiX-VN nên rủi ro bị nuốt 0 |
| 3 | 5 | 5 | 0,8 | 3 | 0,7 | 0,3 | 0,1 | 4,75 | 3 | Tự làm | Xem lại chiếm khoản lớn thứ hai của chi phí (+40,7% khi gấp đôi) [simulated]. Tự tin 0,8 vì phút xem lại là giả lập. Đánh giá 0,3 vì chưa có bộ đề (dòng 4 NV0 là Chưa). Quy trình và bảng giá riêng nên rủi ro bị nuốt 0,1 |
| 4 | 4 | 3 | 0,8 | 2 | 0,8 | 0,6 | 0,1 | 3,88 | 5 | Tự làm | Việc chìm cho dòng 4 NV0. Đưa vào tầng Bây giờ trước việc 6 dù hạng thấp hơn, vì cổng lên Mức 1 của việc 3 cần bộ đề này. Trace và số tiền đã có (dữ liệu 0,8) |
| 5 | 4 | 2 | 0,8 | 1 | 0,9 | 0,5 | 0,3 | 4,62 | 4 | Tự làm | Chỉ sửa mẫu tin nhắn, công sức 1; ca 18 cho thấy khách mở lại vì không thấy cách tính. Rủi ro bị nuốt 0,3 vì soạn câu thì mô hình nào cũng làm được, nhưng cách tính theo bảng phí là của công ty |
| 6 | 4 | 2 | 0,8 | 1 | 0,8 | 0,7 | 0,7 | 3,64 | 6 | Mua | Kiểm số tài khoản là việc chung, cổng thanh toán và ngân hàng đã có dịch vụ xác thực tài khoản nên rủi ro bị nuốt 0,7; mua thay vì tự viết. Để tầng Tiếp theo |
| 7 | 5 | 2 | 0,8 | 2 | 0,5 | 0,5 | 0 | 3,00 | 7 | Tự làm | Hạn cứng: phải xong trước khi lên Mức 2 (phân loại rủi ro, Luật Trí tuệ nhân tạo, Điều 9); báo khách đang trao đổi với AI cần ngay từ Mức 0 (Điều 11). Vì vậy vào tầng Bây giờ trước việc 6 dù hạng thấp hơn |
| 8 | 2 | 4 | 0,5 | 5 | 0,4 | 0,2 | 0,4 | 0,42 | 8 | Chờ | Hiện 1,88× chi phí nhân viên và chạy lại không giúp (ok lần 1 30,0%, lần 2 11,4%) [simulated]; chờ mô hình mới thay vì tự xây. Xem lại ngày 180 (05/06/2027) hoặc khi có mô hình mới |
| 9 | 1 | 3 | 0,5 | 4 | 0,3 | 0,2 | 0,2 | 0,21 | 9 | Không làm | Chỉ 68/1.200 yêu cầu; điều khoản riêng từng đối tác; 0,85× chi phí nhân viên và ok lần 2 chỉ 18,2% [simulated]; lợi ít hơn công sức |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: việc 1 (chống hoàn trùng, sổ cái) có Tự tin 1 vì lỗi đã xảy ra ở ca 20 và ca 7, Công sức chỉ 2, nên điểm cơ bản 10,00; hai hệ số AI gần như không trừ (Sẵn sàng dữ liệu và đánh giá đều 0,8, Rủi ro bị nuốt 0) nên còn 9,00. Việc trợ lý tự làm có hạng cao nhất là việc 3 (hạng 3), bị kéo xuống vì Sẵn sàng đánh giá 0,3 khi chưa có bộ đề.
