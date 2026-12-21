<a href="https://giakhanh22102004abcd-cmyk.github.io/#mo-hinh"><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/cover/orchard-cover.png">
  <img width="100%" src="assets/cover/orchard-loop.gif" alt="A bee visits durian blossoms above a misty valley. Open the interactive orchard.">
</picture></a>

# Đặng Gia Khánh

I’m looking for an **AI engineering internship**. I’m in my final year studying artificial intelligence at **FPT University in Da Nang, Vietnam**, and expect to graduate in September 2027.

<a href="https://giakhanh22102004abcd-cmyk.github.io/">Portfolio</a> · <a href="https://giakhanh22102004abcd-cmyk.github.io/assets/Dang-Gia-Khanh-CV.pdf?v=9">CV (VI)</a> · <a href="https://giakhanh22102004abcd-cmyk.github.io/bio/">Contact</a> · <a href="https://github.com/giakhanh22102004abcd-cmyk/giakhanh22102004abcd-cmyk/blob/main/README.md">Tiếng&nbsp;Việt</a>

I lead the AI team at **B Productions**. I coordinate two team members and designed a seven-step video production workflow. We built four tools for timekeeping, internship scheduling, document search and video review.

## Selected AI projects

### [Durian disease classification](https://github.com/giakhanh22102004abcd-cmyk/durian-leaf-disease-classification) · When should the app ask for a new photo?

*Student team lead at FPT · PyTorch, ConvNeXt-Tiny, FastAPI*

We fine-tuned ConvNeXt-Tiny to distinguish 16 tree conditions. It classified **2,569 of 2,637 test images correctly (97.4%)**. At a confidence threshold of 0.76, the app requested 52 retakes. All four sources appear in both training and test sets, so performance in a new orchard remains an open question.

[Run on CPU](https://github.com/giakhanh22102004abcd-cmyk/durian-leaf-disease-classification#chạy-thử-trên-cpu) · [Training](https://github.com/giakhanh22102004abcd-cmyk/durian-leaf-disease-classification/blob/094d94c8680d4cbdda1e5016556e8be9fa9b2bb6/scripts/08_more_data.py#L96-L132) · [Image API](https://github.com/giakhanh22102004abcd-cmyk/durian-leaf-disease-classification/blob/094d94c8680d4cbdda1e5016556e8be9fa9b2bb6/src/durian_leaf/serve/api.py#L110) · [Results by source](https://github.com/giakhanh22102004abcd-cmyk/durian-leaf-disease-classification/blob/094d94c8680d4cbdda1e5016556e8be9fa9b2bb6/models/durian_v3.json)

### [Khánh AI Notebook](https://github.com/giakhanh22102004abcd-cmyk/aio-main-) · Searching PDFs with page references

*Team lead · Python, PyMuPDF, BM25, Streamlit*

We evaluated retrieval on 83 questions we labeled ourselves. The first result matched the requested section in **25 of 26 title searches**. For natural language questions, **12 of 20** had a relevant passage in the top five.

[Run evaluation](https://github.com/giakhanh22102004abcd-cmyk/aio-main-#đo-lại) · [BM25 ranking](https://github.com/giakhanh22102004abcd-cmyk/aio-main-/blob/e7ed545b3ad53ba7f7ed17da00a4286c1adb9bd4/ai_notebook/pdf/search.py#L184-L260) · [Results by query type](https://github.com/giakhanh22102004abcd-cmyk/aio-main-/blob/e7ed545b3ad53ba7f7ed17da00a4286c1adb9bd4/docs/BENCHMARK.md#L40-L51) · [Failed query](https://github.com/giakhanh22102004abcd-cmyk/aio-main-/blob/e7ed545b3ad53ba7f7ed17da00a4286c1adb9bd4/docs/BENCHMARK.md#L108)

### [Nghe Tổ](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification) · Detecting signs of queen loss in hive audio

*Student team lead at FPT · Python, scikit-learn*

We combined logistic regression and random forests to analyze **118 hours of audio from four hives**. The goal was to help beekeepers decide which hive to inspect first. We used each hive’s first 12 hours as a baseline and averaged scores over a rolling 24-hour window.

- Holding out one hive at a time gave an [AUROC of 0.81](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification/blob/4711ecf91bba69c08fac63520215ba71c43f4db8/reports/final.json#L28-L36).
- Holding out an entire queen removal event lowered [AUROC to 0.59](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification/blob/4711ecf91bba69c08fac63520215ba71c43f4db8/reports/final.json#L419-L427).

With only two removal events, we can’t yet tell how well the model would work at another apiary.

[Explore 29 recordings](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification#sổ-theo-dõi-trên-web) · [Compare all three evaluation splits](https://github.com/giakhanh22102004abcd-cmyk/beehive-audio-classification/blob/main/scripts/summarize_auroc.py)

## Software at B Productions

<details>
<summary>AttendSift AI · Resolving ambiguous names on timesheets</summary>

### [AttendSift AI](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI) · Turning Chatwork messages into timesheets

*Team lead · Python, Flask, PostgreSQL*

How should a timesheet handle two employees named Quân? Our [regression test](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI/blob/8e283a26d2b0e8a7f78453306e3547b2d151356e/tests/test_public_regressions.py#L26-L47) shows how the tool handles two lines in the same message.

- `Minh Quân + Đức Quân OT 2h` → Credit each person with two hours.
- `Quân OT 1h` → Flag the entry for HR and keep the original message available for review.

The [October 21, 2026 test report](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI/blob/8e283a26d2b0e8a7f78453306e3547b2d151356e/docs/verification/chamcongmautrang-2026-10-21-phan-loai.json#L6-L7) records 542 tests passed and one skipped.

</details>

<details>
<summary>TTS Manager · Fixing 379 overcounts in 20,000 simulations</summary>

### [TTS Manager](https://github.com/giakhanh22102004abcd-cmyk/D-n-HR-Hoanh-) · Counting shifts when an intern leaves early

*Project lead · JavaScript, Google Apps Script, Go*

The tool could credit an intern with all 88 required shifts once the scheduled end date passed, even if they had left early. I changed it to count shifts only through the intern’s actual last day.

Across **20,000 simulated schedules**, [overcounts fell from 379 to zero](https://github.com/giakhanh22102004abcd-cmyk/D-n-HR-Hoanh-/blob/5ffd35931f748595f1c2be519a29f9c43e0cb39d/kiem-chung/KET-QUA.md?plain=1#L22-L33). The web, desktop and Apps Script versions all matched an independent Python calculation.

</details>

## Other projects and coursework

- [AI-bproduction](https://github.com/giakhanh22102004abcd-cmyk/AI-bproduction) uses Gemini, Veo and FFmpeg to produce videos. Editors [review each scene](https://github.com/giakhanh22102004abcd-cmyk/AI-bproduction/blob/4c1ca89ab066fd58da860c2cbcf33f0852aa7012/OpenMontage/workshop/quality.py) before export.
- [Retail forecasting](https://github.com/giakhanh22102004abcd-cmyk/Retail-Analytics-Forecasting-main) reduced [daily MAE by 23.0–24.4%](https://github.com/giakhanh22102004abcd-cmyk/Retail-Analytics-Forecasting-main/blob/d44c0d1d7171113689b00529c1f51b60c1af7402/outputs/backtest/backtest_metrics.csv) against a prior-year baseline across three overlapping backtests.
- [Stroke Risk Explainer](https://github.com/giakhanh22102004abcd-cmyk/stroke-risk-explainer) uses TreeSHAP to explain LightGBM scores on survey data about self-reported stroke history.
- [YOLO11 exercise](https://giakhanh22102004abcd-cmyk.github.io/#du-an-yolo) uses the size of person and head detections to estimate relative distance in an image.

[Browse all projects](https://giakhanh22102004abcd-cmyk.github.io/#du-an) · [Evidence and evaluation notes](https://github.com/giakhanh22102004abcd-cmyk/giakhanh22102004abcd-cmyk.github.io/blob/main/KIEM-CHUNG.md)

## Mentoring

I led the mentoring team for the **2025 FPT U AI & Robotics Challenge**. A high school team I coached placed first in the AI round across five participating campuses.

## Contact

[khanhdgqe180087@fpt.edu.vn](mailto:khanhdgqe180087@fpt.edu.vn) · [Single-column CV (Vietnamese)](https://giakhanh22102004abcd-cmyk.github.io/assets/Dang-Gia-Khanh-CV-ATS.pdf?v=9) · [Background](https://giakhanh22102004abcd-cmyk.github.io/#ve-toi)
