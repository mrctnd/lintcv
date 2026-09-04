# 🚀 LintCV — AI-Powered Resume Analyzer

> **Note:** This repository serves as a showcase and documentation for **LintCV**, previously known as **airesumeanalyzer**. To protect proprietary algorithms and intellectual property, the source code is kept in a private repository. This repository contains only the project overview, architecture details, and application screenshots.

[![Live Demo](https://img.shields.io/badge/Live_Demo-lintcv.com-00C7B7?style=for-the-badge&logo=vercel)](https://lintcv.com)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=white)](https://react.dev)
[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com)
[![Claude API](https://img.shields.io/badge/AI-Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white)](https://www.anthropic.com)

Welcome to **LintCV**! LintCV is a full-stack MERN application that helps job seekers land their dream jobs. Upload a resume and a target job description, and the AI engine returns a detailed match score, an ATS-compatibility check, missing-keyword analysis, and — once you've seen where the gaps are — can rewrite the resume itself into an ATS-ready, truthful, job-tailored version.

---

## ✨ Key Features

### 🧠 Core Analysis
- **📄 Smart Resume Upload:** PDF and DOCX parsing (up to 5MB), with automatic language detection so the analysis runs in the resume's own language.
- **🎯 AI Match Scoring:** A 0–100 compatibility score between the resume and the target job description, powered by Anthropic's Claude API.
- **✅ ATS Compatibility Check:** A separate ATS-readiness score that evaluates formatting, structure, and keyword placement the way real applicant tracking systems parse a document.
- **🔑 Smart Keyword Analysis:** Missing and matched keywords, split by criticality (critical / important / nice-to-have), with guidance on how to work them in honestly.
- **📊 5-Metric Score Breakdown:** Skills match, experience alignment, education relevance, keyword density, and formatting quality — scored individually.
- **⚖️ Strengths & Weaknesses Report:** A clear read on what already sells the candidate and what's holding the resume back.
- **💡 Actionable Suggestions:** Specific, explained recommendations — what to change, why it matters, and how to do it.
- **⚡ Fast:** Full results in well under 30 seconds, with AI prompt caching to keep repeat analyses quick and cost-efficient.

### 📝 AI CV Optimizer *(new)*
Turn any analysis straight into a rewritten resume, without the AI inventing anything you haven't actually done:
- **4 rewrite formats:** ATS Optimized, Modern Professional, Compact Technical, or "keep my own structure."
- **Radical honesty guardrails:** never invents employers, titles, dates, degrees, or metrics — requirements the candidate genuinely doesn't meet are reported separately as "gaps to close," not written into the CV.
- **In-browser editor:** click-to-edit every section, with a full change log (rewritten / added / removed / reordered / quantified / keyword) and an estimated match-score gain.
- **Export to PDF, Word (.doc), or plain text.**
- The first optimized version per analysis is included; regenerating extra versions uses a credit.

### 🔐 Accounts & Security
- JWT authentication with short-lived access + refresh tokens, stored in `httpOnly` cookies (mitigates XSS).
- Email verification, forgot/reset password flows, and account deletion with MFA/email confirmation.
- TOTP-based Multi-Factor Authentication (Google Authenticator compatible).

### 💳 Plans
- **Free trial:** 1 full-access analysis, no credit card required.
- **LintCV Pro:** ₺249/month for 30 analyses, every feature unlocked, resets monthly. Self-serve checkout is iyzico-backed and already built into the codebase; it's currently gated behind a "contact us to subscribe" step while online payment finishes rolling out.

### 🌍 Platform
- **Bilingual Interface:** Full English and Turkish support via `i18next`.
- **🌗 Midnight Ocean Dark Mode:** An animated theme toggle with a custom dark palette, alongside a clean light mode.
- **📊 Analysis Dashboard:** Paginated history of past analyses for tracking progress across applications.
- **📚 Resources:** Blog, Career Tips, and FAQ sections (with imagery), plus a dedicated Support page.
- **🍪 Cookie Consent** and **🚀 SEO:** Consent banner, `react-helmet` meta tags, and structured data across every page.

---

## 🔄 How It Works

1. **Upload your resume** — drag and drop a PDF or DOCX; the parser extracts the content instantly.
2. **Paste the job description** — the more detail included, the sharper the analysis.
3. **AI analyzes the match** — Claude compares the resume against the job requirements and scores compatibility across every metric above.
4. **Improve & apply** — follow the suggestions yourself, or hand the analysis to the AI CV Optimizer to generate a rewritten, ATS-ready version.

---

## 📸 Application Showcase

Here's a glimpse into the LintCV experience, captured directly from a running instance of the app.

### 🏠 Landing & Core Pages
| Home Page (Light) | Home Page (Dark) | Features |
| :---: | :---: | :---: |
| ![Home Light](screenshots/home-page.png) | ![Home Dark](screenshots/home-page-dark-mode.png) | ![Features](screenshots/features-page.png) |

| Pricing | FAQ |
| :---: | :---: |
| ![Pricing](screenshots/pricing-page.png) | ![FAQ](screenshots/faq-page.png) |

### 🛠️ The Analyzer Flow
| Step 1: Upload Resume | Step 2: Job Description |
| :---: | :---: |
| ![Analyzer Step 1](screenshots/analyzer-step-1-page.png) | ![Analyzer Step 2](screenshots/analyzer-step-2-page.png) |

#### Step 3: AI Results & Feedback
| Final Report - Part 1 | Final Report - Part 2 | Final Report - Part 3 |
| :---: | :---: | :---: |
| ![Final 1](screenshots/analyzer-step-3-final-1.png) | ![Final 2](screenshots/analyzer-step-3-final-2.png) | ![Final 3](screenshots/analyzer-step-3-final-3.png) |

### 📝 AI CV Optimizer
| Choose a Rewrite Format | Editor, Change Log & Score Gain |
| :---: | :---: |
| ![CV Optimizer format picker](screenshots/cv-optimizer-templates.png) | ![CV Optimizer editor](screenshots/cv-optimizer-editor.png) |

### 📈 User Dashboard & Resources
| Dashboard | Settings |
| :---: | :---: |
| ![Dashboard](screenshots/dashboard-page.png) | ![Settings](screenshots/settings-page.png) |

| Career Tips | Blog |
| :---: | :---: |
| ![Career Tips](screenshots/career-tips-page.png) | ![Blog](screenshots/blog-page.png) |

*(Also includes a robust Support Page: ![Support](screenshots/support-page.png))*

---

## 💻 Tech Stack & Architecture

LintCV is built on a modern, scalable stack aimed at high performance and robust security.

### Core Technologies
- **Frontend:** React 18 (Vite), Tailwind CSS, React Router v6, i18next
- **Backend:** Node.js, Express.js (ES Modules)
- **Database:** MongoDB via Mongoose ODM
- **AI Integration:** Claude API (Anthropic) for both the analysis engine and the CV rewrite engine, with prompt caching for cost and latency
- **File Parsing:** `pdf-parse` (for PDFs) & `mammoth` (for DOCX files)
- **Email Delivery:** Nodemailer (SMTP)
- **Payments:** iyzico (integrated; self-serve checkout is being rolled out gradually)

### High-Level Architecture Flow
1. **Frontend Request:** The React frontend (deployed on Vercel) sends resume and job description text to the API layer.
2. **File Processing:** Uploaded files are handled via `multer`, securely stored transiently, and parsed into raw text.
3. **AI Analysis Pipeline:** The Express backend constructs a structured prompt combining the extracted texts and queries the Claude AI API for the match score, ATS score, keyword gaps, and full breakdown.
4. **Data Persistence:** The AI's response is stored in MongoDB Atlas, linked to the authenticated user.
5. **Optional Rewrite Pass:** On request, the same analysis is fed into a second Claude prompt — constrained by strict truthfulness rules — to produce an ATS-optimized rewrite in the chosen template, also persisted and versioned.
6. **Response Delivery:** The backend formats the complex AI response and returns it to the client for rendering an interactive report or editable resume.

### Security First Approach
- **Auth Flow:** Short-lived access token + refresh token pattern. Tokens are strictly stored in `httpOnly` cookies — mitigating XSS risks.
- **Middleware Protections:** Helmet (HTTP headers), CORS constraints, `express-rate-limit` (especially for expensive AI calls), and strict `express-validator` rules.
- **Credit Safety:** AI-call credits are deducted atomically and automatically refunded if the underlying AI request fails, so a failed generation never costs the user.
- **Data Safety:** MongoDB injection prevention via Mongoose schema validation. No stack traces or sensitive info exposed in production error responses.

---

## 🏗️ Project Structure Context

For developers curious about how LintCV is structured:

```text
airesumeanalyzer/
├── client/                 # React frontend (Vite)
│   ├── public/
│   └── src/
│       ├── components/     # Reusable UI components (analysis, auth, dashboard, layout, resume, ui)
│       ├── pages/          # Route-level page components (incl. ResumeBuilderPage)
│       ├── services/       # API call layer (axios instances)
│       ├── context/        # Auth & Theme Contexts
│       ├── hooks/          # Custom reusable React hooks
│       ├── utils/          # Helper/utility functions
│       └── i18n/locales/   # EN / TR translations
├── server/                 # Express backend
│   ├── config/             # DB connection, environment config, plan definitions
│   ├── controllers/        # Route handler business logic (auth, resume, analysis, resume builder, subscription)
│   ├── middleware/         # Auth, error handling, rate limiting, credits, file upload
│   ├── models/             # Mongoose schemas (User, Resume, Analysis, OptimizedResume, Order)
│   ├── routes/              # Express API route definitions
│   ├── services/           # Business logic (AI analysis, AI rewrite, file parsing, email)
│   ├── uploads/             # Temporary file storage
│   ├── validators/         # express-validator rules
│   └── server.js           # Entry point
└── ...
```

---

## 🌐 Production Deployment

LintCV components are deployed across specialized hosting platforms for optimal performance:

| Service | Platform | URL |
|---------|----------|-----|
| **Frontend** | Vercel | [lintcv.com](https://lintcv.com) |
| **Backend API** | Render | `api.lintcv.com` |
| **Database** | MongoDB Atlas | — |
| **Domain Host** | Hostinger | `lintcv.com` |

---
*Developed with ❤️ to empower job seekers worldwide.*
