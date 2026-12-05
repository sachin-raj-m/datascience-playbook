# Data Builder — Mentor Kit

Your dashboard reads each learner's public `progress.json` and keeps your
reviews and gate decisions private in your browser. Static HTML, no login.

## Files
- `index.html` — start page.
- `dashboard.html` — add learners, see progress, record gate passes and reviews.
- `playbook.html` — the plan your learners follow, for reference while reviewing.

## Set up
Host these on your own GitHub Pages (same steps as a learner: repo → Settings →
Pages → `main` / root), or run them from a local web server, for example:
```bash
python3 -m http.server 8000     # then open http://localhost:8000/dashboard.html
```
Prefer either of these over opening `dashboard.html` as a `file://` page — a few
browsers block a local file from reading a learner's site.

## Track learners
1. Get each learner's site link (`https://<them>.github.io/<repo>/`).
2. In the dashboard, under **Add a learner**, paste the link (or `username/repo`,
   or the direct `.../progress.json`) and tap **Add**.
3. Tap **Refresh all** any time to pull everyone's latest.
4. Click a learner to see their weeks, links and notes, write private reviews,
   and set gate verdicts. All of that stays in your browser; nothing is sent back
   to the learner.

## What you see
A learner's progress as of their **last published update** (their last push),
not keystroke-live — a static site only serves the file they last committed.
If they publish at the end of each session, you're current.

## The gate split
Learners self-report their weekly status; you own the gate passes. The two never
collide because they live in different places: their status in their repo, your
verdicts in your dashboard.
