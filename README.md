# Importance–Satisfaction Analysis of Airline Services ✈️

Which services should an airline improve first? This project answers the question with an **Importance–Satisfaction Analysis (IPA)** of about 104,000 passenger survey answers, made with **Python, pandas and matplotlib**.

## Method
- **Satisfaction** of each service = average passenger rating (1–5). A rating of 0 means "not applicable" and is excluded.
- **Importance** of each service = correlation between its rating and overall satisfaction (*derived importance*).
- The two averages split the chart into **four quadrants**.

![Importance–Satisfaction chart](ipa_chart.png)

## Findings
- 🔴 **Concentrate here: Inflight wifi.** Passengers care about it, but it has the lowest rating. This is the first thing to improve.
- 🟢 **Keep up the good work:** Online boarding (the most important service), inflight entertainment, seat comfort, on-board service, leg room and cleanliness.
- 🟠 **Possible overkill:** baggage handling, inflight service and check-in have good ratings but a smaller link with overall satisfaction.
- ⚪ **Low priority:** gate location and departure/arrival time have almost no effect on overall satisfaction.
- 👀 **To watch:** ease of online booking has a low rating and its importance is close to the dividing line.

## Limits
Importance here is a **correlation, not a cause**: it shows which services move together with overall satisfaction.

## Why this project
In my master's thesis I study passenger preferences in rail transport with an importance–satisfaction approach. Here I applied the same idea to a public dataset, with my own Python code.

## Data
Kaggle – *Airline Passenger Satisfaction* (`train.csv`). The data is not included in this repository: download it from Kaggle and put `train.csv` next to the notebook.

## How to run
Open `importance_satisfaction_analysis.ipynb` in Google Colab, upload `train.csv` and run all cells.
