---
title: "Studify"
subtitle: "Turning scholarship guides into checklists that cite their source"
collection: portfolio
layout: project
order: 1
year: "2026"
role: "Solo Developer"
stack: ["React Router", "TypeScript", "Supabase", "DeepSeek API", "Zod"]
cover: "/images/projects/studify.webp" # e.g. /images/projects/studify.jpg
excerpt: "A scholarship preparation workspace that uses an LLM to turn official scholarship pages and PDF guides into checklists, with every requirement linked to its source text."
---

<section class="project-section" markdown="1">

## Project Overview

Scholarship guides are long, spread across web pages and PDFs, and easy to misread. In Studify, an applicant submits an official scholarship page or PDF guide and gets back a checklist of requirements. Each requirement is linked to the exact text in the source it came from. The applicant reviews the list, turns it into tasks, confirms the deadline, and tracks progress until submission.

Studify is an MVP that I build and maintain on my own.

{% include project-figure.html src="/images/projects/studify-dashboard.webp" alt="Studify dashboard" caption="The dashboard: every scholarship being prepared, with its deadline, progress, and items that still need review." %}

</section>

<section class="project-section" markdown="1">

## What I Did

I built the whole system myself: product design, frontend, backend, database, the LLM pipeline, and tests. Most of my design decisions aim at one thing, keeping the model's output checkable.

- The model must attach a short excerpt copied from the source to every requirement, and the prompt tells it not to invent missing facts.
- Every response is validated against a schema. When validation fails, the error goes back to the model for one repair attempt. Malformed items are fixed or dropped, so one bad item does not fail the whole analysis.
- Each excerpt is matched against the source text and highlighted in a source view. When an excerpt cannot be found in the source, the app shows a warning, because the model may have cited something that is not there.
- Results start in a Needs Review state, and deadline reminders only start after the applicant confirms the deadline.

{% include project-figure.html src="/images/projects/studify-application.webp" alt="Studify application detail page" caption="One scholarship application: the requirements extracted from the official guide, the tasks made from them, and the deadline the applicant confirmed." %}

</section>

<section class="project-section" markdown="1">

## Tech Stack

{% include project-stack.html %}

React Router v7 and React 19 for the app, DeepSeek through an OpenAI-compatible API for extraction, Supabase (Postgres, Auth, row-level security) for data, Cloudflare R2 for files, Inngest and Resend for background jobs and email, Vitest and Playwright for tests, deployed on Railway.

</section>

<section class="project-section" markdown="1">

## Results & Limitations

- Extraction, citation highlighting, review, and task tracking work end to end. I have not evaluated them systematically yet.
- The citation check only confirms that the quoted text exists in the source. It does not confirm that the text supports the requirement.
- Only official HTML pages and text-based PDFs are supported. Scanned documents are not.

</section>

<section class="project-section" markdown="1">

## What I'm Exploring

- How can an AI system show which parts of its output are grounded in a source and which are not?
- When should an AI draft need human confirmation, and how can that review be quick enough that people actually do it?
- How can we measure the reliability of LLM extraction on long, real documents such as scholarship guides?

</section>
