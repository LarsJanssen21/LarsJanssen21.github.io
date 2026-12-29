---
layout: plain
title: Home
permalink: /
---

<link href="/css/override.css" rel="stylesheet" type="text/css">

<section class="about">
  <img src="/Images/profile_picture.jpeg" alt="" class="about-image">
  <div class="about-text">
    <p>
      I'm Lars, a Creative Media and Game Technologies student at
      Breda University of Applied Sciences (BUas), with a strong background in
      graphics programming. Recent project demands allowed me to widen my experience in and around game development.
      I write about what interests me in technology on here. Whether that's graphics and
      rendering work or anything else I do along the way. You can find those posts on the <a href="{{ '/archive.html' | relative_url }}">Articles</a> page.
    </p>
  </div>
</section>

<div class="resume-cta">
  <a href="{{ '/files/Janssen_Lars_Technical_Resume.pdf' | relative_url }}" class="resume-button" target="_blank" rel="noopener">
    View my resume
  </a>
</div>
{% assign ongoing_projects = site.data.projects | where: "status", "ongoing" %}
{% assign legacy_projects = site.data.projects | where_exp: "p", "p.status != 'ongoing'" %}

{% if ongoing_projects.size > 0 %}
## Higlight projects

<div class="project-grid">
  {% for project in ongoing_projects %}
    {% include project-card.html %}
  {% endfor %}
</div>
{% endif %}

## Legacy projects

<div class="project-grid">
  {% for project in legacy_projects %}
    {% include project-card.html %}
  {% endfor %}
</div>