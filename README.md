# SCI Pleadings Drafter (Web)

A single-page web app that drafts interlocutory applications and Vakalatnama in the format used in the **Supreme Court of India**. It runs entirely in the browser — nothing is uploaded to any server — and produces a ready-to-edit `.docx`.

Built for the Chambers of **Talha Abdul Rahman, Advocate-on-Record (Code 2467)**.

## Live app

Once GitHub Pages is enabled (see below), the app is available at:

```
https://YOUR-USERNAME.github.io/sci-pleadings-drafter/
```

## Documents it can draft

1. Application Seeking Condonation of Delay in Filing
2. Application Seeking Condonation of Delay in Refiling
3. Application for Directions
4. Application Seeking Exemption from Filing Official Translation
5. Application Seeking Exemption from Filing Certified Copy of the Impugned Order
6. Application Seeking Permission to Bring on Record Additional Documents
7. Application Seeking Permission to File the Special Leave Petition
8. Vakalatnama with Memo of Appearance (fits on a single A4 page)

## Features

- **Paste a screenshot.** Paste an image (Ctrl / Cmd + V), drop it, or choose a file. The text is read by on-device OCR and placed in the Quick Fill box. Nothing is sent anywhere.
- **Quick Fill.** From pasted or extracted text, the app reads the petitioner, respondent, date of the impugned order, court, case number, SLP number and jurisdiction, and fills the form. Always verify each field.
- **Paragraph 1 from your inputs.** The details of the order challenged are drafted into Paragraph 1.
- **Broad content.** Each blank-line-separated block becomes one numbered "That…" paragraph.
- **Annexure-specific prayers.** Exemption applications cite the exact annexure numbers (e.g. "…official translation of Annexure P-3, P-4 and P-7…").
- **Index page** with a plain black-bordered table when annexures are listed. No shading; black and white; print friendly.
- **Formatting.** Applications: Times New Roman 14, 1.5 line spacing, A4, wide left margin for binding. Vakalatnama and Memo of Appearance: compact, one A4 page.

## How to publish on GitHub Pages

1. Create a **public** repository named `sci-pleadings-drafter`.
2. Upload `index.html`, `.nojekyll` and this `README.md`.
3. Open **Settings → Pages**. Under "Build and deployment", set **Source: Deploy from a branch**, **Branch: main**, folder **/(root)**. Save.
4. Wait a minute, then open `https://YOUR-USERNAME.github.io/sci-pleadings-drafter/`.

The app loads two open libraries from a public CDN at runtime: `docx` (to build the Word file) and `tesseract.js` (for OCR). An internet connection is needed to open the page.

## Privacy

All processing — OCR and document generation — happens in your browser. No text, image or document is transmitted to any server.

## Disclaimer

Drafts only. Every document generated must be reviewed, corrected and settled by an Advocate before filing. Nothing here is legal advice. Court formats change; verify against the current Supreme Court Rules and Registry practice.

## Rights

© 2026 Talha Abdul Rahman. **All rights reserved.** Published for viewing. No permission is granted to copy, modify, distribute or use the code or the formats except with the prior written consent of the author.
