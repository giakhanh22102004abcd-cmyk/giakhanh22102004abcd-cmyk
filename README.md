[![Đặng Gia Khánh · Hồ sơ AI Engineer Intern](assets/cover/cover.jpg)](https://giakhanh22102004abcd-cmyk.github.io/)

# Đặng Gia Khánh · AI Engineer Intern

**Nếu có hai người cùng tên Quân, dòng “Quân OT 1h” sẽ được tính cho ai?** Trong [ca kiểm thử của AttendSift AI](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI/blob/8e283a26d2b0e8a7f78453306e3547b2d151356e/tests/test_public_regressions.py#L35-L47), phần mềm giữ dòng này lại để nhân sự mở tin gốc và xác nhận trước khi chốt công.

Tôi phụ trách bộ phận AI tại **B Productions** và đang học năm cuối ngành Trí tuệ nhân tạo tại **Đại học FPT Đà Nẵng**. Tôi ứng tuyển vị trí **AI Engineer Intern**, tập trung vào những công việc lặp lại mà người dùng vẫn cần kiểm tra kết quả.

[**Trao đổi với tôi**](https://giakhanh22102004abcd-cmyk.github.io/#lien-he) · [Website](https://giakhanh22102004abcd-cmyk.github.io/) · [CV có ảnh](https://giakhanh22102004abcd-cmyk.github.io/assets/Dang-Gia-Khanh-CV.pdf?v=7) · [CV một cột](https://giakhanh22102004abcd-cmyk.github.io/assets/Dang-Gia-Khanh-CV-ATS.pdf?v=7) · [Nhật ký trên Notion](https://app.notion.com/p/ng-Gia-Kh-nh-Portfolio-AI-Engineer-c419a2d4506983d0a53b01bd12ce4331)

## Bạn muốn xem phần nào?

| Bạn đang tìm | Bắt đầu từ đây |
| --- | --- |
| Cách xử lý một việc trong doanh nghiệp | [Bốn công cụ cho nhân sự và sản xuất](#bốn-công-cụ-cho-doanh-nghiệp) |
| Mã nguồn và cách đo kết quả | [Bảng kiểm chứng và phiên bản mã nguồn](https://github.com/giakhanh22102004abcd-cmyk/giakhanh22102004abcd-cmyk.github.io/blob/main/KIEM-CHUNG.md) |
| Một ví dụ trực quan | [Xoay và phóng to vườn sầu riêng để xem vị trí camera và micro](https://giakhanh22102004abcd-cmyk.github.io/#mo-hinh) |

## Bốn công cụ cho doanh nghiệp

| Câu hỏi thực tế | Dự án và kết quả | Kiểm tra |
| --- | --- | --- |
| Bảng công có khớp với tin nhắn? | [AttendSift AI](https://giakhanh22102004abcd-cmyk.github.io/#du-an-attend) cho phép đối chiếu với Chatwork. Bản ngày 21/10/2026 có **542 ca kiểm thử đạt**, 1 ca bỏ qua. | [Mã nguồn](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI) |
| Làm sao giữ đúng nhãn sản phẩm qua từng cảnh? | [AI-bproduction](https://giakhanh22102004abcd-cmyk.github.io/#du-an-video) tách ảnh sản phẩm khỏi ảnh tham khảo và kiểm tra **32 loại lỗi** trước khi tạo hình cho **9 loại video**. | [Quy trình và mã nguồn](https://github.com/giakhanh22102004abcd-cmyk/AI-bproduction) |
| Thực tập sinh nghỉ sớm thì đếm đến ngày nào? | [TTS Manager](https://giakhanh22102004abcd-cmyk.github.io/#du-an-intern) dừng đếm ở ngày nghỉ thực tế. Sau khi sửa, ba phiên bản khớp với bộ tính độc lập trên **20.000 tình huống giả lập**. | [Mã nguồn](https://github.com/giakhanh22102004abcd-cmyk/D-n-HR-Hoanh-) |
| Quy định cần tìm nằm ở trang nào? | [Khánh AI Notebook](https://giakhanh22102004abcd-cmyk.github.io/#du-an-pdf) tra cứu từng tệp PDF có lớp chữ. Hệ thống mở đúng mục ở vị trí đầu cho **25/26 câu hỏi theo tên mục**. | [Mã nguồn](https://github.com/giakhanh22102004abcd-cmyk/aio-main-) |

**Phần tôi trực tiếp phụ trách.** Với TTS Manager, tôi nhận yêu cầu từ nhân sự, phân tích cách đếm buổi trên Google Sheets và thiết kế luồng đồng bộ. Bản cũ tính thừa buổi trong 379 tình huống giả lập. Tôi dùng công cụ AI hỗ trợ viết mã và dùng bộ tính Python độc lập để đối chiếu kết quả trên web, ứng dụng máy tính và Apps Script. [Xem kết quả trước và sau khi sửa](https://github.com/giakhanh22102004abcd-cmyk/D-n-HR-Hoanh-/blob/5ffd35931f748595f1c2be519a29f9c43e0cb39d/kiem-chung/KET-QUA.md).

## Nên kiểm tra cây và tổ ong nào trước?

Trong [mô hình vườn sầu riêng](https://giakhanh22102004abcd-cmyk.github.io/#mo-hinh), camera hướng về tán cây, còn micro đặt ở cửa tổ ong. Hai dự án minh họa cách dùng ảnh để nhận diện dấu hiệu trên cây và âm thanh để chọn tổ cần kiểm tra.

- **Ảnh cây.** [ConvNeXt-Tiny](https://github.com/giakhanh22102004abcd-cmyk/durian-leaf-disease-classification) phân loại đúng **2.569/2.637 ảnh kiểm thử (97,4%)**. Cả bốn nguồn ảnh đều có mặt trong tập huấn luyện. [Cần kiểm tra thêm ở vườn mới](https://giakhanh22102004abcd-cmyk.github.io/#du-an-leaf).
- **Tiếng ong.** [Nghe Tổ](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification) gộp điểm trong 24 giờ. AUROC đạt **0,81** khi giữ riêng từng tổ và **0,59** khi giữ riêng cả đợt lấy ong chúa. [Cách chia dữ liệu ảnh hưởng đến kết quả ra sao?](https://giakhanh22102004abcd-cmyk.github.io/#du-an-hive)

## Dự báo và nghiên cứu

| Dự án | Kết quả và giới hạn | Tài liệu |
| --- | --- | --- |
| [Dự báo doanh thu bán lẻ](https://giakhanh22102004abcd-cmyk.github.io/#du-an-retail) | Sai số tuyệt đối trung bình theo ngày giảm **23,0–24,4%** so với cách dùng doanh thu cùng ngày năm trước. Ba kỳ kiểm định có ngày trùng nhau. | [Mã nguồn](https://github.com/giakhanh22102004abcd-cmyk/Retail-Analytics-Forecasting-main) |
| [Stroke Risk Explainer](https://giakhanh22102004abcd-cmyk.github.io/#du-an-health) | Trong 162.637 hồ sơ năm 2025, **5.125/6.396** người tự khai từng đột quỵ đạt ngưỡng điểm 3,5%. Kết quả chưa áp trọng số khảo sát. TreeSHAP giải thích điểm mô hình. Nghiên cứu không dùng để chẩn đoán hay dự báo đột quỵ. | [Mã nguồn](https://github.com/giakhanh22102004abcd-cmyk/stroke-risk-explainer) · [Nguồn](https://github.com/giakhanh22102004abcd-cmyk/stroke-risk-explainer/blob/main/NGUON.md) |
| [YOLO11](https://giakhanh22102004abcd-cmyk.github.io/#du-an-yolo) | Bài thực hành phát hiện người và vùng đầu để minh họa khoảng cách tương đối. Chưa công bố kho mã, tập kiểm thử hay sai số. | [Bài thực hành trên Notion](https://app.notion.com/p/YOLO11-ph-t-hi-n-ng-i-v-u-9229a2d45069824bb3a48124e712a372) |

## Kinh nghiệm và kỹ năng

- **B Productions · Từ 11/2026.** Tôi phân công và đánh giá công việc của nhóm AI, đồng bộ Google Sheets với Notion và xây dựng quy trình duyệt từng cảnh video.
- **FPT U AI & Robotics Challenge · 2025.** Tôi phụ trách ban Mentor, đào tạo cố vấn và hướng dẫn các đội thi THPT.
- **Học máy và ứng dụng.** Tôi xây dựng mô hình bằng Python, PyTorch, scikit-learn và LightGBM. Tôi dùng Flask, FastAPI và PostgreSQL cho ứng dụng, JavaScript và Google Apps Script để đồng bộ dữ liệu.

[Học vấn và chứng chỉ](https://app.notion.com/p/Ch-ng-ch-1f69a2d4506983ffad7b81a46f72cde3) · [Kinh nghiệm và kỹ năng](https://giakhanh22102004abcd-cmyk.github.io/#ve-toi)

**Bạn cần tự động hóa bước nào?** Hãy mô tả dữ liệu đầu vào, kết quả cần nhận và trường hợp dễ sai nhất. [Trao đổi dự án hoặc hẹn phỏng vấn](https://giakhanh22102004abcd-cmyk.github.io/#lien-he).
