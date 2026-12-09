# 🚀 Atef Ahabab — Personal Portfolio

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-Build_Tool-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Styling-06B6D4?logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-Animations-0055FF?logo=framer&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-Deployed-222222?logo=githubpages&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?logo=githubactions&logoColor=white)
![License](https://img.shields.io/badge/Portfolio-Personal-blue)

**Cloud & DevOps | AI/ML | QA Automation | Full-Stack Engineering**

**Live Portfolio:** [atef123ahabab.github.io/portfolio](https://atef123ahabab.github.io/portfolio/)

## 📖 Project Overview

A modern, responsive personal portfolio website built to showcase my technical skills, professional certifications, academic background, and software engineering projects.

The portfolio highlights my experience and interests across **Cloud Computing, DevOps, Artificial Intelligence, Machine Learning, Software Quality Assurance, and Full-Stack Development**.

Built as a single-page application (SPA) using React, TypeScript, and Vite, with smooth animations, a custom dark theme, and responsive layouts.

## ✨ Key Features

- **Responsive Navigation:** Sticky navbar with active-section highlighting and mobile hamburger menu.
- **Dynamic Hero Section:** Animated typing effects showcasing different professional roles, profile image, and social links.
- **About Me:** Personal introduction with professional statistics and background.
- **Skills Matrix:** Organized technical skills covering programming, testing, automation, API testing, and Cloud/DevOps.
- **Project Showcase:** Featured projects with alternating layouts, GitHub links, and live demonstrations.
- **Image Carousels:** Interactive project screenshot galleries with navigation arrows and dot indicators.
- **Oracle Certifications:** Dedicated certification section featuring 8 Oracle Cloud and Data-related credentials.
- **Professional Training:** Additional industry training and certifications, including Ostad SQA.
- **Education Timeline:** Academic background displayed in a clean timeline layout.
- **Contact Section:** Direct email, social media links, and location information.
- **Dark Theme:** Minimal dark interface with warm red accents, custom typography, gradients, and subtle textures.

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Frontend | React 18, TypeScript |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Animations | Framer Motion |
| Icons | Lucide React |
| Typography | Fontsource |
| Fonts | Inter, Space Grotesk, JetBrains Mono |
| Linting | Oxlint |
| Deployment | GitHub Pages |
| CI/CD | GitHub Actions |

## 📂 Project Structure

```text
portfolio/
│
├── public/
│   ├── certs/                  # Oracle and Ostad certification PDFs
│   └── projects/               # Project screenshot assets
│
├── src/
│   ├── components/
│   │   ├── layout/             # Navbar and Footer
│   │   ├── sections/           # Portfolio sections
│   │   │   ├── Hero
│   │   │   ├── About
│   │   │   ├── Skills
│   │   │   ├── Projects
│   │   │   ├── Certifications
│   │   │   ├── OtherCertifications
│   │   │   ├── Education
│   │   │   └── Contact
│   │   │
│   │   └── ui/                 # ProjectCard, SectionHeader
│   │
│   ├── data/                   # Portfolio content and data
│   │
│   ├── App.tsx                 # Main application layout
│   ├── index.css               # Global styles and CSS variables
│   └── main.tsx                # Application entry point
│
├── tailwind.config.js          # Theme, colors, fonts, animations
├── vite.config.ts              # Vite and GitHub Pages configuration
└── README.md
```

## 🏆 Certifications

The portfolio showcases professional certifications across Oracle Cloud Infrastructure, AI, Data Science, and Databases.

### Oracle Cloud Infrastructure – 2025

- Oracle Cloud Infrastructure 2025 Certified DevOps Professional
- Oracle Cloud Infrastructure 2025 Certified Generative AI Professional
- Oracle Cloud Infrastructure 2025 Certified Multicloud Architect Professional
- Oracle Cloud Infrastructure 2025 Certified Data Science Professional
- Oracle Cloud Infrastructure 2025 Certified AI Foundations Associate
- Oracle Cloud Infrastructure 2025 Certified Foundations Associate

### Data & Database Certifications

- MySQL HeatWave Implementation Certified Associate
- Oracle Data Platform 2025 Foundations Associate

### Professional Training

- Software Quality Assurance – Manual & Automation Testing (Ostad)

## 💻 Featured Projects

### 1. AI-Powered Resume Screener

A semi-automated recruitment tool that uses AI to analyze, score, and rank resumes against job requirements.

**Technologies:** Python, Streamlit, Qwen 27B, Groq, pytest.

### 2. Resume & Job Portal Control Center

A full-stack recruitment platform featuring 22 REST API endpoints and comprehensive UI/API automation testing.

**Technologies:** React, Node.js, MongoDB, Playwright, Newman.

### 3. Any Car Solution

A production-ready MERN-based car rental platform featuring real-time communication, an AI assistant, and end-to-end QA automation.

**Technologies:** React 19, Express 5, Socket.io, MongoDB.

### 4. Unsupervised Neural Network for Music Generation

A deep learning project exploring symbolic music generation using multiple neural network architectures trained on the MAESTRO dataset.

**Technologies:** Python, PyTorch, LSTM, VAE, Transformer.

## 🎨 Design & UI Highlights

- Custom dark color palette with `#0a0a0a` background.
- Warm red accent colors inspired by the Shelley-style aesthetic.
- Inter, Space Grotesk, and JetBrains Mono typography.
- Smooth scroll-triggered animations.
- Interactive project image carousels.
- Responsive layouts for desktop, tablet, and mobile.
- Subtle grain and gradient visual effects.

## ⚙️ Local Development

### Prerequisites

- Node.js
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Atef123Ahabab/portfolio.git

cd portfolio
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Start Development Server

```bash
npm run dev
```

Open the following URL in your browser:

```text
http://localhost:5173
```

### 4. Build for Production

```bash
npm run build
```

The production-ready files will be generated inside the `dist/` directory.

## 🚀 Deployment

The portfolio is deployed using **GitHub Pages** with GitHub Actions.

### Deployment Workflow

1. Push changes to the `main` branch.
2. GitHub Actions triggers the deployment workflow.
3. Vite builds the React application.
4. The generated `dist/` directory is deployed to GitHub Pages.
5. The updated portfolio becomes available online.

**Important Configuration:**

Make sure the `vite.config.ts` file contains the correct base path:

```typescript
export default defineConfig({
  base: '/portfolio/',
  // Other configurations
})
```

This ensures that static assets load correctly when hosted under the GitHub Pages repository URL.

## 🔗 Important Links

- **Live Portfolio:** https://atef123ahabab.github.io/portfolio/
- **GitHub Profile:** https://github.com/Atef123Ahabab
- **Portfolio Repository:** https://github.com/Atef123Ahabab/portfolio

## 👨‍💻 About Me

**Atef Ahabab**

Oracle Cloud Infrastructure 2025 Certified DevOps Professional.

Interested in building scalable cloud solutions, intelligent AI-powered applications, reliable software systems, and automated testing frameworks.

**Areas of Interest:**
- Cloud Computing & DevOps
- Artificial Intelligence & Machine Learning
- Software Quality Assurance & Test Automation
- Full-Stack Web Development
- API Development & Testing

## 📄 Credits & Acknowledgements

- Designed and developed by **Atef Ahabab**.
- Icons provided by [Lucide](https://lucide.dev/).
- Fonts provided by [Fontsource](https://fontsource.org/).
- Animations powered by [Framer Motion](https://www.framer.com/motion/).
- Hosted using [GitHub Pages](https://pages.github.com/).

---

⭐ **Thanks for visiting my portfolio!** Feel free to explore my projects, certifications, and technical work.
