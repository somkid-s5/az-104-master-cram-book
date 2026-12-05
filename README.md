<div align="center">

# AZ-104 Master Cram Book

**Interactive Azure Administrator study system**

[![AZ-104 product cover](assets/readme/cover.svg)](https://somkid-s5.github.io/az-104-master-cram-book/)

[Open study site](https://somkid-s5.github.io/az-104-master-cram-book/)

![Azure](https://img.shields.io/badge/Azure-AZ--104-0078d4)
![Playwright](https://img.shields.io/badge/Playwright-Regression_tests-2ead33)

</div>

## Overview

Interactive, pass-first study system for **Microsoft AZ-104: Microsoft Azure Administrator**.

## Source of truth

The main Learn/Cram/Flashcard/Question Bank experience is generated from the user's Google Drive document:

**AZ-104 2026 Complete Exam Cheat Sheet (Pass-First)**

Documented merged source snapshot (not a claim that Microsoft's current exam outline has been independently revalidated):
- ~49,000 characters of exam-focused notes
- 15 official objectives across 5 domains
- 81 objective-completeness checklist items
- 103 high-yield flashcards
- 155 original scenario questions generated from the study notes and decision patterns

The paid Udemy practice-test files in Drive are **not copied into the site**; the question bank is original practice content.

## Features and study modes

- Full Google-Drive-backed Learn pages
- 10 Visual Labs, including in-page interactive lab modals
- Jargon Buster and visual diagrams across learning domains
- Cram Sheet with cross-topic comparisons and last-minute triggers
- 103 Flashcards
- 155-question scenario bank with domain filters and 20/50/100/all modes
- Blueprint checklist
- Local browser progress and dark/light theme

## Product preview

The cover incorporates the existing study-site screenshot. Open the live study modes for the current interactive experience.

![Study dashboard screenshot](https://raw.githubusercontent.com/somkid-s5/portfolio-site/07f798eae932ed1cb2163a86c2191651b59287e2/public/work/az-104.png)

| Study view | Link |
| --- | --- |
| Visual labs | [Labs](https://somkid-s5.github.io/az-104-master-cram-book/labs.html) |
| Flashcards | [Flashcards](https://somkid-s5.github.io/az-104-master-cram-book/flashcards.html) |
| Practice questions | [Question bank](https://somkid-s5.github.io/az-104-master-cram-book/quiz.html) |
| Terminology | [Jargon Buster](https://somkid-s5.github.io/az-104-master-cram-book/jargon.html) |


<!-- readme-gallery:start -->
## Live website screenshots

Captured from the public website by the repository screenshot workflow.

### Study dashboard

![Study dashboard](assets/readme/screenshots/home.png)

### Visual labs

![Visual labs](assets/readme/screenshots/labs.png)

### Flashcards

![Flashcards](assets/readme/screenshots/flashcards.png)

### Question bank

![Question bank](assets/readme/screenshots/quiz.png)

<!-- readme-gallery:end -->

## Tech stack

HTML, CSS, JavaScript, GitHub Pages and Playwright.

## Local development

```bash
npm ci
python -m http.server 8080
```

## Verification

```bash
npm run test:ui
```

The Playwright configuration starts a local static server on port 4173 and retains traces on failure. On non-Windows development environments, install the required Playwright browser before running the tests.

## Quality gate

Every push to `main` must pass Playwright regression tests on desktop and mobile before GitHub Pages deploys. The gate checks rendering, JavaScript/console errors, broken local links, horizontal overflow, core interactions, and presence of Drive-only content such as SSPR, Azure Files identity access, Encryption at Host, Bastion and Network Watcher.

> Study aid only. Always compare changing exam scope and service behavior with current Microsoft Learn documentation.
