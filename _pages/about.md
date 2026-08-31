---
permalink: /
title: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a master's student in Computer Science at [Carnegie Mellon University](https://www.cs.cmu.edu/), where I am fortunate to be advised by [Tianqi Chen](https://tqchen.com/) as a member of the [Catalyst Group](https://catalyst.cs.cmu.edu/). I am also a student researcher at the [UC Berkeley Sky Computing Lab](https://sky.cs.berkeley.edu/), working with [Ion Stoica](https://people.eecs.berkeley.edu/~istoica/).

My research focuses on machine learning systems, particularly efficient LLM inference and infrastructure for reinforcement learning.

{% include base_path %}

Publications
======
{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}

Blog Posts
======
{% for post in site.posts %}
  {% include archive-single.html %}
{% endfor %}
