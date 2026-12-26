---
layout: page
permalink: /photos/
title: Photo dump
description: A little collection of moments, places, and things I want to remember.
nav: true
nav_order: 6
---

{% assign page_background = site.static_files | where_exp: "file", "file.path contains '/assets/jpg/bg_photos.jpg'" | first %}
{% if page_background %}
  <style>
    body {
      background-image:
        linear-gradient(rgba(10, 12, 20, 0.65), rgba(10, 12, 20, 0.65)),
        url("{{ '/assets/jpg/bg_photos.jpg' | relative_url }}");
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
      background-repeat: no-repeat;
    }
  </style>
{% endif %}

Drop `.jpg` photos into `assets/jpg/` and they will show up here automatically. Files starting with `bg_` are reserved for page backgrounds and are left out of the gallery.

For page backgrounds, add or replace the matching file in `assets/jpg/`: `bg_home.jpg`, `bg_about_me.jpg`, `bg_blog.jpg`, `bg_books.jpg`, `bg_teaching.jpg`, or `bg_photos.jpg`. The Home and About me backgrounds are already in place; add the others whenever you have images you like.

{% assign gallery_images = site.static_files | where_exp: "image", "image.path contains '/assets/jpg/'" | where_exp: "image", "image.extname == '.jpg'" | sort: "name" %}
{% assign photo_count = 0 %}

<div class="photo-dump-grid">
  {% for image in gallery_images %}
    {% unless image.name contains "bg_" %}
      {% assign photo_count = photo_count | plus: 1 %}
      {% assign caption = image.name | remove: image.extname | replace: "-", " " | replace: "_", " " | capitalize %}
      <figure class="photo-dump-item">
        <img src="{{ image.path | relative_url }}" alt="{{ caption | escape }}" loading="lazy">
        <figcaption>{{ caption }}</figcaption>
      </figure>
    {% endunless %}
  {% endfor %}
</div>

{% if photo_count == 0 %}
Add a `.jpg` photo to `assets/jpg/` to get your gallery started.
{% endif %}
