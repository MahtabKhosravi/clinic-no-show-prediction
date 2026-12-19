# Clinic No-Show Prediction: from business problem to a pilot-ready AI solution

A public clinic network loses about **one in five** booked appointments to no-shows. Staff can phone some patients before their appointment to confirm or reschedule, but they can't phone everyone.

This project builds a simple, explainable model that ranks each day's appointments by no-show risk **two days in advance**, so staff call the patients most likely to miss first. It then follows the work all the way through: a business case, a fairness review, explanations for every flag, a monitoring plan and the design of a randomized pilot.

> **Practice project on public data:** 110,527 appointments from public clinics in Vitória, Brazil (29 April to 8 June 2016). Money figures use illustrative assumptions, not real clinic costs.

**Try it:** the [interactive demo](https://mahtabkhosravi.github.io/clinic-no-show-prediction/) lets you choose how many patients to call each day and see what the calls reach and what they're worth. It also scores a made-up patient with the real model and shows the reasons.

**Start here:** the [full report (PDF)](no-show-project-final-report.pdf) explains every step, finding and decision in plain language. The [model card](MODEL_CARD.md) is a one-page summary of the model, and the [notebook](clinic-no-show-analysis.ipynb) has all the code with its results.

## Results at a glance

| Question | Result |
|---|---|
| How many no-shows does the call list reach? | Calling the riskiest **20%** of each day's appointments reaches **28.5%** of all no-shows (random calling 20%, "longest wait first" rule 23.1%) |
| What does that mean per day? | 535 calls reach about **203** would-be no-shows, against 143 for random calling (**1.43×**) |
| How efficient are the calls? | About **38** of every 100 called patients would have missed, against 26.7 for random calling |
| Is the gain real, or luck? | The model beat both alternatives in **1,000 of 1,000** resampled tests |
| Was a more complex model better? | No. Gradient boosting tied on ranking and reached fewer no-shows, so the simpler scorecard was kept |
| What is it worth? (illustrative) | About **$482k a year** net of call costs, of which about **$303k** comes from calling by risk instead of at random |
| When do calls pay for themselves? | If at least about **1 in 10** reached would-be no-shows is saved |
| What's the recommendation? | A **2–4 week randomized pilot** (at least 9 clinic days) before any rollout |

![Version 1 reaches more no-shows than random calling, the simple rule and version 0](images/04-model-vs-baselines.png)

## The business question

Each day, **which patients should staff phone first**, so that the same staff time reaches as many would-be no-shows as possible?

The model doesn't decide anything by itself. It produces a daily call list in a smart order, with up to three plain-language reasons for each patient on it.

## Approach: eight steps from problem to solution

| Step | Question it answers | Key result |
|---|---|---|
| 1. Frame the problem | What decision are we supporting, and how is success judged? | A daily call list; success means beating random calling |
| 2. Meet the data | How big is the problem, and what drives it? | 20.2% missed; waiting time matters most |
| 3. Clean the data | Can we trust the data? | Only 6 of 110,527 rows were impossible |
| 4. Find the story | Who misses, and why might they? | Waiting time, then age, then welfare status |
| 5. Build and test | Can we rank patients by risk, honestly? | A leakage-safe scorecard tested on the most recent weeks |
| 6. Decide and value | How many calls, and is it worth it? | Start at 20% of appointments (535 calls a day) |
| 7. Responsible AI | Is it fair, and can staff see why? | Even by sex; welfare and age need care; every flag has reasons |
| 8. Ready for real use | Will it hold up, and how do we prove it works? | Beats the simple rule every week; pilot designed |

## What was found

### Steps 2–4: the data

- **20.2%** of appointments were missed. Because 80% of patients attend, guessing "everyone comes" is already 80% accurate and catches no one, so no model here is judged on accuracy.
- **Waiting time is the biggest driver:** 4.7% of same-day appointments are missed, against about a third of those booked more than a week ahead.
- **The text-reminder paradox:** overall, patients who got a text reminder missed *more* often (27.6% vs 16.7%). That is because texts went only to patients booked well ahead, who miss more anyway. Comparing patients with similar waits of more than a week, texted patients miss 6–7 points *less*. This is Simpson's paradox.
- Teens miss most (26.1%) and seniors least (15.2%). Welfare recipients miss somewhat more (23.7% vs 19.8%), which was flagged early as a fairness risk.

![The longer patients wait, the more often they miss](images/01-waiting-time.png)

### Step 5: building and testing the model

Before modelling, the plan was pressure-tested and five weaknesses were fixed:

1. **Text reminders were removed as an input,** because they are a clinic action that follows a policy, not a trait of the patient.
2. **Waiting time and age were put into bands,** because their effects bend rather than follow a straight line.
3. **Only appointments booked at least 2 days ahead were scored,** because a call two days ahead can't help a same-day appointment.
4. **The model was tested on the most recent weeks,** learning only from earlier appointments with a 2-day gap, exactly as it would be used.
5. **Every model had to beat a simple rule,** "call the longest waits first", because if common sense works as well, the clinic doesn't need machine learning.

Each patient's **attendance history** (earlier appointments and no-shows) was added, counted only from appointments before the prediction day to prevent **data leakage**.

| Contender | AUC | No-shows reached (top 20%) | No-shows per 100 calls |
|---|---|---|---|
| Random calling | 0.500 | 20.0% | 26.7 |
| Simple rule: longest wait first | 0.545 | 23.2% | 30.9 |
| Version 0 (first model) | 0.584 | 24.8% | 33.1 |
| **Version 1 (chosen)** | **0.599** | **28.4%** | **37.8** |
| Gradient boosting | 0.599 | 27.1% | 36.2 |

- **The gain is real:** across 1,000 resampled tests, version 1 reached 5.2 more points of no-shows than the simple rule (95% range 3.4–6.9) and won every time.
- **Complexity didn't pay:** gradient boosting tied on AUC and reached 1.3 points fewer no-shows, so the simpler, explainable model was kept.
- **The percentages ran high:** the model predicted 30.9% on average when 26.7% actually missed, because no-shows fell over time (drift). The ranking was unaffected, but the money estimates use actual outcomes and the monitoring plan includes weekly resets.

### Step 6: from scores to a decision

![Calling the riskiest patients first reaches more no-shows for the same effort](images/05-gains-chart.png)

| Share of appointments called | Calls a day | No-shows reached | Net value a day (illustrative) | Break-even success rate |
|---|---|---|---|---|
| 10% | 267 | 14.8% | $1,050 | 10.1% |
| **20%** | **535** | **28.5%** | **$1,927** | **10.5%** |
| 30% | 803 | 39.4% | $2,416 | 11.4% |
| 40% | 1,071 | 50.2% | $2,893 | 11.9% |

Assumptions: $4 a call, $100 for each slot kept or refilled, 20% of reached would-be no-shows saved, 250 clinic days a year. A sensitivity analysis shows the model adds between about $76k and $681k a year over random calling across a range of these assumptions.

**Staff time, not money, is the limit:** 535 calls a day is about 54 staff hours, roughly 7 callers. The recommendation is to start at 20% and expand only if the pilot shows calls succeed comfortably above about 12%.

![The model's extra value peaks at 30–40% of appointments called](images/06-business-value.png)

### Step 7: responsible AI

**Fairness.** Men and women are treated almost identically, and a flag means about the same thing in every group (35–42 no-shows per 100 calls). But a short list magnifies small differences: welfare recipients miss only slightly more (30.5% vs 26.3%) yet are put on the list about 3 times as often (49% vs 17%), and seniors almost never are (1.8%). Removing the welfare column barely changes performance (28.5% vs 28.2% reached) but other facts still partly stand in for it.

**Decision:** the list may be used **only for supportive actions** (calls, rescheduling, transport information), never for penalties such as double-booking or fees, with a monthly fairness check. Dropping the welfare column is a valid client choice at almost no cost.

![A short call list magnifies small differences between groups](images/07-fairness.png)

**Explainability.** The model is a transparent scorecard: each fact multiplies the odds of missing. Long waits (×1.4–1.6) and earlier no-shows (×1.44 each) raise the risk most; seniors (×0.61) are lowest risk; sex has almost no effect (×1.02). Every flag comes with up to three plain-language reasons, such as "Missed 3+ earlier appointments; waited 31–60 days".

![What raises and lowers the risk of missing](images/08-scorecard.png)

### Step 8: ready for real use

- **Weekly replay:** retrained and tested week by week, the model reached 27–29% of no-shows every week, about 5 points more than the simple rule. Its percentages drifted as no-shows fell, and a 3-point alarm correctly flagged it.
- **Monitoring plan:** weekly calibration and value checks, a monthly fairness review and a quarterly retrain.
- **Packaging:** the final model was retrained on all data, saved, reloaded and checked (identical results; no training–serving skew), and produces a daily call list with reasons.
- **Pilot design:** each day, the patients on the list are split at random into a called group and a usual-care group. To detect the smallest effect that still pays for itself (no-shows falling from 38% to 34%), the pilot needs 2,260 patients per group, about 9 clinic days.

![No-shows fell each week; the model's percentages lagged behind](images/09-weekly-drift.png)

## Recommendations

1. **Pilot before scaling:** a 2–4 week randomized pilot on the riskiest 20% of each day's list, with go/no-go rules agreed in advance.
2. **Start at 20% of appointments** (about 535 calls a day) and expand only if the pilot shows calls save comfortably more than about 12% of reached no-shows.
3. **Use the list only for supportive actions,** never penalties, and put that rule in writing.
4. **Monitor every week:** reset the percentages when they drift 3+ points; retrain if the model stops beating the simple rule; review fairness monthly.
5. **Improve the data:** keep attendance history linked to each patient, merge same-day appointments of one patient into one call, and record every call's outcome.

## Limitations

- Six weeks of data from one city in 2016; results may not carry over to other clinics or years.
- Short patient history: only about 12% of appointments have a recorded earlier no-show.
- A modest signal (AUC 0.599): good for prioritizing calls, not for decisions about individual patients.
- The model predicts **who will miss**, not **who a call will help**. Only the pilot can measure that.
- Money figures are illustrative and must be replaced with the client's own costs.

## Skills demonstrated

| Area | Skills |
|---|---|
| Business consulting | Problem framing, business case, break-even and sensitivity analysis, staffing implications, recommendations, pilot design |
| AI product management | Defining the user and the decision, capacity constraints, trade-offs, packaging for real use |
| Technical AI literacy | Feature engineering, leakage prevention, time-based testing, model comparison, cross-validation, bootstrapping, calibration |
| AI governance | Fairness testing, proxies, explainability, usage rules, model card, monitoring plan |

## What's in this repository

| File | What it is |
|---|---|
| `README.md` | This summary |
| [`no-show-project-final-report.pdf`](no-show-project-final-report.pdf) | The full report: every step, finding and decision, with all technical terms explained in plain language |
| [`no-show-project-final-report.docx`](no-show-project-final-report.docx) | The same report as a Word file |
| [`MODEL_CARD.md`](MODEL_CARD.md) | The model card: what the model is for, how well it works, and its limits |
| [`clinic-no-show-analysis.ipynb`](clinic-no-show-analysis.ipynb) | The Kaggle notebook: 28 analysis blocks with their outputs, plus Block 29, which exports the numbers for the demo |
| [`index.html`](index.html) | The [interactive demo](https://mahtabkhosravi.github.io/clinic-no-show-prediction/): a call planner and a "try the model" page, built from the notebook's results |
| [`images/`](images) | The charts used in this summary |

## How to run it

1. Sign in to [Kaggle](https://www.kaggle.com) and create a new notebook.
2. Choose **File → Import Notebook** and upload `clinic-no-show-analysis.ipynb`.
3. Add the dataset [Medical Appointment No Shows](https://www.kaggle.com/datasets/joniarroba/noshowappointments) as an input.
4. Click **Run All**.

## Data and credit

Data: [Medical Appointment No Shows](https://www.kaggle.com/datasets/joniarroba/noshowappointments) on Kaggle, by Joni Hoppen and Aquarela Analytics, licensed CC BY-NC-SA 4.0. The dataset is not copied into this repository. This is an independent practice project on public data; it uses no client or employer data.
