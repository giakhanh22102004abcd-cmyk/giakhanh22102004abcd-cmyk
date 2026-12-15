<a href="https://giakhanh22102004abcd-cmyk.github.io/"><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/cover/orchard-cover.png">
  <img width="100%" src="assets/cover/orchard-loop.gif" alt="Vườn sầu riêng lúc chạng vạng, ong thụ phấn cho hoa và thùng ong đặt bên thung lũng">
</picture></a>

<h1 align="center">Đặng Gia Khánh · AI Engineer Intern</h1>
<p align="center">
  <a href="https://giakhanh22102004abcd-cmyk.github.io/">Website</a> &nbsp; · &nbsp; <a href="https://app.notion.com/p/ng-Gia-Kh-nh-AI-Engineer-Intern-c419a2d4506983d0a53b01bd12ce4331">Hồ sơ Notion</a> &nbsp; · &nbsp; <a href="https://giakhanh22102004abcd-cmyk.github.io/assets/Dang-Gia-Khanh-CV.pdf?v=8">CV có ảnh</a> &nbsp; · &nbsp; <a href="https://giakhanh22102004abcd-cmyk.github.io/assets/Dang-Gia-Khanh-CV-ATS.pdf?v=8">CV một cột</a> &nbsp; · &nbsp; <a href="https://giakhanh22102004abcd-cmyk.github.io/#lien-he"><b>Mời phỏng vấn</b></a>
</p>

## Bạn muốn tự động hóa công việc nào?

Tại **B Productions**, tôi phụ trách nhóm AI. Chúng tôi xây dựng bốn công cụ để đối chiếu giờ công, theo dõi lịch thực tập, tìm đúng trang tài liệu và duyệt từng cảnh video.

<p align="center">
  <a href="https://app.notion.com/p/Doanh-nghi-p-d469a2d45069826582ab81207d393f43"><img src="assets/nav/work.svg" alt="Giải pháp doanh nghiệp"></a>
  <a href="https://github.com/giakhanh22102004abcd-cmyk/giakhanh22102004abcd-cmyk.github.io/blob/main/KIEM-CHUNG.md"><img src="assets/nav/code.svg" alt="Mã nguồn dự án"></a>
  <a href="https://giakhanh22102004abcd-cmyk.github.io/#mo-hinh"><img src="assets/nav/model.svg" alt="Mô hình tương tác 3D"></a>
</p>

### Nếu có hai người tên Quân, ai được tính “Quân OT 1h”?

[AttendSift AI](https://giakhanh22102004abcd-cmyk.github.io/#du-an-attend) giữ lại tin nhắn này để nhân sự xác nhận. Bạn có thể mở [ca kiểm thử trùng tên](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI/blob/8e283a26d2b0e8a7f78453306e3547b2d151356e/tests/test_public_regressions.py#L35-L47) để xem phần mềm xử lý trường hợp này.

<details>
<summary><strong>Xem cách đối chiếu tin nhắn Chatwork với bảng công</strong></summary>

```mermaid
flowchart LR
    A["Tin nhắn Chatwork"] --> B["Đối chiếu tên với danh sách nhân sự"]
    B -->|Trùng tên| C["Giữ tin gốc để xác nhận"]
    B -->|Khớp một người| D["Ghi nhận giờ công"]
    C --> E["Bảng Excel có mục cần kiểm tra"]
    D --> E
```

Khi có danh sách nhân sự, [trình xuất Excel](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI/blob/8e283a26d2b0e8a7f78453306e3547b2d151356e/src/utils/excel_export.py#L282-L284) tạo năm trang tính. Người rà soát có thể mở tin nhắn gốc cùng các dòng cần kiểm tra. Số ca kiểm thử phản ánh hoạt động của phần mềm. Độ chính xác khi trích xuất tin nhắn thực tế cần được đo riêng.

</details>

## Bốn công cụ cho doanh nghiệp

| Kho mã nguồn | Công việc và kết quả kiểm tra |
| :--- | :--- |
| [**AttendSift AI**](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI)<br>Python · Flask | Đối chiếu giờ công trước khi xuất Excel. [542 ca kiểm thử đạt, 1 ca bỏ qua](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI/blob/8e283a26d2b0e8a7f78453306e3547b2d151356e/docs/verification/chamcongmautrang-2026-10-21-phan-loai.json#L6-L7) trong lần chạy ngày 21/10/2026. |
| [**TTS Manager**](https://github.com/giakhanh22102004abcd-cmyk/D-n-HR-Hoanh-)<br>Apps Script · Go | Dừng đếm buổi vào ngày thực tập sinh nghỉ. Cả ba phiên bản đều khớp với bộ tính độc lập trên [20.000 tình huống giả lập](https://github.com/giakhanh22102004abcd-cmyk/D-n-HR-Hoanh-/blob/5ffd35931f748595f1c2be519a29f9c43e0cb39d/kiem-chung/KET-QUA.md). |
| [**Khánh AI Notebook**](https://github.com/giakhanh22102004abcd-cmyk/aio-main-)<br>PyMuPDF · BM25 | Trả về đúng mục ở vị trí đầu cho [25/26 câu hỏi theo tên mục](https://github.com/giakhanh22102004abcd-cmyk/aio-main-/blob/19892d57ececb566a8671412f6ca800921bee2a5/docs/BENCHMARK.md). Khi hỏi tự nhiên, 12/20 câu có đoạn liên quan trong năm kết quả đầu. |
| [**AI-bproduction**](https://github.com/giakhanh22102004abcd-cmyk/AI-bproduction)<br>Gemini · Veo · FFmpeg | Tách ảnh sản phẩm khỏi ảnh tham khảo và rà [32 loại lỗi](https://github.com/giakhanh22102004abcd-cmyk/AI-bproduction/blob/1c731174b21e6edbafdd672b9ce66dd4ae856861/OpenMontage/workshop/control.py) trước khi tạo hình cho 9 loại video. |

<details>
<summary><strong>Tôi đã tìm ra lỗi đếm thừa buổi thực tập như thế nào?</strong></summary>

Tôi nhận yêu cầu từ nhân sự, phân tích cách đếm buổi trên Google Sheets và thiết kế luồng đồng bộ. Tôi dùng AI hỗ trợ viết mã và đối chiếu kết quả với một bộ tính Python độc lập.

Bản cũ tính thừa buổi trong **379 tình huống giả lập** khi thực tập sinh nghỉ sớm. Tôi sửa quy tắc để dừng vào ngày nghỉ thực tế rồi chạy lại trên web, ứng dụng máy tính và Google Apps Script.

[Nhật ký TTS Manager](https://app.notion.com/p/TTS-Manager-Qu-n-l-th-c-t-p-sinh-3d09a2d450698201a56681a1526034eb) · [Kết quả trước và sau khi sửa](https://github.com/giakhanh22102004abcd-cmyk/D-n-HR-Hoanh-/blob/5ffd35931f748595f1c2be519a29f9c43e0cb39d/kiem-chung/KET-QUA.md) · [Giao diện dự án](https://giakhanh22102004abcd-cmyk.github.io/#du-an-intern)

</details>

## Nên kiểm tra cây và tổ ong nào trước?

[Xoay mô hình vườn sầu riêng](https://giakhanh22102004abcd-cmyk.github.io/#mo-hinh) để xem vị trí của camera và micro. Tôi đánh giá ảnh cây và âm thanh tổ ong bằng hai tập dữ liệu riêng.

- **[Ảnh cây sầu riêng](https://github.com/giakhanh22102004abcd-cmyk/durian-leaf-disease-classification)** · ConvNeXt-Tiny phân loại đúng [2.569/2.637 ảnh kiểm thử (97,4%)](https://github.com/giakhanh22102004abcd-cmyk/durian-leaf-disease-classification/blob/e19fb34d4eb142bbc8fa6307c7c0791ecd44e26f/reports/more_data.json). Cả bốn nguồn ảnh đều có mặt trong tập huấn luyện. [Cần đánh giá riêng ở vườn mới](https://giakhanh22102004abcd-cmyk.github.io/#du-an-leaf).
- **[Nghe Tổ](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification)** · Sau khi gộp điểm trong 24 giờ, [AUROC đạt 0,81 khi giữ riêng từng tổ và 0,59 khi giữ riêng cả đợt ghi](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification/blob/4711ecf91bba69c08fac63520215ba71c43f4db8/reports/final.json). [Vì sao cách chia dữ liệu làm thay đổi kết quả?](https://giakhanh22102004abcd-cmyk.github.io/#du-an-hive)

## Dự báo và nghiên cứu

**[Dự báo doanh thu bán lẻ](https://github.com/giakhanh22102004abcd-cmyk/Retail-Analytics-Forecasting-main)** · So với cách dùng doanh thu cùng ngày năm trước, sai số tuyệt đối trung bình theo ngày giảm [23,0–24,4%](https://github.com/giakhanh22102004abcd-cmyk/Retail-Analytics-Forecasting-main/blob/77129149c0d561ecad8f582ffc13b87a3442ca88/outputs/backtest/backtest_metrics.csv). Ba [kỳ kiểm định](https://giakhanh22102004abcd-cmyk.github.io/#du-an-retail) có ngày trùng nhau.

**[Stroke Risk Explainer](https://github.com/giakhanh22102004abcd-cmyk/stroke-risk-explainer)** · TreeSHAP giải thích điểm của mô hình trên [dữ liệu khảo sát năm 2025](https://github.com/giakhanh22102004abcd-cmyk/stroke-risk-explainer/blob/3ee4736c0221f10983fa7397618dc5d52da14116/reports/model_card.md). Kết quả chưa áp trọng số khảo sát. [Nghiên cứu](https://giakhanh22102004abcd-cmyk.github.io/#du-an-health) không dùng để chẩn đoán hay dự báo đột quỵ.

**[YOLO11](https://giakhanh22102004abcd-cmyk.github.io/#du-an-yolo)** · [Bài thực hành trên Notion](https://app.notion.com/p/YOLO11-ph-t-hi-n-ng-i-v-u-9229a2d45069824bb3a48124e712a372) minh họa cách phát hiện người và vùng đầu để ước lượng khoảng cách tương đối. Chưa công bố mã nguồn, tập kiểm thử hay sai số.

## Kinh nghiệm và kỹ năng

Tôi học năm cuối ngành **Trí tuệ nhân tạo tại Đại học FPT Đà Nẵng** và đang ứng tuyển vị trí **AI Engineer Intern**.

- **B Productions · Từ 11/2026** — Tôi phân công và đánh giá công việc của nhóm AI, đồng bộ Google Sheets với Notion và xây dựng quy trình duyệt từng cảnh video.
- **FPT U AI & Robotics Challenge · 2025** — Tôi phụ trách ban Mentor, đào tạo cố vấn và hướng dẫn các đội thi THPT.
- **Công nghệ** — Tôi dùng Python, PyTorch, scikit-learn và LightGBM để xây dựng mô hình. Tôi phát triển ứng dụng với Flask, FastAPI và PostgreSQL, đồng bộ dữ liệu bằng JavaScript và Apps Script.

[Học vấn và chứng chỉ](https://app.notion.com/p/Ch-ng-ch-1f69a2d4506983ffad7b81a46f72cde3) · [Kinh nghiệm làm việc](https://giakhanh22102004abcd-cmyk.github.io/#ve-toi) · [Xem cả 9 dự án](https://giakhanh22102004abcd-cmyk.github.io/#du-an)

---

**Bạn muốn giảm thao tác nào trong công việc?** Gửi tôi một ví dụ về dữ liệu đầu vào, kết quả bạn cần và trường hợp dễ sai nhất.

[**Trao đổi dự án hoặc hẹn phỏng vấn →**](https://giakhanh22102004abcd-cmyk.github.io/#lien-he)
