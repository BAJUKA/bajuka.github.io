---
layout: about
title: About
permalink: /
subtitle: PhD Student &middot; Mila &ndash; Quebec AI Institute &amp; Université de Montréal

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  address: >

news: true  # includes a list of news items
latest_posts: false  # includes a list of the newest posts
selected_papers: false # includes a list of papers marked as "selected={true}"
social: false  # includes social icons at the bottom of the page
hero_links: true  # labelled contact row (Email · Scholar · ...) under the bio
---

Hi! I'm Shravan, a PhD student in computer science at [**Mila**](https://mila.quebec/en/) and the [**University of Montreal**](https://www.umontreal.ca/en/), advised by [Prof. Aishwarya Agrawal](https://www.iro.umontreal.ca/~agrawal/). Previously, I was a Research Intern at [Microsoft Research AI Frontiers](https://www.microsoft.com/en-us/research/lab/ai-frontiers/) and a Visiting Researcher at [ServiceNow Research](https://www.servicenow.com/research/).

I work on AI agents that act on people's behalf, like an agent that uses your computer for you. To do that well, an agent has to understand three things: **the task** in front of it, **the person** it's helping, and **the cultural context** it's working in. My research is organized around these three.

<div class="research-card card-agents" markdown="1">
**💻 Understanding the task.** Agents still struggle to see a screen and act on it reliably, so I've focused on the data and benchmarks needed to fix that. I built [UI-Vision](https://uivision.github.io/), a desktop benchmark covering 83 apps, and [GroundCUA](https://huggingface.co/datasets/ServiceNow/GroundCUA), 3.56M human-labeled UI elements that we used to train the [GroundNext](https://huggingface.co/ServiceNow/GroundNext-7B-V0) models. [VideoCUA](https://arxiv.org/abs/2603.24440) adds 55 hours of people doing real computer tasks, and together these make up the [CUA-Suite](https://arxiv.org/abs/2603.24440), downloaded over 500k times. I also co-led [EnterpriseOps-Gym](https://arxiv.org/abs/2603.13594), where even frontier models fail more than half of long enterprise tasks.
</div>

<div class="research-card card-user" markdown="1">
**👤 Understanding the user.** People rarely spell out everything they want, and their preferences only become clear over time. I'm working on agents that pick up a person's routines and preferences by watching how they use their computer, so they can offer help at the right moment instead of waiting to be asked. I started this work during my internship at Microsoft Research.
</div>

<div class="research-card card-culture" markdown="1">
**🌍 Understanding the cultural context.** An agent used around the world can't assume one kind of user. I've studied how well vision-language models understand different cultures ([CulturalVQA](https://culturalvqa.org/)), whether image generators meet cultural expectations ([CulturalFrames](https://culturalframes.github.io/)), how to collect preferences from diverse communities ([LIVS](https://arxiv.org/abs/2503.01894)), and how a model's values shift during post-training ([Value Drifts](https://arxiv.org/abs/2510.26707)). I also co-organize the [VLMs-4-All](https://sites.google.com/view/vlms4all/about?authuser=0) and [MAPS](https://sites.google.com/view/maps-cvpr/) workshops at CVPR on this topic.
</div>

I'm also curious about what happens inside these models. I've worked on interpreting visual tokens in LLMs ([LatentLens](https://arxiv.org/abs/2602.00462)), finding where VLMs fail using RL ([paper](https://arxiv.org/abs/2604.04733)), and making them [robust to adversarial attacks](https://aclanthology.org/2024.findings-emnlp.990/).

Outside research, I love to cook 🍳 (and [blog](/blog/) about it), and I'm fascinated by history, culture, and archaeology.

**I'm always happy to chat** about research, collaborations, or grad school at Mila. Feel free to reach out by email or DM me on Twitter!
