---
title: "Askep"
subtitle: "An AI learning assistant for Indonesia's health competency exam (undergraduate thesis)"
collection: portfolio
layout: project
order: 2
year: "2026"
role: "iOS Developer & Researcher"
stack: ["SwiftUI", "Golang", "React", "Gemini API"]
cover: "" # e.g. /images/projects/askep.jpg
excerpt: "A native iOS app for health-science students preparing for the national competency exam (UKOM), with an LLM chatbot that explains exam questions."
---

<section class="project-section" markdown="1">

## Project Overview

Appskep (PT Aplikasi Kriya Pratama) helps nursing, midwifery, and nutrition students prepare for Indonesia's national competency exam (UKOM). Many of its users were on iOS but had no native app, and explanations of exam questions depended on human tutors, so students often waited for answers about clinical reasoning.

For my undergraduate thesis, I built a native iOS app with try-out exams and a chatbot, Askep, that explains exam questions right away.

Thesis: *Development of an iOS-Based Mobile Application for UKOM Learning Access at PT Aplikasi Kriya Pratama*, Universitas Andalas, 2026. Supervisor: Husnil Kamil, M.T.

</section>

<section class="project-section" markdown="1">

## What I Did

- Built the iOS app with SwiftUI and the MVVM architecture.
- Designed and integrated a Golang backend that manages try-out data and connects the app to the Gemini API.
- Designed the interaction flow for AI-assisted learning, from the try-out screen to discussing a question with the chatbot.
- Gathered requirements through observation, interviews, document analysis, and a literature review, then tested the system with black-box testing and user acceptance testing (UAT).

</section>

<section class="project-section" markdown="1">

## Tech Stack

{% include project-stack.html %}

Swift and SwiftUI for the app, a Golang REST API, and the Gemini API for the chatbot. The wider system also uses a React admin dashboard and the Midtrans payment gateway.

</section>

<section class="project-section" markdown="1">

## Results & Limitations

- User acceptance testing reached 96%. <!-- TODO: add the number of respondents, e.g. "96% (n = __)" -->
- The hardest part was the AI: reducing biased or off-context answers and fitting them to the medical context through prompt engineering and context tuning on the backend.
- Nursing experts have not yet validated the chatbot's answers, and the evaluation involved a limited group of users.

</section>

<section class="project-section" markdown="1">

## What I'm Exploring

- How do learners decide whether to trust an AI tutor's explanation in high-stakes fields such as health?
- How can domain experts check LLM-generated learning content without reviewing every answer by hand?

</section>

<section class="project-section" markdown="1">

## Links

- [Source code on GitHub](https://github.com/uixvandev/appskep)

</section>
