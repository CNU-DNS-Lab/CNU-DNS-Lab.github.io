---
title: Projects
nav:
  order: 2
  tooltip: Research Focus, Projects, Software, etc.
---

# {% include icon.html icon="fa-solid fa-wrench" %}Projects

<p class="center">
Find Current <a href="#current-research-focus">Research Focus</a>, <a href="#current-projects">Projects</a>, and <a href="#open-source-resources">Open-Source Software</a> here.
</p>

{% include section.html %}


## Current Research Focus:

{% capture text %}

We are researching effective and efficient deep learning based computer vision models for plant disease identification. Traditional manual field scouting is laborious, time intensive, and can be prone to errors, using DL vision models to find diseases can speed up scouting and reduce error rates, helping to reduce the loss in yield and improve food production and security. The current focus is on improving model architectures, reducing model size and distributed learning.
{% include tags.html tags="Digital Agriculture, AICONV, GITRC" %}

{% endcapture %}

{%
  include feature.html
  image="images/projects/digital_agriculture.jpg"
  title="Digital Agriculture"
  text=text
%}
<!-- (Photo by Mark Stebnicki: https://www.pexels.com/photo/hand-holding-piece-of-plant-16678079/) -->




{% capture text %}

We are researching federated learning and distributed AI frameworks for privacy-preserving, scalable learning across decentralized data. Traditional centralized training requires pooling raw data in one place, which creates privacy, ownership, and bandwidth bottlenecks under non-IID conditions; federated learning lets edge nodes train collaboratively without sharing raw data. Our current focus is on adaptive clustering, sensitivity-aware fine-tuning, and balancing accuracy with network cost, as well as FL for speech recognition.   
{% include tags.html tags="Fed-Med, AICONV, GITRC" %}
{% endcapture %}

{%
  include feature.html
  image="images/projects/fedai.jpg"
  title="Distributed AI"
  flip=true
  style="bare"
  text=text
%}
<!-- Photo by Santhosh Kanthala: https://www.pexels.com/photo/futuristic-3d-network-structure-visualization-39612972/ -->


{% capture text %}

We are researching reliable, adaptive deep learning models for healthcare and clinical decision support across multimodal medical data. Traditional diagnostic and prognostic workflows are often time-consuming, rely on fragmented patient records, and struggle with incomplete signals or shifting clinical distributions; using AI across imaging, speech, genomic, and physiological data can speed up screening and improve diagnostic consistency, supporting better patient outcomes and timely care. Our current focus is on multimodal continual learning, self-supervised robustness, and fairness-aware federated modeling.
{% include tags.html tags="Fed-Med, AICONV, GITRC" %}
{% endcapture %}

{%
  include feature.html
  image="images/projects/medical.jpg"
  title="Healthcare & Clinical AI"
  text=text
%}
<!-- Photo by CARLOSCRUZ ARTEGRAFIA: https://www.pexels.com/photo/vital-signs-monitor-in-close-up-photography-11198232/ -->

<!-- 
<p class="center">
  <a href="#open-source-resources">Jump to Open-Source Resources</a>
</p>
 -->


{% include section.html %}



## Current Projects

<p class="center">
Current Projects carried out at DNS Lab include:
</p>

{% include search-info.html %}

{% include list.html component="card" data="projects" style="keuper" %}


{% include section.html %}


## Open-Source Resources

<p class="center">
Resource Category:
</p>

{% include tags.html tags="dataset, model, publication" %}

{% include search-info.html %}

{% include list.html component="card" data="open-source" %}
