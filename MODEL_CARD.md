# Model card: no-show risk ranker, version 1

A model card is a short, standard document that tells anyone using a model what it does, how well it works, for whom, and where it should not be used.

| Section | Content |
|---|---|
| **Name and version** | No-show risk ranker, version 1, December 2026 |
| **Model type** | Logistic regression (a scorecard), with inputs put on the same scale first |
| **What it does** | Estimates each appointment's chance of a no-show, two days in advance, to rank a daily call list |
| **Intended use** | Prioritizing supportive reminder calls for appointments booked at least 2 days ahead |
| **Not for** | Penalties (double-booking, fees, refusing bookings); clinical decisions; judging individual patients; other clinics or years without re-testing |
| **Users** | Front-desk and scheduling staff, through a ranked list with reasons |
| **Inputs (11 facts)** | Waiting-time band, age group, welfare enrolment, high blood pressure, diabetes, alcohol use disorder, disability, sex, weekday, number of earlier appointments (up to 5), number of earlier no-shows (up to 3) |
| **Deliberately not used** | Text-reminder status (a clinic action, not a patient trait); neighbourhood (can stand in for wealth) |
| **Data** | Public Kaggle dataset: 110,527 appointments, Vitória, Brazil, 29 April to 8 June 2016; 66,746 booked at least 2 days ahead |
| **How it was tested** | Learned from earlier appointments; tested on the most recent 20% (13,389 appointments) with a 2-day gap; 1,000 patient resamples; week-by-week replay |
| **Performance** | AUC 0.599 (simple rule 0.545). Calling the riskiest 20% reaches 28.4–28.5% of no-shows (random 20%, rule 23.1–23.2%) and 38 per 100 calls (random 26.7). Weekly reach 27.1–28.6% |
| **Uncertainty** | Gain over the simple rule: +5.2 points of reach (95% range 3.4–6.9); won 1,000 of 1,000 resamples |
| **Calibration** | Percentages ran about 4 points high on the test (30.9% vs 26.7%) because no-shows fell over time; reset weekly |
| **Fairness** | Even by sex. Welfare recipients flagged 49% vs 17%; teens 56% vs seniors 1.8%. Precision similar across groups (35–42 no-shows per 100 calls; seniors 30) |
| **Explainability** | Scorecard of odds multipliers; up to 3 plain-language reasons per flag |
| **Monitoring** | Weekly calibration and value checks; monthly fairness review; quarterly retrain |
| **Limitations** | Modest signal; six weeks of 2016 data from one city; short patient history; predicts who will miss, not who a call helps |
| **Owner** | To be assigned by the clinic network |
