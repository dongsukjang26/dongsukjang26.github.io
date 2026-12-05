---
layout: about
title: about
permalink: /
subtitle: Researcher @ Chung-Ang University Hospital | Previously @ <a href='https://medinfolab.snu.ac.kr/'>SNU MedINFO Lab</a> and <a href='https://nlp.cs.yale.edu/'>YaleNLP</a>

profile:
  align: right
  image: profile.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Chung-Ang University Hospital</p>
    <p>Seoul, South Korea</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

😁 Welcome! I am a researcher at Chung-Ang University Hospital, where I build and evaluate LLM agents that help clinicians retrieve research cohorts from the hospital's clinical data warehouse. I received my M.S. from Seoul National University in the [MEDINFO Lab](https://medinfolab.snu.ac.kr/), advised by Professor [Jinwook Choi](https://scholar.google.com/citations?user=At673E8AAAAJ&hl=en), and spent a year as a visiting student in [YaleNLP](https://nlp.cs.yale.edu/) at Yale University, advised by Professor [Arman Cohan](https://scholar.google.com/citations?user=baI7IY0AAAAJ&hl=en).

My research asks **why and when AI models fail in clinical use**, and how to build evaluations and methods that expose and fix those failures. I am especially interested in three directions:

- **Evidence set selection for medical RAG.** Most rerankers rank passages by relevance alone, but complex clinical questions need a set of complementary, non-redundant evidence. I am building a physician-annotated benchmark of sufficient evidence sets and developing selectors that optimize directly for the factual completeness of the final answer.
- **Real-world evaluation of clinical data agents.** Existing benchmarks test agents on public or simulated records with exact-match scores. Building on CDWAgent, my clinician-in-the-loop cohort agent, I want to evaluate agents across hospitals on the OMOP Common Data Model, measuring local-code retrieval, research usability, and whether agents report the variables they leave out.
- **Multimodal models for longitudinal clinical reasoning.** Radiologists compare current images with prior scans and the patient's history. I want to test whether vision-language models detect clinically meaningful change over time, and whether patient history pulls them toward a diagnosis the image does not support.

Long term, I want to help build a science of clinical AI evaluation, so that AI tools earn trust in hospitals the way new drugs do: through rigorous testing on the populations and workflows they will actually serve.

My path into AI began during my undergraduate studies in **Integrative Biotechnology** at [Sungkyunkwan University](https://en.wikipedia.org/wiki/Sungkyunkwan_University), where an introductory AI course drew me into deep learning and machine learning.

One of the most significant turning points in my life was my time in the [**KATUSA (Korean Augmentation to the United States Army)**](https://en.wikipedia.org/wiki/Korean_Augmentation_to_the_United_States_Army). It was during military service that I discovered my love for reading after picking up **Higashino Keigo's** [_"The Miracles of the Namiya General Store"_](https://en.wikipedia.org/wiki/Miracles_of_the_Namiya_General_Store). This marked the beginning of a new routine: daily journaling, reading books, and working out—habits that dramatically changed the direction of my life.

Outside research, I enjoy **tennis**, **reading**, and **video games**. 🎾
