# Janiar Rahma Putri — Portfolio

Personal portfolio website of **Janiar Rahma Putri**, a Telecommunications Engineering student at Telkom University focused on Cloud, DevOps and security.

**Live site:** https://jaaaaniiiii.github.io/Portfolio-CV/

## Pages

| Page | What it shows |
| --- | --- |
| Home | Intro, highlights and core tech |
| Experience | DevOps Engineer Intern at Techno Infinity, Research Assistant at ANL, BluAmbassador, education |
| Projects | KasOtomatis (n8n + Gemini + UiPath), observability, CI/CD, hardening, load and security testing, and more |
| Organizations | Adaptive Network Laboratory (ANL), AIESEC, SEARCH Telkom University |
| Skills | Cloud, CI/CD, security, performance, automation, project management and soft skills |
| Certificates | 13 Huawei and Cisco certificates, each linking to the original on Google Drive |
| Contact | Contact form and links |

## Tech

- Single-page site in one `index.html`, with pages switched by JavaScript (`navigateTo()`)
- [Tailwind CSS](https://tailwindcss.com/) via CDN, Inter and Plus Jakarta Sans fonts, Material Symbols icons
- Contact form sends messages through a Google Apps Script web app
- Hosted on GitHub Pages

## Project structure

```
.
├── index.html     # the whole website (all pages, styles and scripts)
├── assets/        # avatar, logo and CV (PDF)
└── README.md
```

## Run locally

No build step is needed. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Contact

- LinkedIn: https://www.linkedin.com/in/janiarrahmaputri/
- GitHub: https://github.com/Jaaaaniiiii
- Email: janiarrahmaputri@gmail.com

© 2026 Janiar Rahma Putri. All rights reserved.
