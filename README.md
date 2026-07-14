# Titanic Data Science Project — BCS 404

**Accra Technical University — Department of Computer Science**
**Course:** BCS 404, Introduction to Data Science with Python
**Lecturer:** Dr. Joseph Dadzie
**Academic Year:** 2025/2026 — Second Semester

## Overview
This repository contains an end-to-end data science project on the Kaggle Titanic dataset, covering:

- Data acquisition and inspection
- Data cleaning (missing values, duplicates)
- Data visualisation (histogram, bar chart, boxplot, scatter plot, correlation heatmap, pairplot)
- Statistical analysis (descriptive statistics, frequency distributions, correlation analysis)
- Machine learning (Logistic Regression classifier predicting passenger survival)

## Repository Structure
- `titanic_analysis.ipynb` — Main Jupyter Notebook (full analysis, code, charts, and outputs)
- `train.csv` — Raw Titanic dataset
- `Titanic_Project_Report.pdf` — Full written project report
- `README.md` — This file

## How to Run
1. Install dependencies:
   Clarified GitHub push necessity following prior discussion
Clarified GitHub push necessity following prior discussion
Yes — that's actually one of the two required submissions, not optional. Quick recap of what you owe:

The two submissions (from the project brief)
Type	What	Where
Softcopy	Notebook + code + report	GitHub repo — submit the URL online
Hardcopy	Printed report	Physical paper → Class Representative on campus
So yes — the same titanic_analysis.ipynb (and the other files) needs to go to GitHub. Testing it locally in Jupyter (what we've been doing) and pushing it to GitHub are two separate steps — running it locally doesn't submit anything anywhere.

Order of operations
First: Get the notebook running clean locally (what we're fixing right now — Restart Kernel → Run All Cells, no red errors)
Then: Push that working folder to GitHub
Then: Submit the GitHub URL through your course platform
Separately: Print the PDF report and hand the paper copy to your Class Rep
What needs to be in the GitHub repo
Per the brief, your repo should contain:

titanic_analysis.ipynb (the notebook)
analysis.py (optional, if you have it)
The dataset (train.csv) — since licensing permits it
The report in PDF format
README.md describing the project
How to push it (once the notebook runs clean)
If you don't already have Git set up:

Create a new repo on github.com (e.g. bcs404-titanic-project) — don't initialize it with a README since you already have one
In your terminal, cd into your project folder, then:
bash
   git init
   git add .
   git commit -m "BCS404 Titanic project submission"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/bcs404-titanic-project.git
   git push -u origin main
Refresh the GitHub page in your browser to confirm the files actually appear there
Copy that repo URL — that's what you submit
Want to finish getting the notebook to run clean first, or do you want help with the GitHub/Git setup right now?


Weighed repository access limitations and user navigation requirements
Weighed repository access limitations and user navigation requirements
Good catch — that's the key tradeoff, so let me be precise about it:

If your repo is Public
✅ Anyone who clicks your link goes straight to the repo, no login needed, no extra steps from you. This guarantees the "click link → see repo" experience you're describing.

If your repo is Private
❌ Clicking the link does NOT just work for everyone. If the person isn't logged into GitHub, or is logged in but wasn't added as a collaborator, they'll hit a 404 "page not found" — GitHub deliberately hides private repos from people without access, it doesn't even show them a "request access" screen.

So if the requirement is "when they click the link they get to the repo" — reliably, with zero setup — that requirement points you toward Public.

Bottom line
Given you need guaranteed access on click (which sounds like exactly what your course platform / lecturer expects, since they're just submitting a URL and clicking it), go with:

Public repo.

The academic-integrity tradeoff from before is still real, but it's manageable:

Push it close to the deadline rather than days early, minimizing the window where classmates could easily copy it
You could also make it public only after the deadline passes if your course platform allows submitting the URL before you've actually pushed the final code — but that's riskier if something goes wrong last-minute, so I wouldn't recommend cutting it that close
Go with public, push when you're ready to submit, and you're set.

Mpemb@PmBoss MINGW64 ~
$ cd Download
bash: cd: Download: No such file or directory


Diagnosed folder naming discrepancy in user's directory structure
Diagnosed folder naming discrepancy in user's directory structure
Small typo — it's Downloads (plural), not Download. Try:

bash
cd Downloads
Then once you're in there, list what's inside to find your project folder:

bash
ls
That'll show you the folder names so you can cd into the right one — something like:

bash
cd your-project-folder-name
If you're not sure it's even in Downloads (e.g. maybe it's on your Desktop instead), you can check both:

bash
cd ~/Desktop
ls
or from your home directory, list everything to see where things landed:

bash
cd ~
ls
Once you find the right folder and cd into it, run ls again to confirm you see titanic_analysis.ipynb and train.csv sitting right there — that confirms you're in the correct spot before running any git commands.

we need to add a readme


Devised command-line method for creating README documentation
Devised command-line method for creating README documentation
Good call — let's create one. You can do this straight from Git Bash without needing another program.

Step 1: Make sure you're in the right folder
bash
pwd
This should show your project folder path. Then confirm your files are there:

bash
ls
You should see titanic_analysis.ipynb and train.csv.

Step 2: Create the README file
Run this in Git Bash — it creates README.md and writes content into it in one go:

bash
cat > README.md << 'EOF'
# Titanic Data Science Project — BCS 404

**Accra Technical University — Department of Computer Science**
**Course:** BCS 404, Introduction to Data Science with Python
**Lecturer:** Dr. Joseph Dadzie

## Overview
This repository contains an end-to-end data science project on the Kaggle Titanic dataset, covering:

- Data acquisition and inspection
- Data cleaning (missing values, duplicates)
- Data visualisation (histogram, bar chart, boxplot, scatter plot, correlation heatmap, pairplot)
- Statistical analysis (descriptive statistics, frequency distributions, correlation analysis)
- Machine learning (Logistic Regression classifier predicting passenger survival)

## Repository Structure
- `titanic_analysis.ipynb` — Main Jupyter Notebook (full analysis, executed with outputs)
- `train.csv` — Raw Titanic dataset
- `Titanic_Project_Report.pdf` — Full project report
- `README.md` — This file

## How to Run
1. Install dependencies:
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

2. Launch the notebook:
jupyter notebook titanic_analysis.ipynb

3. In Jupyter: Kernel → Restart Kernel, then Run → Run All Cells

## Dataset
Titanic dataset, Kaggle competition "Titanic: Machine Learning from Disaster":
https://www.kaggle.com/competitions/titanic/data
EOF
Press Enter after pasting that whole block — Git Bash will treat everything between the two EOF lines as file content.

Step 3: Confirm it worked
bash
ls
cat README.md
ls should now show README.md in the list, and cat README.md will print its contents back at you so you can verify it looks right.

Step 4: Add your report and figures too (if not already there)
If Titanic_Project_Report.pdf (and optionally the figures folder) aren't in this folder yet, copy them in now before you commit — otherwise the README will reference files that don't actually exist in the repo.

Once README.md is in place and confirmed, you're ready to move to git add ., git commit, and git push.

just generate a readme i will paste it directory into the repo


Architected README structure for seamless repository integration
Architected README structure for seamless repository integration
Here you go — copy everything below and paste it into a README.md file in your repo:

markdown
# Titanic Data Science Project — BCS 404

**Accra Technical University — Department of Computer Science**
**Course:** BCS 404, Introduction to Data Science with Python
**Lecturer:** Dr. Joseph Dadzie
**Academic Year:** 2025/2026 — Second Semester

## Overview
This repository contains an end-to-end data science project on the Kaggle Titanic dataset, covering:

- Data acquisition and inspection
- Data cleaning (missing values, duplicates)
- Data visualisation (histogram, bar chart, boxplot, scatter plot, correlation heatmap, pairplot)
- Statistical analysis (descriptive statistics, frequency distributions, correlation analysis)
- Machine learning (Logistic Regression classifier predicting passenger survival)

## Repository Structure
- `titanic_analysis.ipynb` — Main Jupyter Notebook (full analysis, code, charts, and outputs)
- `train.csv` — Raw Titanic dataset
- `Titanic_Project_Report.pdf` — Full written project report
- `README.md` — This file

## How to Run
1. Install dependencies:
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

2. Launch the notebook:
jupyter notebook titanic_analysis.ipynb

3. In Jupyter: **Kernel → Restart Kernel**, then **Run → Run All Cells**

## Key Results
- **Survival rate:** 38.4% of the 891 passengers survived.
- **Strongest positive correlation:** `SibSp` and `Parch` (r = 0.41).
- **Strongest negative correlation:** `Pclass` and `Fare` (r = -0.55).
- **Model:** Logistic Regression, ~80.4% accuracy on a held-out 20% test set.
- **Most influential predictors:** `Sex` and `Pclass`.

## Dataset
Titanic dataset, Kaggle competition "Titanic: Machine Learning from Disaster":
https://www.kaggle.com/competitions/titanic/data

## Author
Prince — BCS 404 Project Submission, Academic Year 2025/2026, Second Semester.
