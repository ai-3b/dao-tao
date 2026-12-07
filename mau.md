# MẪU BRAIN (M02) — thư mục brain/ của 1 nhân sự / 1 chủ đội
## me.md — # Tôi / Đội của tôi: vai trò · mục tiêu · đối tượng phục vụ · người phụ trách
## voice.md — # Giọng: xưng hô · độ dài câu · từ nên dùng · từ tránh · ví dụ 1 đoạn mẫu
## taste.md — xem MAU-TASTE.md
## facts.md — # Sự kiện đã kiểm chứng: mỗi mục ghi [ngày] [nguồn] — mục không có ngày/nguồn = chưa kiểm chứng
## decisions.md — # Quyết định đã chốt: mỗi mục ghi [ngày] quyết định · lý do · ai chốt — quyết định mới ghi thêm dòng, không sửa dòng cũ


---

---
loai: goi-cap-nhat
ma_hoc_phan: CTNS-001-Mxx
tu_version: v1.1.0
len_version: v1.2.0
muc_thay_doi: MINOR
tin_hieu: U1
ngay_phat_hanh: YYYY-MM-DD
han_hoan_thanh: YYYY-MM-DD
phan_thay_doi: []
phan_khong_doi: []
bo_de_hoi_quy: CTNS-001-Mxx-DE-CO-DINH-v1
ban: public
---
# GÓI CẬP NHẬT — [mã học phần] từ v.. lên v..
## 1. Vì sao cập nhật (tín hiệu + bằng chứng)
## 2. Phần thay đổi (học phần này — nội dung mới đầy đủ, học xong là làm được)
## 3. Phần không đổi (liệt kê để người học yên tâm bỏ qua)
## 4. Câu hỏi tự kiểm tra của phần thay đổi
## 5. Ca hồi quy phải chạy (trích từ bộ đề cố định)
## 6. Việc phải cập nhật ở phía người học (Brain/Skill Card/taste.md — file nào, mục nào)


---

# MẪU DÒNG NHẬT KÝ HỌC (ghi nối vào NHAT-KY-HOC-CUA-AI.md của thư viện)
| Ngày | Nhân sự | Học phần + version | Loại (Mới / Cập nhật-Ux + mã phiếu) | Tự kiểm tra | Ca kiểm thử | 3 điểm nắm được chính | Phần cấm đã ghi nhận |
|---|---|---|---|---|---|---|---|


---

# MẪU PACKET 5 TRƯỜNG (M04)
jobCode: JOB-YYYY-xxxx | Nhân sự nhận: NS-xxx | Hạn: [..] | Bậc khó: [..] | Ngân sách quota: [..]
Goal: [mục tiêu đo được]
Context: [bối cảnh, đối tượng] — Nguồn: [tên nguồn — nhãn: chính thức/đã kiểm chứng/chưa kiểm chứng/cấm dùng]
Output: [sản phẩm, định dạng, số lượng, thông số]
Avoid: [lỗi cấm mắc, phần cấm]
Eval: [tiêu chí duyệt từng mục, ai duyệt, Gate nếu có]
— Nhân sự nhận: nhắc lại đủ 5 trường + hỏi tối đa 5 câu trước khi làm.


---

# MẪU PHIẾU ĐÀO TẠO CẬP NHẬT (Mục 6B.2–6B.3) — copy file này cho mỗi đợt
Mã phiếu: PDT-CN-<yyyy>-<số> | Tín hiệu: U1/U2/U3/U4/U5/U6 | Mức: PATCH/MINOR/MAJOR (khẩn 48h: có/không)
Bằng chứng tín hiệu: [link changelog / bảng KPI / jobCode bị trả]
Học phần: [mã] | Từ version: [..] → Lên version: [..] | Gói delta: [link file trong thư viện]
Nhân sự bị ảnh hưởng: [danh sách từ bảng học phần — chỉ người bị ảnh hưởng]
Ngày gói delta lên thư viện: [..] | Hạn hoàn thành (chạy từ ngày này): [..]
| Nhân sự | Học delta xong | Ca ảnh hưởng ×3 | Bộ đề hồi quy ×3 | Kết quả trước → sau | Gia hạn hiệu lực tới |
|---|---|---|---|---|---|
Đóng phiếu: Đạt toàn bộ / Còn treo: [ai, học phần nào, từ ngày] | Góp ý cơ chế: [..]


---

# MẪU PHIẾU ĐÀO TẠO MỚI (Mục 6B.1) — copy file này cho mỗi đợt
Mã phiếu: PDT-MOI-<yyyy>-<số> | Loại: Mới — A1/A2/A3/A4 (gạch rõ mã)
Nhân sự / Học viên: [NS-xxx / mã học viên] | Track đích: [..] | Cấp đích: [L1/L2]
Người phụ trách: [..] | Ngày mở: [..] | Hạn hoàn thành: [..]
Chẩn đoán đầu vào: đã đạt & còn hiệu lực: [module] · miễn học: [module + căn cứ] · môi trường/quota: [..] · ca thử nhỏ: [kết quả]
Lộ trình: [danh sách module theo thứ tự điều kiện vào]
| Module | Version gói học | Tự kiểm tra | Ca 1×3 | Ca 2×3 | Ca 3×3 | Kết quả |
|---|---|---|---|---|---|---|
| M01 | v1.1.0 |  |  |  |  |  |
Thử việc có giám sát: [3–5 jobCode] | Kết quả: [..]
Đóng phiếu: Đạt / Chưa đạt — hẹn lộ trình lại (ghi module nghẽn) | Ngày đóng: [..] | Góp ý giáo trình: [..]


---

# MẪU SKILL CARD (M03) — 1 nhân sự 1 card, điều phối duyệt mới hiệu lực
Mã nhân sự: NS-xxx | Tên/vai trò: [..] | Loại: A/B | Version card: v1
## Làm được (chỉ ghi kỹ năng đã qua kiểm thử)
- [kỹ năng — đầu vào — đầu ra — bộ đề đã đạt]
## Không làm được (notSkills)
- [..]
## Môi trường & quota
App/API/tool: [..] | Quota/ngày: [số hoặc "chưa kiểm chứng"] | Giới hạn kỹ thuật: [..]
## Lịch sử thay đổi card (sửa mục nào = chạy lại bộ đề của kỹ năng đó)


---

# MẪU taste.md (M09) — mỗi quy tắc: phát biểu kiểm tra được + nên/không nên + phạm vi
## Quy tắc T-01 [gu chung] [phát biểu kiểm tra được]
- Nên: [ví dụ cụ thể]
- Không nên: [ví dụ cụ thể]
## Quy tắc T-02 [riêng dự án X] [phát biểu]
- Nên: [..] · Không nên: [..]
# Nhật ký thay đổi gu: [ngày] thêm/sửa quy tắc nào · ai duyệt
