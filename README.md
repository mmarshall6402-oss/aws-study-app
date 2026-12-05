# AWS Study Hub

Practice app for the **AWS Solutions Architect Associate (SAA-C03)** and **Developer Associate (DVA-C02)** exams.

**Live:** https://mmarshall6402-oss.github.io/aws-study-app/

## Features
- 500+ exam-style questions across both certs, tagged by official exam domain
- Quiz mode with per-domain scoring and quiz history, so you can see which domains are weak
- Flashcards and short lessons per domain
- Progress saved in the browser, with no account or backend

## Stack
React 18 and Tailwind CSS, shipped as static HTML with no build server. Deployed to GitHub Pages from the `gh-pages` branch.

## Run locally
```bash
npm install
npx @tailwindcss/cli -i input.css -o assets/tailwind.css   # only if you change styles
python3 -m http.server 8000                                # open http://localhost:8000
```
