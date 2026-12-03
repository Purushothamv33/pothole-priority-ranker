<img width="1950" height="750" alt="dashboard" src="https://github.com/user-attachments/assets/609527d6-a971-410c-b557-5b6865029c2a" />
[ranked_potholes.csv](https://github.com/user-attachments/files/35822522/ranked_potholes.csv)
# Pothole Priority Ranker

Which pothole should be repaired first? This project scores complaints from 0 to 100.

**The data is synthetic**, generated for demonstration. It is not real civic data.

## Scoring
| Factor | Weight |
|---|---|
| Severity (1-5) | 40 |
| Days open (capped at 120) | 25 |
| Daily vehicles (capped at 20,000) | 25 |
| Near school or hospital | 10 |

High is above 65, Medium is above 40, otherwise Low. The weights are assumptions you can change in `main.py`.

## Run
    pip install -r requirements.txt
    python generate_data.py
    python main.py

Results are saved in `output/`: a ranked CSV and `dashboard.png`.

