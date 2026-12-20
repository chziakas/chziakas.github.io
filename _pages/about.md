---
permalink: /
title: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

## Bio

<div class="bio-text" markdown="1">

I am a final-year [MSCA Doctoral Fellow](https://marie-sklodowska-curie-actions.ec.europa.eu/) at [Imperial College London](https://www.imperial.ac.uk/), advised by [Prof. Alessandra Russo](https://www.doc.ic.ac.uk/~acr/) and [Prof. Joey Bose](https://scholar.google.com/citations?user=ybPyI7IAAAAJ&hl=en). My research interests span recursive self-improvement, collective intelligence, and AI safety. I am particularly interested in how AI agents navigate idea spaces, learn from feedback, and collaborate to automate scientific discovery. My PhD research has focused on experiential learning for embodied agents, drawing on generative models, reinforcement learning, and test-time adaptation.

I completed a research internship at [Microsoft Research AI Frontiers](https://www.microsoft.com/en-us/research/lab/ai-frontiers/) in New York, hosted by [Siddhartha Sen](https://www.microsoft.com/en-us/research/people/sidsen/) and [John Langford](https://www.microsoft.com/en-us/research/people/jcl/). Our work on [idea basins](https://arxiv.org/abs/2610.07447) in autoresearch agents was featured in the [Hugging Face Journal Club](https://www.youtube.com/watch?v=mjCzwfAA7uo). I also worked at [Microsoft AI](https://www.microsoft.com/en-us/ai) on post-training [Microsoft 365 Copilot](https://www.microsoft.com/en-us/microsoft-365/copilot) for tool use.

I have collaborated with [Google DeepMind](https://deepmind.google/) on benchmarking LLMs on challenging STEM tasks and contributed to [Terminal-Bench-Science](https://github.com/harbor-framework/terminal-bench-science). Before my PhD, I co-founded [Athina AI (YC W23)](https://www.athina.ai/), where I led the development of the LLM evaluation and observability platform.

I also co-organise the [ICARL Seminar](https://icarl.doc.ic.ac.uk/seminar-series) at Imperial and mentor at [SPAR](https://sparai.org/). Feel free to reach out if you share similar research interests or would like to collaborate.




</div>

<h2>Selected Publications & Preprints</h2>

{% assign selected_pubs = site.publications | where: "selected", true | sort: "weight" %}
<div class="publication-list">
{% for post in selected_pubs %}
{% include publication-entry.html publication=post %}
{% endfor %}
</div>

<p style="font-size:0.85em; margin-top:0.5rem;">
  For a full list, please visit <a href="/publications/">Publications & Preprints</a> page.
</p>
<p style="font-size:0.85em;">
  &#42; indicates equal first authorship.
</p>


