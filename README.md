# 🚀 Smart Task Analyzer

A **web-based task management tool** that allows users to add tasks, analyze priorities, and visualize results with **color-coded indicators**.

---

## 🎯 Overview

- Input tasks in JSON format  
- Choose sorting strategies: **Fastest Wins**, **High Impact**, **Deadline Driven**, **Smart Balance**  
- View analyzed results with **priority scores**, **visual indicators**, and **explanations**

---

## ⚙️ Setup Instructions

1. **Clone the repository**  
```bash

git clone <your-repo-url>
cd <repo-folder>

Open the HTML file
Simply open index.html in a modern browser (Chrome, Edge, Firefox). No backend required.

Adding tasks
Enter tasks in JSON format:

json
Copy code
[
  {"title":"T1","due_date":"2025-11-30","estimated_hours":2,"importance":7,"dependencies":[]},
  {"title":"T2","due_date":"2025-12-05","estimated_hours":5,"importance":4,"dependencies":["T1"]}
]
Analyze tasks

Select sorting strategy from the dropdown

Click Analyze Tasks to view results

🧠 Algorithm Explanation
Tasks are scored based on importance, effort, and deadline depending on the chosen strategy:

Strategy	How Score is Calculated	Purpose
⚡ Fastest Wins	score = 100 - estimated_hours * 10	Prioritize low-effort tasks
🌟 High Impact	score = importance * 10	Focus on most important tasks
⏰ Deadline Driven	score = 100 - daysLeft	Urgent tasks first
🧩 Smart Balance	score = importance*5 + (100 - estimated_hours*5) + (100 - daysLeft)	Balanced approach: importance + effort + urgency

Color coding of priority:

🔴 High Priority (score ≥ 70)

🟡 Medium Priority (score 40–69)

🟢 Low Priority (score < 40)

Each task also shows a reason/explanation for its score.

🎨 Design Decisions
Frontend-only: Quick setup, no backend required

JSON input: Supports both single and multiple tasks

Tables: Clear visualization with color-coded importance and priority

Smart Balance: Balances all factors rather than relying on a single metric

Trade-offs:

No persistent storage

Basic UI without dependency graphs

Lightweight, demo-focused

⏱ Time Breakdown
Section	Hours Spent
Task input & validation	2h
Task table rendering	1.5h
Sorting strategies algorithms	3h
Visual priority indicators	1h
Result table & explanation	2h
Styling (HTML/CSS)	2h
Testing & debugging	2h

🏆 Bonus Challenges
Multiple sorting strategies implemented

Priority explanations included

Color-coded visual priority indicators

🔮 Future Improvements
✅ Persistent storage (LocalStorage or database)

✅ Edit/Delete tasks inline

✅ Task dependencies graph

✅ Drag-and-drop prioritization

✅ Export/Import JSON or CSV

✅ Mobile-responsive design

📌 Notes
Designed for ease of use and quick analysis

Smart Balance algorithm ensures balanced prioritization of tasks

Works offline in any modern browser

yaml
Copy code

---

### ✅ Features for GitHub:

- Emojis as visual indicators for color/priority (`🔴`, `🟡`, `🟢`)  
- Code blocks for JSON and commands  
- Tables for algorithms, time breakdown, and strategy explanation  
- Screenshots placeholders for visual appeal  

---

How to Run

1. pip install -r requirements.txt

2. cd "E:\Smart Task Analyzer\backend"  # or the correct folder

3. dir

4. python manage.py migrate

5. python manage.py runserver
