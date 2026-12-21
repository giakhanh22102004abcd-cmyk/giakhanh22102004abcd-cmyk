<a href="https://giakhanh22102004abcd-cmyk.github.io/#mo-hinh"><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/cover/orchard-cover.png">
  <img width="100%" src="assets/cover/orchard-loop.gif" alt="Ong bên hoa sầu riêng lúc chạng vạng. Mở mô hình vườn 3D.">
</picture></a>

# Đặng Gia Khánh

Tôi đang tìm vị trí **AI Engineer Intern**. Tôi là sinh viên năm cuối ngành Trí tuệ nhân tạo tại **Đại học FPT Đà Nẵng**, dự kiến tốt nghiệp tháng 9/2027.

<a href="https://giakhanh22102004abcd-cmyk.github.io/">Portfolio</a> · <a href="https://giakhanh22102004abcd-cmyk.github.io/assets/Dang-Gia-Khanh-CV.pdf?v=9">CV (PDF)</a> · <a href="https://giakhanh22102004abcd-cmyk.github.io/bio/">Liên hệ</a> · <a href="https://github.com/giakhanh22102004abcd-cmyk/giakhanh22102004abcd-cmyk/blob/main/README.en.md">English</a>

Tại **B Productions**, tôi phụ trách nhóm AI, điều phối hai thành viên và thiết kế quy trình sản xuất video gồm bảy bước. Nhóm tôi đã xây dựng bốn công cụ phục vụ chấm công, quản lý thực tập, tra cứu tài liệu và duyệt video.

## Dự án AI nổi bật

### [Phân loại bệnh trên cây sầu riêng](https://github.com/giakhanh22102004abcd-cmyk/durian-leaf-disease-classification) · Khi nào nên yêu cầu chụp lại?

*Trưởng nhóm đồ án tại FPT · PyTorch, ConvNeXt-Tiny, FastAPI*

Nhóm tôi tinh chỉnh ConvNeXt-Tiny để phân loại 16 tình trạng của cây. Mô hình phân loại đúng **2.569/2.637 ảnh kiểm thử (97,4%)**. Ở ngưỡng tin cậy 0,76, ứng dụng đề nghị chụp lại 52 ảnh. Cả bốn nguồn ảnh đều có mặt trong tập huấn luyện và kiểm thử, nên cần đánh giá thêm ở vườn mới.

[Chạy thử trên CPU](https://github.com/giakhanh22102004abcd-cmyk/durian-leaf-disease-classification#chạy-thử-trên-cpu) · [Huấn luyện](https://github.com/giakhanh22102004abcd-cmyk/durian-leaf-disease-classification/blob/094d94c8680d4cbdda1e5016556e8be9fa9b2bb6/scripts/08_more_data.py#L96-L132) · [API nhận ảnh](https://github.com/giakhanh22102004abcd-cmyk/durian-leaf-disease-classification/blob/094d94c8680d4cbdda1e5016556e8be9fa9b2bb6/src/durian_leaf/serve/api.py#L110) · [Kết quả theo nguồn ảnh](https://github.com/giakhanh22102004abcd-cmyk/durian-leaf-disease-classification/blob/094d94c8680d4cbdda1e5016556e8be9fa9b2bb6/models/durian_v3.json)

### [Khánh AI Notebook](https://github.com/giakhanh22102004abcd-cmyk/aio-main-) · Tra cứu PDF và dẫn về trang gốc

*Trưởng nhóm · Python, PyMuPDF, BM25, Streamlit*

Nhóm tôi đánh giá hệ thống trên 83 câu hỏi tự gán nhãn. Khi người dùng tìm theo tên mục, kết quả đầu tiên đúng **25/26 lần**. Với câu hỏi tự nhiên, chỉ **12/20 câu** có ít nhất một đoạn đúng trong năm kết quả đầu.

[Chạy lại đánh giá](https://github.com/giakhanh22102004abcd-cmyk/aio-main-#đo-lại) · [Mã xếp hạng BM25](https://github.com/giakhanh22102004abcd-cmyk/aio-main-/blob/e7ed545b3ad53ba7f7ed17da00a4286c1adb9bd4/ai_notebook/pdf/search.py#L184-L260) · [Kết quả từng nhóm](https://github.com/giakhanh22102004abcd-cmyk/aio-main-/blob/e7ed545b3ad53ba7f7ed17da00a4286c1adb9bd4/docs/BENCHMARK.md#L40-L51) · [Ví dụ trả sai](https://github.com/giakhanh22102004abcd-cmyk/aio-main-/blob/e7ed545b3ad53ba7f7ed17da00a4286c1adb9bd4/docs/BENCHMARK.md#L108)

### [Nghe Tổ](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification) · Tìm dấu hiệu đàn ong mất chúa qua âm thanh

*Trưởng nhóm đồ án tại FPT · Python, scikit-learn*

Nhóm tôi kết hợp hồi quy logistic và rừng ngẫu nhiên để phân tích **118 giờ ghi âm từ 4 tổ ong**. Mục tiêu là giúp người nuôi chọn tổ cần kiểm tra trước. Với mỗi tổ, chúng tôi dùng 12 giờ đầu làm mốc rồi tính điểm trung bình trượt trong 24 giờ.

- Khi nhóm lần lượt dùng từng tổ làm tập kiểm thử, mô hình đạt [AUROC 0,81](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification/blob/4711ecf91bba69c08fac63520215ba71c43f4db8/reports/final.json#L28-L36).
- Khi để riêng cả một đợt lấy ong chúa, [AUROC giảm còn 0,59](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification/blob/4711ecf91bba69c08fac63520215ba71c43f4db8/reports/final.json#L419-L427).

Dữ liệu chỉ có hai đợt lấy ong chúa, nên nhóm chưa thể kết luận mô hình sẽ hoạt động tốt ở trại khác.

[Nghe thử 29 bản ghi](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification#sổ-theo-dõi-trên-web) · [Kiểm tra ba cách chia dữ liệu](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification/blob/main/scripts/summarize_auroc.py)

## Phần mềm tại B Productions

<details>
<summary>AttendSift AI · Xử lý hai nhân viên trùng tên khi chấm công</summary>

### [AttendSift AI](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI) · Chấm công từ tin nhắn Chatwork

*Trưởng nhóm · Python, Flask, PostgreSQL*

Nếu công ty có cả Minh Quân và Đức Quân, phần mềm ghi giờ tăng ca cho ai? [Ca kiểm thử](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI/blob/8e283a26d2b0e8a7f78453306e3547b2d151356e/tests/test_public_regressions.py#L26-L47) cho thấy cách hệ thống xử lý hai dòng trong cùng một tin nhắn.

- `Minh Quân + Đức Quân OT 2h` → Ghi nhận 2 giờ cho mỗi người.
- `Quân OT 1h` → Giữ lại tin gốc để nhân sự xác nhận trước khi chốt bảng công.

[Báo cáo kiểm thử ngày 21/10/2026](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI/blob/8e283a26d2b0e8a7f78453306e3547b2d151356e/docs/verification/chamcongmautrang-2026-10-21-phan-loai.json#L6-L7) ghi nhận 542 ca đạt và 1 ca bỏ qua.

</details>

<details>
<summary>TTS Manager · Sửa 379 trường hợp tính thừa trên 20.000 lịch mô phỏng</summary>

### [TTS Manager](https://github.com/giakhanh22102004abcd-cmyk/D-n-HR-Hoanh-) · Tính số buổi thực tập khi nghỉ giữa kỳ

*Phụ trách chính · JavaScript, Google Apps Script, Go*

Khi đã qua ngày kết thúc dự kiến, ứng dụng từng ghi đủ 88 buổi cho cả người nghỉ giữa kỳ. Tôi sửa quy tắc để chỉ đếm đến ngày làm việc cuối cùng của từng người.

Trên cùng **20.000 lịch mô phỏng**, số lịch bị tính thừa buổi [giảm từ 379 xuống 0](https://github.com/giakhanh22102004abcd-cmyk/D-n-HR-Hoanh-/blob/5ffd35931f748595f1c2be519a29f9c43e0cb39d/kiem-chung/KET-QUA.md?plain=1#L22-L33). Bản web, ứng dụng máy tính và Apps Script đều cho kết quả khớp với bộ tính độc lập viết bằng Python.

</details>

## Dự án khác và bài thực hành

- [AI-bproduction](https://github.com/giakhanh22102004abcd-cmyk/AI-bproduction) dùng Gemini, Veo và FFmpeg để tạo video. Người dựng [duyệt từng cảnh](https://github.com/giakhanh22102004abcd-cmyk/AI-bproduction/blob/4c1ca89ab066fd58da860c2cbcf33f0852aa7012/OpenMontage/workshop/quality.py) trước khi xuất phim.
- [Dự báo doanh thu bán lẻ](https://github.com/giakhanh22102004abcd-cmyk/Retail-Analytics-Forecasting-main) giảm [23,0–24,4% sai số tuyệt đối trung bình](https://github.com/giakhanh22102004abcd-cmyk/Retail-Analytics-Forecasting-main/blob/d44c0d1d7171113689b00529c1f51b60c1af7402/outputs/backtest/backtest_metrics.csv) so với cách dùng doanh thu cùng ngày năm trước. Ba kỳ kiểm định có phần trùng nhau.
- [Stroke Risk Explainer](https://github.com/giakhanh22102004abcd-cmyk/stroke-risk-explainer) dùng TreeSHAP để giải thích điểm LightGBM trên dữ liệu khảo sát về tiền sử đột quỵ tự khai.
- [Bài thực hành YOLO11](https://giakhanh22102004abcd-cmyk.github.io/#du-an-yolo) ước lượng khoảng cách tương đối dựa trên kích thước người và vùng đầu trong ảnh.

[Xem tất cả dự án](https://giakhanh22102004abcd-cmyk.github.io/#du-an) · [Nguồn số liệu](https://github.com/giakhanh22102004abcd-cmyk/giakhanh22102004abcd-cmyk.github.io/blob/main/KIEM-CHUNG.md)

## Hướng dẫn học sinh

Năm 2025, tôi phụ trách ban Mentor của **FPT U AI & Robotics Challenge**. Đội học sinh THPT tôi hướng dẫn giành hạng nhất vòng AI trong cuộc thi giữa 5 cơ sở.

## Liên hệ

[khanhdgqe180087@fpt.edu.vn](mailto:khanhdgqe180087@fpt.edu.vn) · [CV một cột](https://giakhanh22102004abcd-cmyk.github.io/assets/Dang-Gia-Khanh-CV-ATS.pdf?v=9) · [Kinh nghiệm](https://giakhanh22102004abcd-cmyk.github.io/#ve-toi)
