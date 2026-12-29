# Puneet — Portfolio

A static HTML/CSS/JavaScript portfolio intended to be reviewed locally before publication to GitHub Pages.

## Structure

```text
puncha1580.github.io/
├── index.html              # Single-page portfolio with Tailwind CDN, dark-mode toggle
│   └── Integrated sections:
│     • Hero: AI Agent Quality Evaluation
│     • Learnings: Signature Learning Deliverables + Email Triage Mastery
│     • Simulator: Independent Technical Prototype • R&D Showcase
│     • Skills: Evaluation · Validation · Enablement
│     • Articles: Technical Writing & Applied AI + Email Triage Storyboard
│     • Case Studies: Independent Initiatives & Applied Systems + Sahayak WhatsApp Community
│     • Contact: Immediate Availability
├── README.md
├── coming-soon.html        # Placeholder for assets still pending
├── Puneet-Portfolio/       # Legacy redirect shim -> https://puncha1580.github.io/
│   └── index.html
└── assets/
    ├── experience-evidence.html  # Existing file in assets folder
    └── (other folders cleared - content now integrated into index.html)
```

## Preview locally

Open `index.html` in a browser. For a more reliable local preview, use VS Code with a local server extension. Navigation links use in-page anchor links (#hero, #learnings, #simulator, #articles, #timeline, #contact).

## Integrated Content

The following created files have been integrated into the single-page index.html structure:

### 1. Sahayak WhatsApp Mutual-Aid Community
Product Requirements Document for a ₹999/month + 5% basic salary mutual-aid society running via WhatsApp. DPDP Act, 2023 compliant features include enrolment flow, contribution reminders, status flags, document-upload collection, verification-committee workflow, monthly stipend disbursement, and audit-ready reporting.

### 2. Learning Email Triage
9-scene interactive learning module for designing AI agents that classify, prioritize, and route incoming emails with proper security oversight and least-privilege permissions. Covers requirements discovery, agent architecture, classification & prioritisation rules, security & human oversight (mandatory safety gate), least-privilege configuration, stakeholder defence, and performance evaluation.

### 3. Email Triage Storyboard
Instructional design storyboard for AI agent training, featuring stakeholder role-play with Ananya (Operations Manager) and Rahul (Information Security Officer), covering requirements analysis, workflow design, security boundaries, and competency assessment.

## Design and implementation notes

- Plain HTML, CSS, and a small optional JavaScript file; no framework or build step.
- Responsive layouts for desktop and mobile.
- Semantic landmarks, skip links, and visible keyboard focus styles.
- Reduced-motion preference is respected.
- Portfolio copy distinguishes historical sample work, concepts in development, and future additions.

## Before publishing

1. Review all integrated content for accuracy.
2. Test all in-page navigation links at desktop and mobile widths.
3. Publish the folder to the intended GitHub repository only after review.

## Note on assets folders

The `assets/cv/`, `assets/documents/`, `assets/games/`, and `assets/learning/` folders have been cleared as their content is now integrated into the index.html single-page structure. The `assets/experience-evidence.html` file remains in the assets folder.
# Last updated: 2026-12-29 17:32:05