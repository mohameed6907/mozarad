# MozaRad AI

**A second opinion on the chest X-ray.** MozaRad AI is an assistant in development by MozaicAI. It is designed to look at a chest X-ray, mark what deserves attention, explain why, and leave the decision to the physician.

[View the live site](https://mohameed6907.github.io/mozarad/)

> **Status:** in development and not yet clinically validated. For research and education only. MozaRad AI does not provide a diagnosis and does not replace a physician.

## About this repository

This repository contains the public landing page for MozaRad AI. The model and the clinical application are not part of it.

## Page highlights

- **Mosaic X-ray:** a chest X-ray built from tiles, with a movable focus frame that reveals the clear image.
- **Interactive reading:** three illustrated cases to read and compare with a reference.
- **Product overview:** from image, to structured findings, to conversation.
- **Coverage:** the 14 chest findings the model is being developed to detect.
- **Bilingual:** Arabic (right to left) and English.
- **Accessible:** keyboard controls, responsive layout and reduced-motion support.

All X-ray visuals are generated in code. The page contains no patient images or patient data, and the results shown are examples, not model output.

## Technology

| Area | Choice |
|---|---|
| Markup and styling | HTML5, CSS3 |
| Interaction and graphics | Vanilla JavaScript, Canvas API |
| Fonts | Inter, IBM Plex Sans Arabic |
| Hosting | GitHub Pages |

There are no frameworks, dependencies or build steps.

## Run locally

```bash
git clone https://github.com/mohameed6907/mozarad.git
cd mozarad
python -m http.server 8000
```

Then open http://localhost:8000.

## Structure

```text
mozarad/
|-- index.html    Page markup, styles, scripts and embedded logos
|-- README.md     Project documentation
```

## Deployment

GitHub Pages publishes the `main` branch automatically after each commit.

## Commit convention

Commits follow [Conventional Commits](https://www.conventionalcommits.org/), for example `feat:`, `fix:` and `docs:`.

## Data reference

The model is being developed on [NIH ChestX-ray14](https://arxiv.org/abs/1705.02315), a public research dataset of 112,120 chest X-rays from 30,805 patients.
