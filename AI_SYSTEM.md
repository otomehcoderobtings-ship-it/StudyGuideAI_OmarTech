# OmarTech Learn AI System Blueprint

This static GitHub Pages build uses a browser-only AI-style pipeline. It does not send files to a server.

## Mission

Turn messy uploaded study files into clean study blocks, micro-lessons, diagrams, adaptive questions, and research links.

## What it throws away

- Cover-page metadata: names, student names, authors, teachers, classes, subjects, dates, schools, and institutions.
- Arabic metadata such as الاسم, اسم الطالب, المعلم, المادة, العنوان, and التاريخ.
- Page numbers, slide numbers, repeated headers, repeated footers, filenames, and file extensions.
- URLs, email addresses, social links, navigation labels, and web boilerplate.
- Image/object/figure/table placeholders with no learning content.
- OCR hyphenation, soft hyphens, HTML entities, and symbol-heavy noise.

## What it keeps

- Definitions, examples, formulas, worked steps, Arabic vocabulary, causes/effects, timelines, contrasts, and testable facts.

## Lesson outputs

Every generated lesson can include:

- A short teaching explanation.
- Key points.
- A concept diagram.
- A Google search link, a diagram/image search link, and a video explainer search link.
- A question bank with multiple-choice, true/false, and typed-answer questions.

## Google search limitation

Because this is a frontend-only GitHub Pages app, it cannot safely crawl Google by itself. The app generates the best query it can and opens Google search pages in a new tab. Automatic search ingestion requires a backend or an official search API.
