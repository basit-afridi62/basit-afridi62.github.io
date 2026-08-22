# Portfolio Site

Source for [basit-afridi62.github.io](https://basit-afridi62.github.io) — a multi-page portfolio for Abdul Basit, linking out to:
- [machine-learning-projects](https://github.com/basit-afridi62/machine-learning-projects) — classical ML
- [deep-learning-projects](https://github.com/basit-afridi62/deep-learning-projects) — CNNs, RNN/LSTM, Transformers, YOLO
- [nlp-nltk-python](https://github.com/basit-afridi62/nlp-nltk-python) — NLP fundamentals study guide
- [deep-learning-journey-100-days-with-campusX](https://github.com/basit-afridi62/deep-learning-journey-100-days-with-campusX) — deep learning study notes, following CampusX's 100 Days of Deep Learning
- [certificates](https://github.com/basit-afridi62/certificates) — certification PDFs, previewed on the Certifications page

Plain HTML/CSS, no build step — this repo *is* the live site once GitHub Pages is turned on.

## Pages

- `index.html` — home: intro, education, links to all four tracks, repo index, contact
- `ai-ml.html` — AI & ML: classical ML repo, deep learning repo, and a study-resources section
- `android.html` — Android: approach/stack overview + app projects
- `experience.html` — Internships & work: Emergsol (Android) and KICS (ML)
- `certifications.html` — certification PDFs, previewed inline from the `certificates` repo
- `style.css` — shared light-theme styles for all pages

## Still to finish

Two links in `android.html` are placeholders (`href="#"`) until you publish the Android app repo:
- the `android-projects` repo card
- the Pregnancy Tracker project link

Find each with a quick search for `href="#"` and swap in the real URL once it's public.

## Adding a new project

Each project is a self-contained `.cell` block inside a `.repo-group`. Copy the last `.cell` in the relevant group, then edit the file path, title, description, badges, and link.

## Local preview

Open `index.html` directly in a browser — no server needed.
