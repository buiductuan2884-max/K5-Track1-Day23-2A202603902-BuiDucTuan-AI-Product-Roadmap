# Lab 23 · Việc cần làm của nhóm Wii (file nội bộ, sẽ xoá trước khi nộp)

Sản phẩm: **Preclass** (dùng lại sản phẩm và số liệu của Lab 20). Repo làm chung: repo của Tuấn, `K5-Track1-Day23-2A202603902-BuiDucTuan-AI-Product-Roadmap` (Tuấn sẽ báo link khi đưa lên GitHub). **Không cần mời collaborator**: chỉ Tuấn gõ, Huy và Nguyên gửi phần của mình cho Tuấn.

**Hạn nộp:** xem trên LMS. Mỗi người nộp **link repo của riêng mình**.

## Cách làm để đối chiếu được

Claude đã soạn bản nháp NV0–4 trong repo của Tuấn. Để so sánh có ý nghĩa, **Huy và Nguyên làm phần của mình trước, rồi mới mở bản nháp**. Sau đó cả nhóm ngồi so từng bảng: chỗ nào khác thì bàn, nhóm tự chọn giữ hay sửa, Tuấn ghi lý do vào AI log.

## Tổng quan ai làm gì

| Việc | Tuấn | Huy | Nguyên |
|---|---|---|---|
| 1. Tự nghĩ 5 việc dạng giả thuyết (NV1), chưa xem bản nháp | đối chiếu | ✔ | ✔ |
| 2. Chấm riêng 7 yếu tố cho 9 việc (NV2), chưa xem bản nháp | đối chiếu | ✔ | ✔ |
| 3. Phản biện: hỏi AI "việc nào dễ bị nuốt" và "bảng ba tầng yếu ở đâu" | | | ✔ |
| 4. Soát NV3: cổng đủ 4 phần, cỡ mẫu; tự ước lượng 5 số chi phí | | ✔ | |
| 5. Soát NV4: điều kiện dừng đo được ở quy mô thử; 7 dòng rà soát | | | ✔ |
| 6. Khám nghiệm trước: mỗi người tự viết 3 lý do dự án thất bại | ✔ | ✔ | ✔ |
| 7. Họp đối chiếu, chốt bảng, chạy script | chủ trì | ✔ | ✔ |
| 8. Tạo repo cá nhân, chép bài nhóm, README mục 1 của mình | ✔ | ✔ | ✔ |
| 9. NV5: tự viết 5 ô slide và bảng C **bằng lời mình** | ✔ | ✔ | ✔ |
| 10. Thêm dòng AI log của mình, chạy tự kiểm, nộp link lên LMS | ✔ | ✔ | ✔ |

## Hai câu cần cả nhóm trả lời

1. Nhóm có file **kinh tế sản phẩm (CS9)** hay slide CS9 từ buổi nào trước không? Có thì gửi Tuấn: dùng số thật được cộng điểm thưởng. Bản nháp hiện ghi `Chưa` và dùng ước lượng.
2. **Số nhóm** coach phát cho buổi 23 là bao nhiêu? README mục 1 phải ghi số này. Bản nháp tạm ghi "Wii".

---

## Việc 1 · Tự nghĩ 5 việc (Huy, Nguyên · 15 phút)

Đọc lại kết luận Lab 20: `work/4-segments.md` (mục "Trả lời sếp") và `work/2-metrics-dashboard.md` (mục "Ba insight"). Viết **5 việc** đội Preclass nên làm trong 12 tháng tới, mỗi việc theo mẫu:

> Ta tin rằng **[làm X]** cho **[ai]** sẽ **[kết quả Y]**. Ta biết mình đúng khi **[chỉ số]** đạt **[ngưỡng bằng số]** trước **[ngày]**.

Nhớ thêm ít nhất 1 việc "chìm" (bộ đề, dữ liệu, tuân thủ, nhật ký). Không viết tên tính năng trơn kiểu "làm tóm tắt".

## Việc 2 · Chấm riêng 9 việc (Huy, Nguyên · 15 phút)

Chấm theo thang ở `docs/05-nhiem-vu-2-uu-tien.md`. Tự tin chỉ dùng 0,5 / 0,8 / 1; chưa có số đo thì tối đa 0,8. Chấm theo bằng chứng đang có, không theo hy vọng.

| # | Việc | Độ phủ (1–5) | Tác động (1–5) | Tự tin | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Tự làm / Mua / Chờ / Không làm |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Bộ đề chuẩn 200 câu hỏi tự viết của người học, có tiêu chí chấm | | | | | | | | |
| 2 | Sửa việc Snoop từ chối nhầm câu hỏi về nội dung bài | | | | | | | | |
| 3 | Bạn học AI hỏi ngược một câu mở ở cuối mỗi video và nhận xét câu trả lời | | | | | | | | |
| 4 | Ghi kết quả hiểu bài: sự kiện trả lời câu hỏi giữa video (đúng/sai) và mức đánh giá Sổ hiểu bài | | | | | | | | |
| 5 | Phân loại rủi ro, báo người học đang trò chuyện với AI, xin đồng ý xử lý dữ liệu | | | | | | | | |
| 6 | Nhật ký từng lượt AI (câu hỏi, câu trả lời, token, chi phí, độ trễ) và báo cáo chạy thử hằng tuần | | | | | | | | |
| 7 | Nút "tóm tắt phần đang xem" | | | | | | | | |
| 8 | Mở Snoop thành trợ lý trả lời mọi câu hỏi, kể cả ngoài bài | | | | | | | | |
| 9 | Nhắc người học xem bài trước buổi lớp 1 ngày | | | | | | | | |

## Việc 3 · Phản biện bằng AI (Nguyên · 10 phút)

Dùng AI nào cũng được (ChatGPT, Gemini…). Hỏi hai câu, chép câu trả lời gửi Tuấn:
1. Dán danh sách 9 việc ở trên rồi hỏi: *"Việc nào trong danh sách này có thể bị mô hình miễn phí hoặc nền tảng lớn làm thay trong 12 tháng tới? Vì sao?"*
2. Sau khi nhóm có bảng ba tầng: *"Tìm chỗ yếu của lộ trình này: điều kiện dừng nào không đo được với một lớp thử khoảng 140 người hoạt động mỗi tuần?"*

Ghi thêm một câu: Nguyên **đồng ý hay không** với AI, vì sao. Câu trả lời này vào AI log, dòng "Phản biện".

## Việc 4 · Soát mức tự động và chi phí (Huy · 15 phút)

Việc chính ở NV3: **bạn học AI hỏi ngược cuối video và nhận xét câu trả lời** (một "việc" = một lượt hỏi ngược kèm nhận xét).
1. **Trước khi mở bản nháp**, tự ước lượng 5 số và ghi lý do: chi phí mô hình mỗi lượt, chi phí hạ tầng mỗi lượt, số phút coach đọc duyệt một nhận xét, chi phí một giờ của coach, số phút coach tự viết một nhận xét (dùng để tính giá trị mỗi việc).
2. Mở `ngay-23/2-muc-tu-dong.md`, so với số của mình. Chênh nhiều thì ghi ra để họp.
3. Soát 3 cổng (Mức 1–3): mỗi cổng có đủ chỉ số, ngưỡng bằng số, cỡ mẫu, người xác nhận chưa? Cổng "0 lỗi trên n ca" có n ≥ 3 ÷ mức lỗi muốn chứng minh chưa (bảng ở `docs/06`)?

## Việc 5 · Soát lộ trình (Nguyên · 10 phút)

Mở `ngay-23/3-lo-trinh-ba-tang.md` và `ngay-23/4-ra-soat.md`:
1. Điều kiện dừng tầng Bây giờ có đủ NẾU – VÀO – THÌ, đo được với **một lớp thử** trong 2 tháng không?
2. Có ngày giao nào lọt vào tầng Sau này không?
3. 7 dòng rà soát: dòng nào thiếu ngưỡng bằng số hoặc thiếu người quyết?

## Việc 6 · Khám nghiệm trước (cả ba · 10 phút, viết riêng)

Giả định 12 tháng sau Preclass bỏ tính năng này vì thất bại. Mỗi người **tự viết 3 lý do**, chưa xem của người khác, gửi Tuấn. Họp chọn 3 lý do đáng lo nhất cho `4-ra-soat.md` mục B.

## Việc 8 · Repo cá nhân, chép bài nhóm (cả ba, sau khi Tuấn push)

1. Vào https://github.com/VinUni-AI20k/K5-Track1-Day23-AI-Product-Roadmap → **Use this template → Create a new repository**, **Public**, tên `K5-Track1-Day23-<MãHV>-<HoTenKhongDau>-AI-Product-Roadmap`.
2. Mở repo của Tuấn → **Code → Download ZIP**, giải nén.
3. Trong repo của mình, vào `ngay-23/` → **Add file → Upload files**, kéo vào `0-dau-vao.md` đến `4-ra-soat.md` và `AI_SUPPORT_LOG.md` → **Commit changes**. **Không chép README.**
4. Sửa README mục 1 bằng thông tin của mình (họ tên, mã HV, lớp K5 · L3B, nhóm, thành viên, link repo của Tuấn, một câu mô tả sản phẩm).

## Việc 9 · Nhiệm vụ 5, viết riêng (cả ba)

Mở `ngay-23/5-slide-lanh-dao.md` của **repo mình**. Tự viết 5 ô (mỗi ô ≤ 60 chữ) và bảng C ("Bao giờ xong?", "Nếu sai thì sao?"). **Không chép của nhau**: trùng nguyên văn thì mất nửa điểm 5a và 5d. Mọi con số trong 5 ô phải khớp bảng ba tầng. Slide (1 trang) làm chung được; Tuấn sẽ gửi file.

## Việc 10 · AI log và nộp (cả ba)

1. Thêm một dòng của mình vào `ngay-23/AI_SUPPORT_LOG.md`: AI làm gì, mình làm gì, đã kiểm lại thế nào. Không dùng AI thì ghi rõ.
2. Có Python thì chạy (Windows PowerShell):
   ```
   $env:PYTHONUTF8 = "1"
   py scripts/tinh_diem.py --ghi
   py scripts/kiem_nop_bai.py
   ```
   Đến khi in `Sẵn sàng nộp`. Không có Python thì tự soát 8 câu cuối `RUBRIC.md`.
3. Mở link repo bằng cửa sổ ẩn danh, rồi dán link vào **Lab Submission** ngày 23 trên LMS.
