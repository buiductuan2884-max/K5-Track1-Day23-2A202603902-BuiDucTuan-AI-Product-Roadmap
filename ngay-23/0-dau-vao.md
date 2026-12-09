# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

Sản phẩm: **trợ lý hoàn phí của LogiX-VN** (12 depot, khoảng 40 nhân viên CSKH, khoảng 45.000 yêu cầu hoàn phí mỗi tháng), làm ở bài Lab Day13 Launch Economics. Dữ liệu của Lab Day13 là giả lập; số nào tính từ cột phút giả lập ghi kèm `[simulated]` như file gốc.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Có | [bang_chi_phi.md](https://github.com/buiductuan2884-max/K5-L3B-DAY13-GroupN-LaunchEconomics/blob/main/report/team/bang_chi_phi.md): chi phí mỗi việc thành công 4.472 đ, trong phạm vi noi_dia + hang_nang 3.414 đ [simulated]; nhân viên tự làm 12.000 đ; xem lại 100% tốn 11.743 đ = 0,98× [simulated]; độ nhạy: làm lại ×2 +51,8%, xem lại ×2 +40,7% [simulated]. Giá token, tool, giờ công: [du_lieu_va_cong_thuc.md](https://github.com/buiductuan2884-max/K5-L3B-DAY13-GroupN-LaunchEconomics/blob/main/docs/du_lieu_va_cong_thuc.md) | NV3 mục B, dòng "Căn cứ kinh tế" và điều kiện dừng ở NV4 |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | Bối cảnh và đề bài: [README Lab Day13](https://github.com/buiductuan2884-max/K5-L3B-DAY13-GroupN-LaunchEconomics/blob/main/README.md), [du_lieu_va_cong_thuc.md](https://github.com/buiductuan2884-max/K5-L3B-DAY13-GroupN-LaunchEconomics/blob/main/docs/du_lieu_va_cong_thuc.md) (4 loại yêu cầu, 1.200 yêu cầu mẫu, 1.624 lần chạy). Chưa có phỏng vấn khách | Nguồn cho danh sách việc ở NV1 |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | [bang_loi.md](https://github.com/buiductuan2884-max/K5-L3B-DAY13-GroupN-LaunchEconomics/blob/8de9e2edcdcc13a7490642a4bd1dc68e75c8b604/report/team/bang_loi.md): 20 ca lỗi, 5 loại, hai người gắn nhãn khớp 19/20 = 95%, ca 17 có 212 đơn lệch tiền; rủi ro kinh tế ở [chi_so.md](https://github.com/buiductuan2884-max/K5-L3B-DAY13-GroupN-LaunchEconomics/blob/main/report/team/chi_so.md) mục E2; chạy thử 2 tuần ở 6 depot | Lỗi hay gặp thành việc ở NV1 (việc 1, 2, 5, 6); rủi ro thành điều kiện dừng và lịch rà soát |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | Mới có 20 ca lỗi và hồ sơ Gate 2a, chưa có bộ đề có số tiền đúng để chấm từng lần chạy | Việc 4: xây bộ đề chuẩn 300 yêu cầu có số tiền hoàn đúng, tầng Bây giờ |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Chưa có. Trợ lý xử lý số tài khoản ngân hàng và tiền của khách | Việc 7: phân loại rủi ro, báo khách đang trao đổi với AI, bảo vệ số tài khoản; tầng Bây giờ, xong trước khi lên Mức 2 |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Có | [chi_so.md](https://github.com/buiductuan2884-max/K5-L3B-DAY13-GroupN-LaunchEconomics/blob/main/report/team/chi_so.md): 3 chỉ số và 11 event có trace_id; [pilot_plan.yaml](https://github.com/buiductuan2884-max/K5-L3B-DAY13-GroupN-LaunchEconomics/blob/main/report/team/pilot_plan.yaml): 3 luật dừng, ngày quyết định 2027-01-05 | Chỉ số thành công ở NV1, lịch rà soát ở `4-ra-soat.md` |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: % yêu cầu hoàn phí của khách được đóng trong 24 giờ và không bị mở lại trong 7 ngày, đo theo tuần. Mốc: 0,70 khi nhân viên tự làm; 82,83% (994/1.200) trong đợt chạy thử.
- Chỉ số đầu vào 1: tỷ lệ nhân viên sửa hoặc bỏ gợi ý của trợ lý (mốc 27,12%, tức 48/177 yêu cầu được xem lại).
- Chỉ số đầu vào 2: % yêu cầu phải có nhân viên xem lại (mốc 100% khi bắt đầu pilot; mục tiêu ≤ 50% ở cuối bước rollout 0.25).
- Chỉ số đầu vào 3: chi phí mỗi việc thành công trong phạm vi noi_dia + hang_nang (mốc 3.414 đ [simulated]).
