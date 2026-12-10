# Shawn Vincent C. Blanquera — E-Portfolio

A responsive, dark-themed student IT portfolio built with **HTML, CSS, and vanilla JavaScript**. No React, build tools, or package installation are required.

## Run locally
1. Download and extract this project.
2. Open the `index.html` file in a browser.

For a local development server, open the folder in VS Code and use the Live Server extension, or run:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Project structure
```text
shawn-eportfolio-html/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   └── (add your resume PDF and project images here)
├── .gitignore
└── README.md
```

## Features
- Responsive layout for desktop, tablet, and mobile
- Mobile navigation menu
- Scroll reveal animations
- Interactive project category filters
- Reduced-motion accessibility support
- Semantic HTML and accessible navigation labels

## Personalize before publishing
Search `index.html` for the following placeholders and replace them:
- `YOUR_EMAIL@example.com` — your real email address
- GitHub and LinkedIn links — your own public profiles
- `assets/resume.pdf` — add your actual resume PDF in the `assets` folder
- Project summaries, role descriptions, technologies, screenshots, and links — make sure these reflect your real work and contributions
- Experience and credentials — add only real experiences, certificates, and events

The sample project entries are starter descriptions based on academic work. Update them with your own evidence and do not claim work or features you did not personally complete.

## Publish with GitHub Pages
1. Push the contents of this folder to the root of a **public** GitHub repository. The included workflow deploys automatically when changes are pushed to `main`; you can also run it from **Actions → Deploy static site to GitHub Pages → Run workflow**.
2. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
3. Wait for the workflow to finish, then open the deployed site from the `github-pages` environment or copy the URL shown in **Settings → Pages**.

You can also deploy the same folder using Netlify Drop or another static website host.

## Security
Do not commit passwords, API keys, private documents, or `.env` files. This static portfolio does not require API keys.
