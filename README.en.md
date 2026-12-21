<img width="100%" src="assets/hive.svg" alt="Đặng Gia Khánh · Seeking an AI engineering internship · Đà Nẵng">

<p align="center">
  <a href="https://giakhanh22102004abcd-cmyk.github.io/">Portfolio</a> ·
  <a href="https://giakhanh22102004abcd-cmyk.github.io/assets/Dang-Gia-Khanh-CV.pdf?v=8">CV (VI)</a> ·
  <a href="https://giakhanh22102004abcd-cmyk.github.io/bio/">Contact</a> ·
  <a href="https://github.com/giakhanh22102004abcd-cmyk/giakhanh22102004abcd-cmyk/blob/main/README.md">Tiếng&nbsp;Việt</a>
</p>

I’m **Đặng Gia Khánh**, and I’m looking for an **AI engineering internship**. I’m in my final year studying artificial intelligence at **FPT University in Da Nang, Vietnam**, and expect to graduate in September 2027.

I lead the AI team at **B Productions**. We’ve built four tools that help our colleagues check timesheets, track internship schedules, search documents and review videos scene by scene.

<img width="100%" src="assets/stack.svg" alt="Python, scikit-learn, Flask, PostgreSQL, JavaScript, Google Apps Script, Go">

## `$ ls projects/` · Selected projects

<img width="100%" src="assets/results-en.svg" alt="Evaluation results for the three projects below">

### [Nghe Tổ](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification) · Which hive needs attention first?

*Student team lead at FPT · Python, scikit-learn*

We analyzed **118 hours of audio from four hives** for signs of queen loss. The model scored [0.81 AUROC](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification/blob/4711ecf91bba69c08fac63520215ba71c43f4db8/reports/final.json#L28-L36) when we held out one hive at a time. When we held out an entire queen removal event, [AUROC fell to 0.59](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification/blob/4711ecf91bba69c08fac63520215ba71c43f4db8/reports/final.json#L419-L427). With only two events in the dataset, we need more recordings to tell how well the model would work at another apiary.

<details>
<summary>How we set a baseline for each hive</summary>

We used each hive’s first 12 hours as its baseline and averaged the model’s scores over a rolling 24-hour window.

</details>

### [AttendSift AI](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI) · Which Quân worked overtime?

*Team lead · Python, Flask, PostgreSQL*

When an overtime entry only says “Quân”, AttendSift flags the original message for HR review. The [October 21, 2026 test report](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI/blob/8e283a26d2b0e8a7f78453306e3547b2d151356e/docs/verification/chamcongmautrang-2026-10-21-phan-loai.json#L6-L7) records 542 tests passed and one skipped.

<details>
<summary>How the tool handles ambiguous names in Chatwork</summary>

In [this regression test](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI/blob/8e283a26d2b0e8a7f78453306e3547b2d151356e/tests/test_public_regressions.py#L26-L47), two employees share the given name Quân. Here’s how the tool handles two lines from a single Chatwork message.

- `Minh Quân + Đức Quân OT 2h` → Credit each person with two hours.
- `Quân OT 1h` → Flag the entry for HR and keep the original message available for review.

</details>

### [TTS Manager](https://github.com/giakhanh22102004abcd-cmyk/D-n-HR-Hoanh-) · Counting shifts for interns who leave early

*Project lead · JavaScript, Google Apps Script, Go*

Across the same **20,000 simulated schedules**, the number of overcounts [fell from 379 to zero](https://github.com/giakhanh22102004abcd-cmyk/D-n-HR-Hoanh-/blob/5ffd35931f748595f1c2be519a29f9c43e0cb39d/kiem-chung/KET-QUA.md?plain=1#L22-L33). The web, desktop and Apps Script implementations all matched an independent Python calculation.

<details>
<summary>Why the tool overcounted shifts</summary>

Once an internship’s planned end date passed, the tool could credit an intern with every required shift even if they had left early. I changed the calculation to stop at each intern’s actual last day.

</details>

<details>
<summary><strong>Five more projects and a vision exercise</strong></summary>

- [Khánh AI Notebook](https://github.com/giakhanh22102004abcd-cmyk/aio-main-) ranks passages with BM25 and links each result back to its source PDF page.
- [AI-bproduction](https://github.com/giakhanh22102004abcd-cmyk/AI-bproduction) keeps product photos separate from visual references so editors can review each scene before export.
- [Durian tree classification](https://github.com/giakhanh22102004abcd-cmyk/durian-leaf-disease-classification) uses ConvNeXt-Tiny to classify images of leaves, fruit, branches and trunks.
- [Retail forecasting](https://github.com/giakhanh22102004abcd-cmyk/Retail-Analytics-Forecasting-main) compares daily revenue forecasts against a baseline that uses sales on the same date a year earlier.
- [Stroke Risk Explainer](https://github.com/giakhanh22102004abcd-cmyk/stroke-risk-explainer) uses TreeSHAP to explain model scores on survey data about self-reported stroke history.
- [YOLO11 exercise](https://giakhanh22102004abcd-cmyk.github.io/#du-an-yolo) uses the size of person and head detections to estimate relative distance in an image.

[Browse all projects](https://giakhanh22102004abcd-cmyk.github.io/#du-an) · [Evidence and evaluation notes](https://github.com/giakhanh22102004abcd-cmyk/giakhanh22102004abcd-cmyk.github.io/blob/main/KIEM-CHUNG.md)

</details>

## `$ git log` · Mentoring

I led the mentoring team for the **2025 FPT U AI & Robotics Challenge**. A high school team I coached placed first in the AI round across five participating campuses.

**Contact** · [khanhdgqe180087@fpt.edu.vn](mailto:khanhdgqe180087@fpt.edu.vn) · [Single-column CV (Vietnamese)](https://giakhanh22102004abcd-cmyk.github.io/assets/Dang-Gia-Khanh-CV-ATS.pdf?v=8) · [Background](https://giakhanh22102004abcd-cmyk.github.io/#ve-toi)
<a href="https://giakhanh22102004abcd-cmyk.github.io/#mo-hinh"><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/cover/orchard-cover.png">
  <img width="100%" src="assets/cover/orchard-loop.gif" alt="A bee visits durian blossoms above a misty valley. Open the interactive orchard.">
</picture></a>
