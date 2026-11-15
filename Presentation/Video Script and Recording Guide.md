# Face-Cam Walkthrough: Video Script & Recording Guide

**Target length:** 11–13 minutes · **Format:** screen recording with your face in a corner · **Tool:** OBS Studio (free)

The brief asks the video to cover: objectives, cleaning, analysis, modeling, a **live demo of the dashboard**, and the **AI-generated insights**. The timeline below covers all of them. The words to say are also in the speaker notes of `Telecom Churn Analytics.pptx` (View → Notes), so you can read them while presenting.

---

## Part A: Before you record (10 minutes)

1. Open these windows and arrange them so you can switch quickly (Alt+Tab):
   - `Presentation/Telecom Churn Analytics.pptx` in PowerPoint (start in **Slide Show** mode with **Presenter View**, so the notes stay on your laptop screen only if you have two screens; with one screen, keep the notes on paper or a phone).
   - `Power BI/Telecom Churn Dashboard.pbip` in Power BI Desktop. Click **Refresh** once, close the Filters/Visualizations/Data panes (View → uncheck them, or the » arrows) so the canvas is large, and go to the **Overview** page.
   - VS Code with `Notebooks/01_data_cleaning.ipynb` open (you will scroll it for ~30 seconds).
2. Close everything else (chat apps, notifications: Windows Focus Assist **on**).
3. Practise the dashboard demo once (Part C, minute 7–10). Remember: in Power BI Desktop, hold **Ctrl** while clicking the page buttons in the header, or use the page tabs at the bottom.
4. Sit facing a window or a lamp (light in front of you, not behind). Camera at eye level.

---

## Part B: OBS Studio setup (one time, ~10 minutes)

1. Download and install **OBS Studio** from <https://obsproject.com>. On first start, choose **"Optimize just for recording"** in the Auto-Configuration Wizard, resolution **1920×1080**, **30 FPS**.
2. **Settings → Output** (Output Mode: Simple):
   - Recording Quality: **High Quality, Medium File Size**
   - Recording Format: **MPEG-4 (.mp4)** (or Fragmented MP4 if offered: safer if OBS crashes)
   - Encoder: **Hardware (NVENC)** (you have an NVIDIA GPU); otherwise x264
   - Recording Path: e.g. `F:\Data Analysis\Digital Hub\Final Project\Telecom Churn Analysis\Presentation`
3. **Settings → Video:** Base and Output resolution **1920×1080**, FPS **30**.
4. **Settings → Audio:** Mic/Auxiliary Audio = your microphone. Desktop Audio can be **Disabled** (no system sounds needed).
5. **Settings → Hotkeys:** set *Start Recording* = **Ctrl+Shift+R**, *Stop Recording* = **Ctrl+Shift+S**, *Pause* = **Ctrl+Shift+P**.
6. Build one scene called **"Screen + Face"** (Sources box → **+**):
   - **Display Capture** → choose your monitor. This shows PowerPoint, Power BI and VS Code as you switch between them.
   - **Video Capture Device** → your webcam, 1280×720. Drag it to the **bottom-right corner**, about 1/5 of the screen width. Right-click → **Transform → Edit Transform** to place it exactly.
   - Optional: right-click the webcam → **Filters → + Image Mask/Blend** with a rounded-corner mask, or just add a thin white border with a **Color Source** behind it.
   - Make sure the webcam does not cover important content: on the dashboard, the bottom-right corner is the end of a chart, so it is safe. If needed, move it to the bottom-left during the dashboard part.
7. **Microphone check:** in the Audio Mixer, speak normally: the bar should peak in the **yellow** zone, not red. Right-click the mic → **Filters → + Noise Suppression (RNNoise)**.
8. Record a **20-second test**, play it back (File → Show Recordings), and check sound, webcam position and readability of text.

---

## Part C: The script (timeline)

| Time | Screen | What to say (summary; full text in the slide notes) |
|---|---|---|
| **0:00–0:45** | Slide 1 (title) | Introduce yourself and the project: 7,043 customers of a California telecom company; three questions: who leaves, why, and what to do. Name the workflow: cleaning → EDA → 5 models → AI insights → Power BI. |
| **0:45–1:30** | Slide 2 (the problem) | 28.4% churn, 1,869 customers, $139K of monthly revenue (31.9%), about $1.67M a year. The goal: explain and predict churn. |
| **1:30–2:15** | Slide 3 (workflow) | Six steps and the tools for each. Every phase is a notebook, the dashboard reads their outputs. AI assisted every step; every suggestion was checked in the data. |
| **2:15–3:30** | Slide 4 (cleaning) → **switch to VS Code** for 30 s | 30,849 missing values were structural (proved, then filled); 120 negative charges recalculated; IQR outliers capped or turned into flags; 15 features; 27 logged actions. In VS Code, scroll `01_data_cleaning.ipynb` to the **missing-values pattern check** and the **cleaning log** at the end. |
| **3:30–4:15** | Slide 5 (contract) | Month-to-month 51.7% vs 2.6% two-year: 20× more likely to leave; 87% of the lost revenue. |
| **4:15–4:50** | Slide 6 (tenure) | 77% of customers in their first 6 months left; under 10% after four years. |
| **4:50–5:25** | Slide 7 (segment) | Month-to-month **fiber** customers churn at 61.6%: the target segment. |
| **5:25–6:00** | Slides 8–9 (reasons, add-ons) | Competitors cause 45% of churn; San Diego 66.5%. Online Security / Tech Support cut churn from ~45% to ~15%. |
| **6:00–7:00** | Slides 10–11 (models, caveat) | Five models; baseline 71.6%; Random Forest 86.9%, ROC-AUC 0.924, CV 87.5%; confusion matrix 898/46/127/247. Linear Regression used with a 0.5 threshold. The tenure 1–3 months trap and the fair test (86.2% vs 78.8%). |
| **7:00–7:20** | Slide 12 (call list) | 143 active high-risk customers, $12,360/month. "Let me show you this live in Power BI." |
| **7:20–10:00** | **Power BI live demo** (see the click-by-click below) | |
| **10:00–11:00** | AI Insights page in Power BI, then `AI Insights/ai_insights.md` | Explain the AI part: the automatic insight engine ranked every segment by excess churners and wrote the sentences from the data; the Generative AI (Claude) narrative wrote the summary and recommendations, with every number inserted from the calculations; and the AI assistance log. |
| **11:00–12:00** | Slide 15 (recommendations) | The eight actions; the month-to-month scenario: a 20% cut keeps ~$24K/month. |
| **12:00–12:30** | Slide 16 (conclusion) | Churn is concentrated, predictable and fixable. Thank the viewer. |

### Live demo, click by click (minute 7:20–10:00)

1. **Overview page.** Point at the KPI cards, then the **Model Accuracy card**: "86.9%, Random Forest, +15.3 points over the baseline." Open the **Contract** slicer → select **Month-to-Month**: every visual updates (churn rate jumps to 51.7%). Clear the slicer.
2. **Churn Drivers page.** On "Churn Rate: Contract > Internet Type > Offer", click the **down-arrow (drill mode)** in the visual header, then click the **Month-to-Month** bar: it drills to internet types (Fiber Optic highest). Drill up again. Point at the **heatmap**: 61.6% in the darkest cell. Point at the add-on chart (orange = without, blue = with).
3. **Why Customers Leave page.** Drill from **Competitor** into the detailed reasons. Show San Diego at the top of the cities table.
4. **Model Performance page.** Open the **Model** slicer and select **SVM**: the accuracy card changes to 85.2% and the confusion matrix updates; the SVM bar turns orange. Select **Random Forest** again (or clear the slicer). Read the "How to read these results" box: baseline and the data caveat.
5. **Risk Explorer page.** Point at 143 high-risk active customers and $12K at risk. Scroll the **call list**: "these are the customers the retention team should call first, sorted by churn probability." Optionally set the **Internet Type** slicer to Fiber Optic.

---

## Part D: Recording tips

- Record in **2–3 parts** if easier (Pause hotkey between parts); you can join them in any video editor (Clipchamp is built into Windows).
- Speak a little slower than normal; pause one second after each slide change.
- Move the mouse slowly and point at what you talk about.
- If you make a mistake, pause for 2 seconds and repeat the sentence; cut it later.
- After recording: watch it once fully. Check the first 10 seconds (audio starts properly) and the last 10 seconds.
- Export/keep as **MP4, 1080p**. Name it `Telecom Churn Analytics - Walkthrough.mp4`.

## Final submission checklist

- [ ] Cleaned dataset: `Cleaned Data/telecom_churn_clean.csv` + `cleaning_log.csv`
- [ ] Exploratory analysis & visualisations: `Notebooks/02_eda.ipynb` + `Figures/`
- [ ] Predictive model with evaluation metrics: `Notebooks/03_modeling.ipynb`, `Cleaned Data/model_comparison.csv`, `Models/churn_model.joblib`
- [ ] Interactive dashboard: `Power BI/Telecom Churn Dashboard.pbip` (+ screenshots in `Figures/dashboard/`)
- [ ] AI-generated insights & summary: `Notebooks/04_ai_insights.ipynb`, `AI Insights/ai_insights.md`
- [ ] Face-cam walkthrough video (MP4)
- [ ] Slide deck: `Presentation/Telecom Churn Analytics.pptx`
