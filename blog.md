---
layout: default
title: Blog
description: Notes, ideas, and things I’m learning.
permalink: /blog/
---

<section class="page-intro">
  <p class="eyebrow">THE NOTEBOOK</p>
  <h1>Writing &amp; notes</h1>
  <p>A collection of ideas, things I’m learning, and projects along the way.</p>
</section>

{% if site.posts.size > 0 %}
  <div class="post-list">
    {% for post in site.posts %}
      <article class="post-card">
        <p class="post-date">{{ post.date | date: "%B %-d, %Y" }}</p>
        <h2><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h2>
        {% if post.description %}
          <p>{{ post.description | escape }}</p>
        {% else %}
          <p>{{ post.excerpt | strip_html | normalize_whitespace | truncate: 180 }}</p>
        {% endif %}
        <a class="read-link" href="{{ post.url | relative_url }}">Read note <span aria-hidden="true">→</span></a>
      </article>
    {% endfor %}
  </div>
{% else %}
  <p class="empty-note">No posts yet. Add a Markdown file to <code>_posts</code> and it will appear here.</p>
{% endif %}
