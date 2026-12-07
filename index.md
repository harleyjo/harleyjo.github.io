---
layout: default
title: Home
description: A small corner of the web for ideas, projects, and notes.
---

<section class="hero">
  <p class="eyebrow">WELCOME, I'M GLAD YOU'RE HERE</p>
  <h1>A place for thoughts<br>worth keeping.</h1>
  <p class="hero-copy">Fieldnotes is a personal blog about ideas, things I’m learning, and projects along the way.</p>
  <a class="button-link" href="{{ '/blog/' | relative_url }}">Read the blog <span aria-hidden="true">→</span></a>
</section>

<section class="recent-posts">
  <div class="section-heading">
    <div>
      <p class="eyebrow">FROM THE NOTEBOOK</p>
      <h2>Recent writing</h2>
    </div>
    <a class="text-link" href="{{ '/blog/' | relative_url }}">All posts →</a>
  </div>

  {% if site.posts.size > 0 %}
    <div class="post-list">
      {% for post in site.posts limit:3 %}
        <article class="post-card">
          <p class="post-date">{{ post.date | date: "%B %-d, %Y" }}</p>
          <h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
          {% if post.description %}
            <p>{{ post.description | escape }}</p>
          {% else %}
            <p>{{ post.excerpt | strip_html | normalize_whitespace | truncate: 150 }}</p>
          {% endif %}
          <a class="read-link" href="{{ post.url | relative_url }}">Read note <span aria-hidden="true">→</span></a>
        </article>
      {% endfor %}
    </div>
  {% else %}
    <p class="empty-note">Your first post will show up here. Add a Markdown file to <code>_posts</code> to get started.</p>
  {% endif %}
</section>
