<div align="center">

<img src="assets/photos/portrait.jpg" width="170" alt="Đặng Gia Khánh" />

# ĐẶNG GIA KHÁNH

**AI Engineer Intern · I turn messy, manual work into AI tools people actually use**<br/>
Bachelor of Artificial Intelligence, FPT University Da Nang (expected 2027)

<a href="mailto:giakhanh22102004abcd@gmail.com"><img src="assets/cta/email.svg" height="60" alt="Gửi email cho em"></a>
<a href="https://www.notion.so/42dadf769ce081a686d3ee6a6cf07eb4"><img src="assets/cta/notion.svg" height="60" alt="Case study trên Notion"></a>
<a href="Dang-Gia-Khanh-Portfolio.pdf"><img src="assets/cta/pdf.svg" height="60" alt="Tải Portfolio PDF"></a>

</div>

---

<div align="center">

| **3** | **Top 1 / 5** | **0.8052** | **55** |
|:---:|:---:|:---:|:---:|
| tools with real users | campuses, AI round, team I led | Macro-F1, where a small model beat ViT | courses learned on my own |

</div>

---

I have followed generative AI since its early days, trying and learning many kinds of it: language models, image generation, video generation and voice. I test each new tool, then bring what actually works into my projects and my weekly ad-video work.

## The story in five chapters

### 1 · The spreadsheet nobody could read

Our HR colleague tracked every intern in one long Google Sheet. To answer three questions she had to scroll through it by hand: *who is finishing soon, how many sessions are left, whose profile is missing a school or major?*

I led the team that built **TTS Manager**. It syncs both ways with her Sheet, counts the 88 sessions automatically, lists who ends soon and who has missing data, and forecasts staffing 12 weeks ahead. She keeps working in her Sheet; the app does the scanning.

<img src="assets/photos/hr-dashboard.jpg" width="100%" alt="TTS Manager dashboard" /><br/>
<sub>Dashboard with sample data, no company data · [Source code](https://github.com/giakhanh22102004abcd-cmyk/D-n-HR-Hoanh-)</sub>

### 2 · Hundreds of chat messages a day, one monthly timesheet

Every day, many people post check-ins, leave notices, late arrivals and overtime in Chatwork. Nobody can keep track of all of it by hand, and at the end of the month it was hard to say exactly why someone's hours went up or down.

**AttendSift AI** gathers every message from the first to the last day of the month and turns it into one clear picture: hours worked, overtime, leave that is deducted, extra hours that are added, for both collaborators and official staff. Every added or deducted hour comes with its reason and a link back to the original message, so payroll can check it in seconds.

An LLM reads the messages, but it never has the last word: rules check every record, and unclear cases go to a person instead of being guessed. The output is a 5-sheet Excel file, backed by **542 automated tests**.
[Source code](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI)

### 3 · One link instead of a hundred messages

Every ad client wants something different, and the popular video formats keep multiplying. Collecting the brief used to mean long back-and-forth chats, and AI video models often drew the client's product wrong.

With **AI-bproduction**, the business just sends the client one web link. The client browses sample videos, picks one of 9 popular formats and fills in a questionnaire made for that format, in Vietnamese, Japanese or English, with real product photos. The request flows straight into the production studio, the AI video is generated automatically with Gemini and Veo, and each segment can be fine-tuned on its own before delivery, so one weak shot never means redoing the whole film. 32 prompt checks run before any paid call.
[Source code](https://github.com/giakhanh22102004abcd-cmyk/AI-bproduction)

### 4 · When the biggest model lost

Our task: listen to a beehive and tell what state the hive is in. The obvious move was to fine-tune the biggest model available, a Vision Transformer, on Log-Mel spectrograms.

We compared three routes instead: end-to-end deep learning (ViT, EfficientNet, RegNet), a hybrid (pretrained CNN features + LightGBM/SVM), and an ensemble. **The hybrid won, with Macro-F1 0.8052.** With moderate data, a large model memorises; a CNN that extracts patterns plus a gradient-boosted classifier that decides was more stable.

> Lesson I carry into every project: the most complex model is not always the best. How you represent the data, and which metric you trust, decide the result.

<img src="assets/photos/kaggle-beehive.jpg" width="300" alt="Presenting the beehive results" /><br/>
<sub>Presenting our results · code is being cleaned up for release</sub>

### 5 · Teaching other people

At **FPTU AI & Robotics Challenge 2025** I was Head of Mentors at FPT University Da Nang. I trained the campus mentors, who then coached high-school teams in the Generative AI round. I also served on the organizing committee (certified), refereed the Robotics round, and gave the mechanical talk at the bootcamp.

The team I led won the **Rising Potential Award** and ranked first of 5 campuses in the AI round; a team I guided took **Third Prize**. In their public post, the team wrote that I was *“extremely serious, careful and precise when working”*.

<table>
<tr>
<td width="25%"><img src="assets/photos/c/btc-certificate.jpg" width="100%" alt="Organizer certificate" /></td>
<td width="25%"><img src="assets/photos/c/referee.jpg" width="100%" alt="Referee" /></td>
<td width="25%"><img src="assets/photos/c/third-prize-story.jpg" width="100%" alt="Third prize" /></td>
<td width="25%"><img src="assets/photos/c/arena.jpg" width="100%" alt="Arena" /></td>
</tr>
</table>

---

## Stories I'd be glad to walk you through

| Topic | Where to read more |
|---|---|
| Why LightGBM on CNN features beat a fine-tuned ViT on bee sounds | Chapter 4 · Beehive project |
| How to keep an LLM from inventing attendance records | Chapter 2 · AttendSift AI |
| How to catch a bad AI video prompt *before* paying for the generation | Chapter 3 · [AI-bproduction](https://github.com/giakhanh22102004abcd-cmyk/AI-bproduction) |
| Finding 80% of stroke cases when only 4.87% of the data is positive | [Stroke Risk Explainer](https://github.com/giakhanh22102004abcd-cmyk/stroke-risk-explainer): AUC-PR, recall, SHAP |
| Why a forecast should be validated over time, not with a random split | [Retail Forecasting](https://github.com/giakhanh22102004abcd-cmyk/Retail-Analytics-Forecasting-main): rolling backtest, +17.7% |

I would be happy to run a live demo of any project you would like to see.

<div align="center">
<a href="mailto:giakhanh22102004abcd@gmail.com?subject=Demo%20request"><img src="assets/cta/email.svg" height="60" alt="Gửi email cho em"></a>
</div>

---

## All 9 projects

I was team lead on every one: planning and tracking the work, choosing the approach, comparing models, building with AI coding tools and checking the results with tests.

| # | Project | Problem it answers | Key result | Code |
|---|---|---|---|---|
| 01 | **Stroke Risk Explainer** | Stroke risk when only 4.87% of patients are positive | ROC-AUC **0.833**, recall **80%** | [repo](https://github.com/giakhanh22102004abcd-cmyk/stroke-risk-explainer) |
| 02 | **Beehive Audio Classification** | Hive state from sound alone | Macro-F1 **0.8052** | soon |
| 03 | **Retail Revenue Forecasting** | Daily revenue and cost of goods for 548 days | **+17.7%** revenue, R² **0.787** | [repo](https://github.com/giakhanh22102004abcd-cmyk/Retail-Analytics-Forecasting-main) |
| 04 | **Durian Leaf Disease** | 6 classes, ~2,559 images, no deep learning | F1 **0.82** | soon |
| 05 | **YOLO11 Human & Head Detection** | Detect people and estimate near / medium / far | Pipeline used as Computer Vision course material | soon |
| 06 | **Khánh AI Notebook** | Search lecture PDFs without losing their structure | **95.6%** test coverage, ~4 ms search | [repo](https://github.com/giakhanh22102004abcd-cmyk/aio-main-) |
| 07 | **AI-bproduction** | One link for the client; AI video generated and fine-tuned shot by shot | 32 prompt checks before paid calls | [repo](https://github.com/giakhanh22102004abcd-cmyk/AI-bproduction) |
| 08 | **AttendSift AI** | Monthly timesheet, overtime and leave from daily chat messages | **542** tests passing | [repo](https://github.com/giakhanh22102004abcd-cmyk/AttendSift-AI) |
| 09 | **TTS Manager** | Intern tracking for HR from a Google Sheet | 88-session engine, 12-week forecast | [repo](https://github.com/giakhanh22102004abcd-cmyk/D-n-HR-Hoanh-) |

<table>
<tr>
<td width="50%"><img src="assets/photos/c/yolo-output.jpg" width="100%" alt="YOLO11 output" /><br/><sub>Real YOLO11 output: person boxes with confidence</sub></td>
<td width="50%"><img src="assets/photos/c/retail-forecast-chart.jpg" width="100%" alt="Retail forecast" /><br/><sub>Real forecast for the first 23 days of 2023</sub></td>
</tr>
</table>

---

## Learned properly, then used for real

| Area | Where I learned it | Where I used it |
|---|---|---|
| Math for ML | Mathematics for Machine Learning · Imperial College London | PCA for durian leaves, model comparison for beehive audio |
| Machine learning | Machine Learning With Big Data · UC San Diego; AI VIETNAM AIO-2026 (1000/1000) | LightGBM for retail, stroke and beehive |
| Big data | Big Data Specialization, 6 courses · UC San Diego | A full month of chat messages in AttendSift AI |
| Generative AI | AI Foundations · IBM; AI For Everyone · DeepLearning.AI | LLM extraction, Gemini + Veo video pipeline |
| Responsible AI | Ethics in the Age of AI · LearnQuest; CertNexus Ethical Emerging Technologist | SHAP explanations, human review of unclear cases |
| Software engineering | IBM Full Stack Developer, 12 courses; SDLC · University of Minnesota | 542 tests, TTS Manager in daily use |
| Communication | Dynamic Public Speaking · University of Washington; Academic Skills · University of Sydney | Training mentors, presenting results |

<details>
<summary><b>All certificates: 55 courses, 12 programs</b></summary>

| Program | Provider | Courses | Completed |
|---|---|---|---|
| Big Data Specialization | UC San Diego | 6 | 11/2025 |
| Mathematics for Machine Learning | Imperial College London | 3 | 10/2024 |
| IBM Full Stack Software Developer | IBM | 12 | 06/2025 |
| AI Foundations for Everyone | IBM | 4 | 05/2024 |
| AI For Everyone | DeepLearning.AI | 1 | 07/2025 |
| XGBoost + Keras Tuner guided projects | Coursera | 2 | 10/2025 |
| Ethics in the Age of AI | LearnQuest | 4 | 11/2024 |
| CertNexus Certified Ethical Emerging Technologist | CertNexus | 6 | 11/2024 |
| Software Development Lifecycle | University of Minnesota | 4 | 03/2025 |
| Dynamic Public Speaking | University of Washington | 4 | 04/2023 |
| Academic Skills for University Success | University of Sydney | 5 | 01/2024 |
| Academic English | Tsinghua University | 4 | 04/2023 |

Also: AIO-2026 (920/1000, 1000/1000) · Second Prize, ICJS Hackathon · AIT Awards AI Competition 10/2025 · Leadership Training 2025.

</details>

<details>
<summary><b>More leadership: ambassador, Next Leader, science fair</b></summary>

- Next Leader 2025: ambassador and bus lead, led Gia Hoi High School to **First Prize**
- Open Day First Prize, 2023 and 2024 · FPT Quy Nhon student ambassador 2022–2023
- Organizing collaborator, FPTU Gen AI Day 2025 · exam proctor, IQ-GMAT math contest
- Science fair support, Le Khiet High School for the Gifted: **First Prize** at school level 2026–2027, selected for the provincial round

<table>
<tr>
<td width="50%"><img src="assets/photos/c/nextleader-crowd.jpg" width="100%" alt="Next Leader" /></td>
<td width="50%"><img src="assets/photos/c/giahoi-first.jpg" width="100%" alt="Gia Hoi First Prize" /></td>
</tr>
</table>

</details>

---

## Thank you for reading

I am looking for an **AI Engineer Intern** role and would love to hear from you. Just drop me an email, and I will reply with a one-page CV and my available times. In the interview, I am glad to demo whichever project you choose.

<div align="center">

<a href="mailto:giakhanh22102004abcd@gmail.com"><img src="assets/cta/email.svg" height="60" alt="Gửi email cho em"></a>
<a href="https://www.notion.so/42dadf769ce081a686d3ee6a6cf07eb4"><img src="assets/cta/notion.svg" height="60" alt="Case study trên Notion"></a>
<a href="Dang-Gia-Khanh-Portfolio.pdf"><img src="assets/cta/pdf.svg" height="60" alt="Tải Portfolio PDF"></a>

</div>

**[giakhanh22102004abcd@gmail.com](mailto:giakhanh22102004abcd@gmail.com)** · [Notion case studies](https://www.notion.so/42dadf769ce081a686d3ee6a6cf07eb4) · [Portfolio PDF](Dang-Gia-Khanh-Portfolio.pdf) · [Facebook](https://www.facebook.com/khanh.danggia.524) · Da Nang, Vietnam
