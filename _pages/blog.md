---
layout: site
permalink: /blog/
title: Blog
description: Writing by Alex Chen on AI systems, generative AI inference, GPU kernels, reinforcement learning for LLMs, and robot learning.
nav: true
nav_order: 1
---

<h2 class="ctitle">writing</h2>
<ul class="nodot">
  {% for post in site.posts %}
    <li>
      <span class="wdate">{{ post.date | date: "%b %Y" }}</span>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ul>
