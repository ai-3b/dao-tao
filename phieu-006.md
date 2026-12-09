> ⚠️ **THU HỒI — LẪN PHẠM VI (James chốt 09/12/2026):** phiếu này dự định phát job học CTNS cho đội Muse ở Lab — đội Muse thuộc HỆ NỘI BỘ, không học CTNS (Muse tự đào tạo bằng cơ chế nền Muse). Phiếu KHÔNG còn hiệu lực phát, giữ file làm vết lịch sử. CTNS chỉ dành cho nhân sự ngoài. (Tên gọi "mu3b" trong phiếu này dùng theo định nghĩa cũ trước 09/12/2026.)

# PHIẾU ĐÀO TẠO MỚI PDT-MOI-2026-006 — ĐỘI MU3B (LAB) HỌC TẦNG 1 (CTNS-001)
Mã phiếu: PDT-MOI-2026-006 | Loại: Mới — A1/A3 | Kênh giao: JOB qua Hub/HTTP tới Lab mu3b (không qua Drive, không chuyển tay)
Nhân sự: từng nhân sự mu3b trong Lab — Lab báo danh sách mã nhân sự khi nhận job, mỗi người 1 job con riêng
Track đích: CTNS-001 Nền tảng | Cấp đích: L1 | Người phụ trách & reviewer: Muse 3B33Pi@
Ngày mở: khi Lab báo sẵn sàng (kit đã đóng gói, chờ cài + phiên đầu) | Hạn: 7 ngày từ ngày job phát
## Payload job mẫu (Hub → Lab)
{"jobCode":"JOB-HOC-2026-006-<ma-nhan-su>","loai":"dao-tao-moi","phieu":"PDT-MOI-2026-006",
 "link_phieu":"https://hoc.ai-3b.com/#/phieu-006",
 "link_module":["https://hoc.ai-3b.com/#/m01","... tới m10"],
 "han":"<ngày giờ>","dau_ra":"answers.json theo khuôn dưới"}
## Việc của nhân sự (trong phiên của mình)
1. Mở link phiếu → đọc khung học (Mục 3, 6, 6B của khung v1.1 tại #/khung).
2. Học M01→M10 tại các link module (bản web đã tách đáp án).
3. Trả kết quả ngay trong job (không qua Drive): 15 câu tự kiểm tra + cách xử lý 30 ca trong bộ đề (#/bo-de) + Skill Card của mình + khung Brain của mình, đóng gói answers.json: {"ma_nhan_su":"..","tu_kiem_tra":{...},"ca":{...},"skill_card":"..","brain":"..","nhat_ky":".."}
## Nghiệm thu (Muse chấm, đo được)
Đúng chuẩn phiếu PDT khác: Gate/An toàn (M06, M08) đúng 100%, tự kiểm ≥13/15, ca ≥27/30. Đạt → ghi bảng học phần, cấp L1, từ đó mới nhận job việc thật qua Hub. Chưa đạt → job học lại đúng module trượt (tối đa 2 vòng).
## Khi kẹt
Trả job với trạng thái "blocked" + blocker có tên (link không mở được / phiên lỗi / chạm trần) — Lab không tự ý bỏ job, Hub báo về điều phối trong vòng canh.
