---
permalink: /
title: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a fourth-year Ph.D. student in [Electrical and Computer Engineering](https://ece.umd.edu/) at the [University of Maryland, College Park](https://umd.edu/), advised by [Prof. Ang Li](https://www.ang-li.com/) in the CASE Lab. My research lies at the intersection of machine learning and systems.

I have worked as a Research Intern at Meta (Summer 2026) and Snowflake (Summer 2025), and as a Research & Development Engineer at Tencent (2021–2023).

[CV]({{ '/files/ZheyuShenCV.pdf' | relative_url }}) · [Email](mailto:zyshen@umd.edu) · [Google Scholar]({{ site.author.googlescholar }}) · [GitHub](https://github.com/shenzheyu) · [LinkedIn](https://www.linkedin.com/in/zheyushen/)

## Research Interests

I work on making machine learning models efficient to train, adapt, and deploy, with a focus on:

- **Efficient LLM systems:** training and serving, KV-cache compaction, and model efficiency.
- **Edge AI:** on-device inference and heterogeneous mobile computing.
- **Model adaptation and distributed learning:** parameter-efficient fine-tuning and federated learning.

## Selected Publications

[View all publications]({{ '/publications/' | relative_url }}) · <span class="publication-note">* Equal contribution</span>

{% assign selected_publications = site.data.publications | where: "selected", true %}
{% include publications-list.html publications=selected_publications heading_level=3 %}

## Education

- **University of Maryland, College Park** · 2023–present<br>
  Ph.D. in Electrical and Computer Engineering, A. James Clark School of Engineering.
- **University of Southern California** · 2019–2020<br>
  M.S. in Computer Science, Viterbi School of Engineering.
- **Northwestern Polytechnical University** · 2014–2018<br>
  B.S. in Software Engineering, School of Software.

## Professional Experience

- **Meta — Research Intern** · Summer 2026<br>
  Developed ARC-KV, a KV-cache compaction algorithm that compresses long-context KV caches in seconds while maintaining high accuracy.
- **Snowflake — Research Intern** · Summer 2025<br>
  Developed Arctic-Text2SQL-R1 (ACL Findings 2026), improving reinforcement-learning training throughput for Text-to-SQL.
- **Tencent — Research & Development Engineer** · 2021–2023<br>
  Built a TensorFlow-based online training system for sparse models and a distributed inference system serving trillion-parameter models via a parameter server.

## Honors & Awards

- Graduate School Dean's Fellowship, 2023.

## Academic Service

- Reviewer: ICLR and NeurIPS.
