# Portfolio Site

Source for [basit-afridi62.github.io](https://basit-afridi62.github.io) — a multi-page portfolio for Abdul Basit, linking out to:
- [machine-learning-projects](https://github.com/basit-afridi62/machine-learning-projects) — classical ML
- [deep-learning-projects](https://github.com/basit-afridi62/deep-learning-projects) — CNNs, RNN/LSTM, Transformers, YOLO (also serves as a study-guide repo)
- [nlp-nltk-python](https://github.com/basit-afridi62/nlp-nltk-python) — NLP fundamentals study guide

Plain HTML/CSS, no build step — this repo *is* the live site once GitHub Pages is turned on.

## Pages

- `index.html` — home: intro, education, certifications, links to both tracks, repo index, contact
- `ai-ml.html` — AI & ML: classical ML repo (6 projects), deep learning repo (9 projects), and a study-resources section
- `android.html` — Android: work experience + app projects
- `style.css` — shared light-theme styles for all three pages

## Before publishing

Open `android.html` and replace the two `href="#"` placeholders (repo card + Pregnancy Tracker project) with your real Android repo URL once it's public.

## Adding a new project

Each project is a self-contained `.cell` block inside a `.repo-group`. Copy the last `.cell` in the relevant group, then edit the file path, title, description, badges, and link.

## Local preview

Open `index.html` directly in a browser — no server needed.
