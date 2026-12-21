<img width="100%" src="assets/hive.svg" alt="Đặng Gia Khánh · Tìm vị trí AI Engineer Intern · Đà Nẵng">

<p align="center">
  <a href="https://giakhanh22102004abcd-cmyk.github.io/">Portfolio</a> ·
  <a href="https://giakhanh22102004abcd-cmyk.github.io/assets/Dang-Gia-Khanh-CV.pdf?v=8">CV (PDF)</a> ·
  <a href="https://giakhanh22102004abcd-cmyk.github.io/bio/">Liên hệ</a> ·
  <a href="https://github.com/giakhanh22102004abcd-cmyk/giakhanh22102004abcd-cmyk/blob/main/README.en.md">English</a>
</p>

Tôi là **Đặng Gia Khánh**, sinh viên năm cuối ngành Trí tuệ nhân tạo tại **Đại học FPT Đà Nẵng**, dự kiến tốt nghiệp tháng 9/2027. Tôi đang tìm vị trí **AI Engineer Intern**.

Tại **B Productions**, tôi phụ trách nhóm AI. Chúng tôi đã xây dựng bốn công cụ giúp đồng nghiệp chấm công, theo dõi lịch thực tập, tra cứu tài liệu và duyệt từng cảnh video.

<img width="100%" src="assets/stack.svg" alt="Python, scikit-learn, Flask, PostgreSQL, JavaScript, Google Apps Script, Go">

## `$ ls projects/` · Dự án nổi bật

<img width="100%" src="assets/results-vi.svg" alt="Kết quả đánh giá của ba dự án bên dưới">

### [Nghe Tổ](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification) · Tổ ong nào cần kiểm tra trước?

*Trưởng nhóm đồ án tại FPT · Python, scikit-learn*

Nhóm tôi phân tích **118 giờ ghi âm từ 4 tổ ong** để tìm dấu hiệu đàn mất chúa. Khi lần lượt giữ riêng từng tổ để kiểm thử, mô hình đạt [AUROC 0,81](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification/blob/4711ecf91bba69c08fac63520215ba71c43f4db8/reports/final.json#L28-L36). Khi giữ riêng cả một đợt lấy ong chúa, [AUROC giảm còn 0,59](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification/blob/4711ecf91bba69c08fac63520215ba71c43f4db8/reports/final.json#L419-L427). Hai đợt ghi âm chưa đủ để kết luận mô hình có thể áp dụng ở trại khác.

<details>
<summary>Cách chọn mốc so sánh cho từng tổ</summary>

Với mỗi tổ, chúng tôi lấy âm thanh trong 12 giờ đầu làm mốc, sau đó tính điểm trung bình trượt trong 24 giờ.

</details>

### [AttendSift AI](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI) · Hai người tên Quân, ai tăng ca?

*Trưởng nhóm · Python, Flask, PostgreSQL*

Khi tin nhắn tăng ca chỉ ghi “Quân”, AttendSift giữ lại tin gốc để nhân sự xác nhận. [Báo cáo kiểm thử ngày 21/10/2026](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI/blob/8e283a26d2b0e8a7f78453306e3547b2d151356e/docs/verification/chamcongmautrang-2026-10-21-phan-loai.json#L6-L7) ghi nhận 542 ca đạt và 1 ca bỏ qua.

<details>
<summary>Cách xử lý tin nhắn Chatwork khi trùng tên</summary>

Danh sách nhân sự có cả Minh Quân và Đức Quân. [Ca kiểm thử này](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI/blob/8e283a26d2b0e8a7f78453306e3547b2d151356e/tests/test_public_regressions.py#L26-L47) cho thấy cách phần mềm xử lý hai dòng trong cùng một tin nhắn Chatwork.

- `Minh Quân + Đức Quân OT 2h` → Ghi nhận 2 giờ cho mỗi người.
- `Quân OT 1h` → Giữ lại tin gốc để nhân sự xác nhận trước khi chốt bảng công.

</details>

### [TTS Manager](https://github.com/giakhanh22102004abcd-cmyk/D-n-HR-Hoanh-) · Đếm đúng số buổi thực tập

*Phụ trách chính · JavaScript, Google Apps Script, Go*

Trên cùng bộ **20.000 lịch thực tập mô phỏng**, số trường hợp tính thừa buổi [giảm từ 379 xuống 0](https://github.com/giakhanh22102004abcd-cmyk/D-n-HR-Hoanh-/blob/5ffd35931f748595f1c2be519a29f9c43e0cb39d/kiem-chung/KET-QUA.md?plain=1#L22-L33). Bản web, ứng dụng máy tính và Apps Script đều khớp với bộ tính độc lập viết bằng Python.

<details>
<summary>Vì sao ứng dụng từng tính thừa buổi?</summary>

Sau ngày kết thúc dự kiến, ứng dụng từng báo đủ buổi cho cả người đã nghỉ giữa kỳ. Tôi sửa quy tắc để chỉ đếm đến ngày làm việc cuối cùng của từng người.

</details>

<details>
<summary><strong>Xem thêm 5 dự án và 1 bài thực hành</strong></summary>

- [Khánh AI Notebook](https://github.com/giakhanh22102004abcd-cmyk/aio-main-) tìm đoạn văn bằng BM25 và dẫn về trang PDF gốc để người đọc đối chiếu.
- [AI-bproduction](https://github.com/giakhanh22102004abcd-cmyk/AI-bproduction) tách ảnh sản phẩm khỏi ảnh tham khảo, giúp người dựng duyệt từng cảnh trước khi xuất video.
- [Phân loại ảnh cây sầu riêng](https://github.com/giakhanh22102004abcd-cmyk/durian-leaf-disease-classification) dùng ConvNeXt-Tiny để phân loại ảnh lá, quả, cành và thân cây.
- [Dự báo doanh thu bán lẻ](https://github.com/giakhanh22102004abcd-cmyk/Retail-Analytics-Forecasting-main) so sánh sai số của mô hình với cách dùng doanh thu cùng ngày năm trước.
- [Stroke Risk Explainer](https://github.com/giakhanh22102004abcd-cmyk/stroke-risk-explainer) dùng TreeSHAP để giải thích điểm mô hình trên dữ liệu khảo sát về tiền sử đột quỵ tự khai.
- [Bài thực hành YOLO11](https://giakhanh22102004abcd-cmyk.github.io/#du-an-yolo) ước lượng khoảng cách tương đối dựa trên kích thước người và vùng đầu trong ảnh.

[Xem tất cả dự án](https://giakhanh22102004abcd-cmyk.github.io/#du-an) · [Nguồn số liệu](https://github.com/giakhanh22102004abcd-cmyk/giakhanh22102004abcd-cmyk.github.io/blob/main/KIEM-CHUNG.md)

</details>

## `$ git log` · Hướng dẫn học sinh

Năm 2025, tôi phụ trách ban Mentor của **FPT U AI & Robotics Challenge**. Đội học sinh THPT tôi hướng dẫn giành hạng nhất vòng AI trong cuộc thi giữa 5 cơ sở.

**Liên hệ** · [khanhdgqe180087@fpt.edu.vn](mailto:khanhdgqe180087@fpt.edu.vn) · [CV một cột](https://giakhanh22102004abcd-cmyk.github.io/assets/Dang-Gia-Khanh-CV-ATS.pdf?v=8) · [Kinh nghiệm](https://giakhanh22102004abcd-cmyk.github.io/#ve-toi)
<a href="https://giakhanh22102004abcd-cmyk.github.io/#mo-hinh"><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/cover/orchard-cover.png">
  <img width="100%" src="assets/cover/orchard-loop.gif" alt="Ong bên hoa sầu riêng lúc chạng vạng. Mở mô hình vườn 3D.">
</picture></a>
