# quiz-dasp 🧠

Interactive self-assessment test engine for **DASP** (*Digitalización Aplicada a los Sectores Productivos* / Applied Digitalization to Productive Sectors).

This repository contains an original self-assessment platform and curated question set created by the repository owner with AI-assisted content generation, validation and refinement workflows.

Part of the **DevQuiz-Hub** ecosystem.

## 📚 Core Topics Covered

* **Block 1 — Foundations of Digitalization & Data Science:**
  * Data vs. information, data lifecycle, data analytics, and data science objectives.
  * Historical milestones of digitalization (from the 1947 transistor to the 2010s Big Data explosion) and organizational impact.
  * IT (Information Technology) vs. OT (Operational Technology) environments, IT/OT convergence, end-to-end digitalization, and departmental systems (ERP, HRIS, CRM, HIS, LMS).
  * Digital culture, Human-Centered Design (DCP), innovation culture, and the European Digital Competence Framework (DigComp).
* **Block 2 — Enabling Digital Technologies (THD) & Strategic Readiness:**
  * Cloud Computing, Edge Computing, and process automation.
  * Internet of Things (IoT), smart supply chains, and Augmented/Virtual Reality (AR/VR) applications.
  * Artificial Intelligence (AI), Machine Learning (ML), algorithmic bias (standardization bias), and development tools (Python, TensorFlow).
  * Big Data (the 5 Vs: Volume, Velocity, Variety, Veracity, Value) and distributed processing frameworks (Apache Spark).
  * Blockchain, Smart Contracts, and Cybersecurity (CIA triad: confidentiality, integrity, availability; MitM attacks; Zero Trust).
  * Environmental sustainability of digital technologies and strategic planning for the digital era.

## 🛠️ Data Contract & Logic

This repository implements the standardized architecture of the organization:

* `dasp_questions.json`: Holds the structured question schema (`settings`, `questions`, multiple-choice & true/false formats, and explanatory justifications).
* `quiz.js`: Core asynchronous engine handling in-place shuffling, dynamic data fetching, and client-side state management.
* `index.html`: Zero-dependency SPA frontend built with responsive modern CSS variables.

## 🚀 Live Demo

🔗 https://devquiz-hub.github.io/quiz-dasp/
