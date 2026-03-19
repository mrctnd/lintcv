# 🚀 LintCV — AI-Powered Resume Analyzer

> **Note:** This repository serves as a showcase and documentation for **LintCV**, previously known as **airesumeanalyzer**. To protect proprietary algorithms and intellectual property, the source code is kept in a private repository. This repository contains only the project overview, architecture details, and application screenshots.

[![Live Demo](https://img.shields.io/badge/Live_Demo-lintcv.com-00C7B7?style=for-the-badge&logo=vercel)](https://lintcv.com)

Welcome to **LintCV**! LintCV is a full-stack MERN application designed to help job seekers land their dream jobs. By uploading a CV and a target job description, users receive comprehensive, AI-powered feedback—including skill extraction, missing keyword identification, and a detailed match score.

---

## ✨ Key Features

- **📄 Smart Resume Upload:** Supports PDF and DOCX parsing (up to 5MB).
- **🧠 AI-Powered Analysis:** Powered by Anthropics's Claude API, providing:
  - Match score (0-100)
  - Extracted skills & missing keywords
  - Actionable suggestions to improve the resume
- **📊 Analysis Dashboard:** Keeps a paginated history of past analyses for comparison.
- **🔐 Robust Security:** 
  - JWT authentication stored securely in `httpOnly` cookies.
  - Email verification & Password resets.
  - TOTP-based Multi-Factor Authentication (MFA) support (Google Authenticator compatible).
- **💳 Seamless Subscriptions:** Integrated with iyzico for secure payment processing.
- **🌍 Bilingual Interface:** Built-in English and Turkish support using `i18next`.
- **🌗 Theme Toggle:** Beautiful Dark and Light mode options.
- **🚀 Performance & SEO:** Optimized with `react-helmet` and comprehensive meta tags.

---

## 📸 Application Showcase

Here's a glimpse into the LintCV experience:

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

LintCV is built utilizing a modern, scalable tech stack aimed at high performance and robust security.

### Core Technologies
- **Frontend:** React 18 (Vite), Tailwind CSS, React Router v6, i18next
- **Backend:** Node.js, Express.js (ES Modules)
- **Database:** MongoDB via Mongoose ODM
- **AI Integration:** Claude API (Anthropic) for deep semantic analysis
- **File Parsing:** `pdf-parse` (for PDFs) & `mammoth` (for DOCX files)
- **Email Delivery:** Nodemailer (SMTP)
- **Payments:** iyzico

### High-Level Architecture Flow
1. **Frontend Request:** The React frontend (deployed on Vercel) sends resume and job description text to the API layer.
2. **File Processing:** Uploaded files are handled via `multer`, securely stored transiently, and parsed into raw text.
3. **AI Analysis Pipeline:** The Express backend constructs a structured prompt combining the extracted texts and queries the Claude AI API.
4. **Data Persistence:** The AI's response (match score, extracted skills, etc.) is stored in MongoDB Atlas, linked to the authenticated user.
5. **Response Delivery:** The backend formats the complex AI response and returns it to the client for rendering an interactive report.

### Security First Approach
- **Auth Flow:** Uses a short-lived access token + refresh token pattern. Tokens are strictly stored in `httpOnly` cookies—mitigating XSS risks.
- **Middleware Protections:** Implementation of Helmet (HTTP headers), CORS constraints, `express-rate-limit` (especially for expensive AI calls), and strict `express-validator` rules.
- **Data Safety:** MongoDB injection prevention via Mongoose schema validation. No stack traces or sensitive info exposed in production error responses.

---

## 🏗️ Project Structure Context

For developers curious about how LintCV is structured:

```text
airesumeanalyzer/
├── client/                 # React frontend (Vite)
│   ├── public/
│   └── src/
│       ├── components/     # Reusable UI components
│       ├── pages/          # Route-level page components
│       ├── services/       # API call layer (axios instances)
│       ├── context/        # Auth & Theme Contexts
│       ├── hooks/          # Custom reusable React hooks
│       ├── utils/          # Helper/utility functions
│       └── i18n/locales/   # EN / TR translations
├── server/                 # Express backend
│   ├── config/             # DB connection, environment config
│   ├── controllers/        # Route handler business logic
│   ├── middleware/         # Auth, error handling, rate limiting, file upload
│   ├── models/             # Mongoose schemas/models
│   ├── routes/             # Express API route definitions
│   ├── services/           # Business logic (AI analysis, file parsing, email)
│   ├── uploads/            # Temporary file storage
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
