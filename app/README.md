# Practice app

A one-page app for reading the questions and tracking your progress.

- Filter by topic, level, difficulty, round, role, platform and status, or search.
- Open a question to read it, then mark it **done**, **revise later** or **star** it.
- Each topic tile shows how much of that topic you have done.
- Turn on **Hide answers until I tap Show answer** to test yourself first.
- Your ticks are saved in your browser. Use **Copy my progress** and **Paste progress** to move them to another device.

## How to open it

- **On your computer:** download or clone the repo, then open `app/index.html` in a browser. You need to be online for the fonts and for the Markdown and diagram libraries.
- **On the web:** open https://darunnatarajan.github.io/darunz-de-interview-prep/app/
- **To turn on GitHub Pages:** Settings, Pages, Build and deployment, Deploy from a branch, `main`, `/ (root)`. The `.nojekyll` file in the root makes GitHub serve the files as they are.

## How it is built

`app/data.js` is generated from the question files by `python scripts/build_indexes.py`, the same script that builds the browse pages. Do not edit it by hand. The GitHub check fails if it is out of date.

---

**Darunz** · Darun N · Chennai
