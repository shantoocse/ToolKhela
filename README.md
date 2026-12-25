# ToolKhela

Free online tools for everyday work — 50 tools, 5 quizzes and a Daily Challenge, in a Bangla + English mix, built for Bangladeshi users.

**Live site:** https://toolkhela.pages.dev/

## Features

- **50 free tools** — image, PDF, calculator, text, developer and Bangladesh-focused tools (e.g. Photo Resize in KB, Signature Resize, Age Calculator, BMI Calculator, Zakat Calculator, Electricity Bill Calculator, QR Code Generator with logo, GPA/CGPA Calculator)
- **5 quizzes + Daily Challenge**
- **No account needed** — every tool is free, no sign-up, no credits
- **Privacy-friendly** — files are processed in the browser and stay on the user's device
- **Bangla friendly** — tool names in English for search, descriptions and buttons mainly in Bangla
- **SEO-ready** — each tool and quiz has its own page with its own title, meta description, canonical URL and structured data; `sitemap.xml` and `robots.txt` included
- **Dark / light mode**, search and category browsing
- **Contact form** — visitors can send feedback directly from the site

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript (no framework — fast static pages)
- Hosted on Cloudflare Pages
- Google Analytics 4 for visitor insights
- Web3Forms for the contact form

## Project Structure

```
toolkhela-live-site/
├── index.html          # Homepage
├── tool/<slug>/        # One page per tool (50 tools)
├── quiz/<slug>/        # One page per quiz (5 quizzes)
├── about/              # About page
├── privacy/            # Privacy Policy
├── terms/              # Terms of Use
├── assets/             # Favicon and icons
├── sitemap.xml
└── robots.txt
```

## Getting Started

This is a static website — no build step required.

1. Clone the repository:
   ```bash
   git clone https://github.com/shantoocse/ToolKhela.git
   ```
2. Open `index.html` in a browser, or serve the folder with any static server:
   ```bash
   npx serve .
   ```

## Author

**Md Hasibul Islam Shanto** — CSE student at Northern University Bangladesh.

## License

© ToolKhela. All rights reserved.
