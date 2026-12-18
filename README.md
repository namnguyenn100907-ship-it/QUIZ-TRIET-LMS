# Quiz Trắc Nghiệm Triết Học Mác – Lênin (3 Chương – 115 Câu)

Bộ web quiz tĩnh (HTML/CSS/JS thuần, không cần backend hay build tool) tổng hợp từ bộ tài liệu **BTTN Triết Học Mác – Lênin (HK243 – ĐHBK ĐHQG TP.HCM)**.

## Cấu trúc thư mục

- `index.html` — Trang chủ cổng ôn tập (liên kết 3 chương, hiển thị điểm cao nhất lưu trên `localStorage`).
- `chuong1.html` — **Chương I** (40 câu: 30 câu Quiz LMS + 10 câu Phần II cô Trần Thị Hoa).
- `chuong2.html` — **Chương II** (43 câu: 30 câu Quiz LMS + 13 câu Phần II cô Trần Thị Hoa).
- `chuong3.html` — **Chương III** (32 câu: 30 câu Quiz LMS + 2 câu Phần II cô Trần Thị Hoa: câu 14 & 15 gốc).
- `.nojekyll` — Giúp GitHub Pages phục vụ file tĩnh trực tiếp.

## Cách đưa lên GitHub Pages (miễn phí, chạy mượt trên điện thoại)

1. Giải nén file `.zip` này ra một thư mục (giữ nguyên tên các file `.html` ở ngoài cùng).
2. Vào [github.com](https://github.com) → bấm **New repository** → đặt tên (ví dụ `quiz-triet-mac-lenin`), chọn **Public** → bấm **Create repository**.
3. Trong repo vừa tạo, bấm **uploading an existing file** → kéo thả toàn bộ các file (`index.html`, `chuong1.html`, `chuong2.html`, `chuong3.html`, `README.md`, `.nojekyll`) vào → bấm **Commit changes**.
4. Vào **Settings → Pages** → mục *Branch* chọn **main** / **/(root)** → bấm **Save**.
5. Đợi khoảng 1–2 phút, truy cập link `https://<ten-github-cua-ban>.github.io/quiz-triet-mac-lenin/` để làm bài và gửi cho cả lớp.

## Lưu ý về dữ liệu đáp án

- Chương I giữ nguyên toàn bộ trích dẫn giải thích gốc từ tài liệu LMS (có ghi chú hiệu đính Câu 24 ghi nhầm "Phương án B" → đáp án đúng là D, và lỗi đánh máy ở Câu 36).
- Chương II giữ nguyên giải thích gốc ở Câu 1, 2, 5 và các ghi chú gốc ở Câu 10, 21, Phần II. Câu 25 gốc gõ nhầm năm `1987` (thực tế lịch sử là `1897`).
- Các câu chưa có lời giải trong file gốc được ghi chú rõ `[Chưa có giải thích trong tài liệu gốc – đối chiếu giáo trình]`.
- Các câu nhận định Phần II không có sẵn A/B/C/D trong file gốc đã được bổ sung 3 phương án nhiễu để làm trắc nghiệm 4 lựa chọn đầy đủ.
