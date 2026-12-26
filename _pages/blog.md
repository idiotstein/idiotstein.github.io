---
layout: default
permalink: /blog/
title: Blog
nav: true
nav_order: 3
pagination:
  enabled: true
  collection: posts
  permalink: /page/:num/
  per_page: 5
  sort_field: date
  sort_reverse: true
  trail:
    before: 1
    after: 3
---

{% assign page_background = site.static_files | where_exp: "file", "file.path contains '/assets/jpg/bg_blog.jpg'" | first %}
{% if page_background %}
  <style>
    body {
      background-image:
        linear-gradient(rgba(10, 12, 20, 0.65), rgba(10, 12, 20, 0.65)),
        url("{{ '/assets/jpg/bg_blog.jpg' | relative_url }}");
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
      background-repeat: no-repeat;
    }
  </style>
{% endif %}

<div class="post">
  <header class="post-header">
    <h1 class="post-title">Notes &amp; stories</h1>
    <p class="post-description">Thoughts on astronomy, physics, and whatever else catches my curiosity.</p>
  </header>

{% assign visible_posts = paginator.posts | default: site.posts %}
  <div class="blog-post-list">
    {% for post in visible_posts %}
      {% assign post_excerpt = post.excerpt | strip_html | strip %}
      {% if post_excerpt == blank %}
        {% assign post_excerpt = post.content | strip_html | normalize_whitespace | truncatewords: 36 %}
      {% endif %}
      <article class="blog-post-card">
        <p class="post-meta">{{ post.date | date: "%B %-d, %Y" }}</p>
        <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
        <p>{{ post_excerpt }}</p>
        <a href="{{ post.url | relative_url }}">Read the post &rarr;</a>
      </article>
    {% else %}
      <p>No posts yet. Check back soon.</p>
    {% endfor %}
  </div>

{% if page.pagination.enabled %}
    {% include pagination.liquid %}
{% endif %}
</div>
