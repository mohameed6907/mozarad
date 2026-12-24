# MozaRad AI

**A second opinion on the chest X-ray.** MozaRad AI is an assistant being developed by MozaicAI. It will look at a chest X-ray, mark what deserves attention, explain why, and leave the decision to the physician.

[View the live site](https://mohameed6907.github.io/mozarad/) | [Take the medical survey](https://docs.google.com/forms/d/e/1FAIpQLSeal-9MS15nj90x2NDE58edjLEEx1cnozyLmg6N1GxTs3wnvg/viewform)

> **Status:** in development and not yet clinically validated. For research and education only. MozaRad AI does not provide a diagnosis and does not replace a physician.

## About this repository

This repository contains the public landing page for MozaRad AI. The model and the clinical application are not part of it.

## Page highlights

- **Mosaic X-ray:** a chest X-ray built from tiles, with a movable focus frame that reveals the clear image.
- **Interactive reading:** three illustrated cases to read and compare with a reference.
- **Planned features:** from image, to radiological findings, to conversation.
- **Planned coverage:** 14 radiological findings on the chest X-ray.
- **Medical participation:** a survey for radiology staff in Syria, by link or QR code, and direct WhatsApp contact for collaboration.
- **Bilingual:** Arabic (right to left) and English.
- **Accessible:** keyboard controls, responsive layout and reduced-motion support.

All X-ray visuals are generated in code. The page contains no patient images or patient data, and the values shown are examples, not model output.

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
