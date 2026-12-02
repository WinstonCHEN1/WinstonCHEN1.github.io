---
permalink: /
title: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

# About Me

I am a four-year undergraduate student at Southwest University. At the same time, I will begin my graduate studies at the Institute of Computing Technology, Chinese Academy of Sciences (ICT, CAS).

My research interests include:
- Information Retrieval
- Large Language Models
- Multi-Agent Systems

# News

- **2026.12** One paper accepted to AAAI 2027.
- **2026.11** One paper accepted to WSDM 2027.
- **2026.10** We have released our paper on search ranking: "GistRank: Gist-Compressed Listwise Ranking with Large Language Models."
- **2026.10** We have released our paper on MAS social simulation: "When Extremists Enter LLM Societies: Investigating Extreme Behavior in Multi-Agent Systems."
- **2026.08** We have released our paper on multi-agent collaboration: "ForestBench: A Unified Graph Framework for Evaluating Multi-Agent Collaboration."
- **2026.07** One paper accepted to WISA 2026.
- **2026.05** Started my internship at Tencent CSIG.
- **2026.01** One paper accepted to WWW 2026 Demo.
- **2025.11** One paper accepted to AAAI 2026.
- **2023.09** Started my Undergraduate at Southwest University.

# Selected Publications

{% assign selected_pubs = site.publications | reverse | limit: 5 %}
{% for post in selected_pubs %}
  {% include archive-single-no-citation.html %}
{% endfor %}