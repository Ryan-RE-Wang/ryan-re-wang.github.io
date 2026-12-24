---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

* [View Full CV (PDF)](https://docs.google.com/document/d/1e2QlMhJlNJxPSR26BIHfBYceF4vUm14Fmq6HIlzBd90/export?format=pdf)

Education
======
* Ph.D in Computer Science, University of Massachusetts Amherst, 2028 (expected) — *Passed Portfolio with Distinction*
* M.S. in Computer Science, University of Massachusetts Amherst, 05/2026 
* B.S. in Computer Science, National Tsing Hua University, 06/2022

Experience
======
* 09/2023 - present: Research assistant, University of Massachusetts Amherst, Advanced Human Health Analytics Lab.
  * Advised by Prof. Sunghoon Ivan Lee
  * Developed the Digital Arm Performance Scale (DAPS), a wrist-worn accelerometer digital biomarker for monitoring upper-limb recovery after stroke; DAPS reduces estimated clinical-trial sample size by 60% and supports remote recovery monitoring. Published in Science Translational Medicine.
  * Improved DAPS’s correlation with traditional clinical assessments by 29% using representations from a wearable foundation model, and analyzed the foundation model’s interpretability. Accepted at AAAI Bridge, to appear in PMLR.
  * Built ML models combining baseline clinical and kinematic data that reduced 3-month outcome prediction error by 31–52%, enabling earlier identification of at-risk patients and personalized rehabilitation planning. Manuscript under review at IEEE EMBC 2027.
  * Engineered a kinematic feature from wrist-worn accelerometer data that quantifies compensatory movements, achieving a Spearman’s correlation of 0.65 with compensation scores and providing an objective metric for long-term monitoring. Manuscript in preparation.


* 06/2025 - 09/2025: Research Mentor, University of Massachusetts Amherst
  * Supervised undergraduate research on predictive modeling of stroke risk using electronic health records (EHR).
    
* 09/2020 - 03/2023: Research Assistant, National Tsing Hua University, Human-Centered Machine Intelligence Lab.
  * Advised by Prof. Po-Chih Kuo
  * Demonstrated that deep learning models can infer demographic attributes from chest X-rays, identifying critical fairness risks in clinical AI. Published in The Lancet Digital Health.
  * Proposed a novel image augmentation method that reduced error disparities across demographic groups by 5–22% in chest X-ray anomaly detection. Published in eBioMedicine.
  * Developed a multimodal diagnostic model for COPD classification (AUC=0.76) using model-fusion ML techniques to integrate clinical data and chest X-ray. Published in International Journal of Medical Informatics. 

* 01/2026 - 12/2026: Teaching Assistant, University of Massachusetts Amherst
  * COMPSCI 160 Object-Oriented Programming: Hosted lab and review sections, graded assignments, labs, and quizzes.
* 09/2021 - 02/2022: Teaching Assistant, National Tsing Hua University
  * Discrete Mathematics: Designed and graded assignments and exams.
  * Introduction to Machine Learning: Designed assignments, labs, and exams. 

Awards
======
* College Student Research Creative Award, Ministry of Science and Technology (MOST), Taiwan, 2023 
* Undergraduate Research Fellowship, Ministry of Science and Technology (MOST), Taiwan, 2022
* Second Runner-up, SG Healthcare AI Datathon & EXPO, 12/2021

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
Service
======
* Peer reviewer: ICLR 2026 Workshop DATA-FM
* Peer reviewer: EMBC 2026 - Abstracts

Skills
======
* Programming: C++, Python (NumPy, SciPy, PyTorch, TensorFlow, scikit-learn, Matplotlib), Git
* Research: Representation learning, Self-supervised learning, Foundation models, Wearable time series, Multimodal learning, Robustness & fairness, Digital biomarkers, Clinical validation, Outcome prediction, Simulated clinical trial 
* Business (NSF I-Corps): Customer discovery, Market analysis, Business model design
* Languages: English (fluent), Mandarin Chinese (native) 
