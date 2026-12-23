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
      Breda University of Applied Sciences (BUas), with a background starting off in
      graphics programming. I'm currently exploring a bunch of different things in and around game development.
      I write about what interests me in technology on here. Whether that's graphics and
      rendering work or anything else I do along the way. You can find those posts on the
      <a href="{{ '/archive.html' | relative_url }}">Articles</a> page.
    </p>
  </div>
</section>

{% assign ongoing_projects = site.data.projects | where: "status", "ongoing" %}
{% assign legacy_projects = site.data.projects | where_exp: "p", "p.status != 'ongoing'" %}

{% if ongoing_projects.size > 0 %}
## Ongoing projects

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

<!--
## Ongoing projects

<div class="project-grid">
  {% for project in site.data.projects %}
  {% if project.status == "ongoing" %}
  <div class="project-card project-card--ongoing">
    <h3 class="project-card-title"><b>{{ project.title }}</b></h3>
    {% if project.image %}
    <img src="{{ project.image | relative_url }}" alt="{{ project.title }}" class="project-card-image" >
    {% endif %}
    {% if project.video %}
    <video src="{{project.video | relative_url}}" alt="{{project.title}}" class="project-card-image" autoplay muted loop></video>
    {% endif %}
    <div class="project-card-body">
      {% if project.tags %}
      <div class="project-card-tags">
        {% for tag in project.tags %}<span class="project-tag">{{ tag }}</span>{% endfor %}
      </div>
      {% endif %}
      <p>{{ project.description }}</p>
      <p><b>Duration: </b> {{project.duration}}</p>
      {% if project.contributions %}
      <p>
        <b>Contributions: </b> 
        {% for contribution in project.contributions %}
          {{contribution}} {% unless forloop.last %} | {% endunless %}
        {% endfor %}
      </p>
      {% endif %}
      {% if project.team %}
      <p>
        <b>Team: </b> {{ project.team }}
      </p>
      {% endif %}
      {% assign related_posts = site.posts | where: "project", project.slug %}
      {% if related_posts.size > 0 %}
      <div class="project-card-writeups">
        <p><b>Related articles:</b>
        {% for post in related_posts %}
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a> {% unless forloop.last %} | {% endunless %}
        {% endfor %}
        </p>
      </div>
      {% endif %}
      <div class="project-card-links">
        {% if project.link %}<a href="{{ project.link }}">Demo</a>{% endif %}
        {% if project.repo %}
          <a href="{{ project.repo }}">Code repository</a>
        {% elsif project.code_note %}
          <span class="project-code-note">{{ project.code_note }}</span>
        {% endif %}
      </div>
      {% if project.date %}  
      <div class="project-card-date">{{project.date}}</div> 
      {% endif %}
    </div>
  </div>
  {% endif %}
  {% endfor %}
</div>


## Legacy projects

<div class="project-grid">
  {% for project in site.data.projects %}
  {% if project.status == "legacy" %}
  <div class="project-card">
    <h3 class="project-card-title"><b>{{ project.title }}</b></h3>
    {% if project.image %}
    <img src="{{ project.image | relative_url }}" alt="{{ project.title }}" class="project-card-image" >
    {% endif %}
    {% if project.video %}
    <video src="{{project.video | relative_url}}" alt="{{project.title}}" class="project-card-image" autoplay muted loop></video>
    {% endif %}
    <div class="project-card-body">
      {% if project.tags %}
      <div class="project-card-tags">
        {% for tag in project.tags %}<span class="project-tag">{{ tag }}</span>{% endfor %}
      </div>
      {% endif %}
      <p>{{ project.description }}</p>
      <p><b>Duration: </b> {{project.duration}}</p>
      {% if project.contributions %}
      <p>
        <b>Contributions: </b> 
        {% for contribution in project.contributions %}
          {{contribution}} {% unless forloop.last %} | {% endunless %}
        {% endfor %}
      </p>
      {% endif %}
      {% if project.team %}
      <p>
        <b>Team: </b> {{ project.team }}
      </p>
      {% endif %}
      {% assign related_posts = site.posts | where: "project", project.slug %}
      {% if related_posts.size > 0 %}
      <div class="project-card-writeups">
        <p><b>Related articles:</b>
        {% for post in related_posts %}
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a> {% unless forloop.last %} | {% endunless %}
        {% endfor %}
        </p>
      </div>
      {% endif %}
      <div class="project-card-links">
        {% if project.link %}<a href="{{ project.link }}">Demo</a>{% endif %}
        {% if project.repo %}
          <a href="{{ project.repo }}">Code repository</a>
        {% elsif project.code_note %}
          <span class="project-code-note">{{ project.code_note }}</span>
        {% endif %}
      </div>
      {% if project.date %}  
      <div class="project-card-date">{{project.date}}</div> 
      {% endif %}
    </div>
  </div>
  {% endif %}
  {% endfor %}
</div>
-->