# 😴 Wearable Data and Sleep
 
### *What your tracker can (and can't) tell you about your night*
 
**A10 · BA777 Business Analytics Toolbox · Team 10 · Boston University Questrom**
Kavya · Emily · Melis · Kaiser · Vicky
 
🌙 **Live site:** [wearables-sleep.vercel.app](https://wearables-sleep.vercel.app/)
📊 **All 12 dashboards:** [Tableau Public](https://public.tableau.com/views/BA777_Team10_12_Dashboards/Q1SleepTiming)
📓 **Full analysis:** [`A10-Wearable-Data-And-Sleep.ipynb`](A10-Wearable-Data-And-Sleep.ipynb)
 
---
 
## 🏃‍♀️ The setup
 
We put two very different groups to bed and watched what happened, using their data:
 
| | 👟 Everyday Fitbit users | ⚽ Elite athletes |
|---|---|---|
| Who | 35 crowd-sourced volunteers | 21 elite female footballers |
| When | 2 months in 2016 | 17 nights each |
| Valid data | 1,687 user-days, 410 sleep nights | 302 valid nights |
| Device | Fitbit | REST research wrist sensor |
| Avg sleep | **434 min** | **496 min** |
 
Then we asked **12 questions**, all pointing at the same goal: *which habits are actually worth building a sleep feature around?*
 
---
 
## ⚡ TL;DR: the five things we learned
 
☕ **Coffee: it's the dose, not the clock.**
On days with more caffeine than usual, athletes slept **~52 min less**, and **13 of 17** slept less. Drinking it in the evening mostly just pushed bedtime ~23 min later.
 
🏟️ **Big game, short night.**
Match days cost **~72 min** of sleep compared with the day before a match.
 
🌝 **Enough sleep ≠ good timing.**
Athletes sleep plenty, but the average bedtime is **23:17** and **37%** of nights start after midnight.
 
🏋️ **"Work out harder, sleep better"? Not really.**
Higher-intensity days added only **~9 min** of sleep, and people reacted in opposite directions.
 
📝 **The best morning check-in is one question long.**
After a short night, only *"How well did you sleep?"* moved (**−13%**, 16 of 21 athletes). Fatigue, soreness, readiness and grip strength barely changed.
 
🛏️ **Bonus plot twist:** **13 of 35** Fitbit users *never* wore the tracker to bed. You can't track sleep on a device sitting on the nightstand.
 
---
 
## 🧪 Our rule for "is this real?"
 
We compared every person **with themselves**, not with an average stranger. A habit earns a **Build** only if:
 
> sleep changes by **at least 30 minutes** on average **AND** at least **two-thirds** of people move the same way.
 
| Habit or input | Verdict |
|---|---|
| ☕ Personal caffeine alert (above *your* usual intake) | ✅ **Build** |
| 📝 One-question morning check-in | ✅ **Build** |
| 🏟️ Schedule-aware bedtime plan around big events | 🧪 **Test** |
| 🛏️ First-night "wear it to bed" prompt | 🧪 **Test** |
| ⏰ Fixed "no coffee after 2 p.m." rule | ❌ Don't build |
| 🏋️ "More exercise = more sleep" promises | ❌ Don't build |
| 📱 Screen-time sleep alerts | ❌ Don't build |
| 📋 Long onboarding sleep questionnaire | ❌ Don't build |
 
---
 
## 🛠️ How we built it
 
```
 Zenodo (2 open datasets)
     │  52 CSV files
     ▼
 Google Cloud Storage
     │
     ▼
 BigQuery SQL  ──►  cleaning, 12 questions, cleaned tables
     │
     ▼
 Tableau  ──►  12 dashboards + final recommendations
     │
     ▼
 Vercel  ──►  the website
```
 
Some of the cleaning adventures along the way:
- 🧩 Stitched two Fitbit exports together and removed the overlapping day
- 🚫 Flagged and removed non-wear days (14% of Fitbit days)
- 🔢 Discovered that METs are stored ×10 (no, nobody is running at 120 METs)
- 🌍 Turned comma decimals like `"32,5"` into numbers and multilingual comments into flags
- ⌚ Matched ~1.02 million 30-second actigraphy readings to the right athlete and night
 
---
 
## 📁 What's in this repo
 
| File | What it is |
|---|---|
| `A10-Wearable-Data-And-Sleep.ipynb` | The full notebook: data, cleaning, Q1–Q12, conclusion |
| `README.md` | You are here 👋 |
 
---
 
## 🔁 Run it yourself
 
1. Download both datasets from Zenodo (links below).
2. Upload the CSVs to a Google Cloud Storage bucket.
3. Load them into a BigQuery dataset named `athlete_health_data` (give the Fitbit export 1 files a `p1_` prefix).
4. Open the notebook in Colab, replace the project ID in the `%%bigquery` cells with your own, and **Run all**.
 
---
 
## ⚠️ Read with care
 
- **Small samples.** 35 users and 21 athletes. These are patterns to test, not laws of nature.
- **Linked, not caused.** The data is observational.
- **Two devices, two definitions of "night."** Compare sleep *length* across groups, not efficiency.
- **Two very different populations.** Decade-old Fitbit volunteers vs. elite female footballers.
 
---
 
## 📚 Data sources
 
- **Fitbit:** Furberg et al. (2016), *Crowd-sourced Fitbit datasets 03.12.2016–05.12.2016*. [zenodo.org/records/53894](https://zenodo.org/records/53894) · CC BY 4.0
- **REST:** Boeker et al. (2025), *Sleep patterns in elite female football athletes*. [zenodo.org/records/16937033](https://zenodo.org/records/16937033) · CC BY 4.0 (code: MIT)
 
## 🤖 AI use
 
We used Claude, ChatGPT and Gemini for SQL debugging, documentation and reviews. Every query was rerun and every number was checked by the team. Full details are in Section 8 of the notebook.
 
---
 
<sub>Student project on public data. Not affiliated with Fitbit or Google. Now go to bed. 🌙</sub>
 
