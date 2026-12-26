---
layout: page
permalink: /photos/
title: Photo dump
description: A few favorite moments, with more tucked into albums.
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

## Highlights

<div class="photo-dump-grid">
  {% for photo in site.data.photo_albums.featured %}
    <figure class="photo-dump-item">
      <img src="{{ photo.image | relative_url }}" alt="{{ photo.alt | escape }}" loading="lazy">
      {% if photo.caption %}
        <figcaption>{{ photo.caption }}</figcaption>
      {% endif %}
    </figure>
  {% endfor %}
</div>

## Albums

<nav class="photo-album-links" aria-label="Photo albums">
  {% for album in site.data.photo_albums.albums %}
    <a href="#{{ album.id | slugify }}">{{ album.title }}</a>
  {% endfor %}
</nav>

{% for album in site.data.photo_albums.albums %}
  <section class="photo-album" id="{{ album.id | slugify }}">
    <h2>{{ album.title }}</h2>
    {% if album.description %}
      <p>{{ album.description }}</p>
    {% endif %}
    <div class="photo-dump-grid">
      {% for photo in album.photos %}
        <figure class="photo-dump-item">
          <img src="{{ photo.image | relative_url }}" alt="{{ photo.alt | escape }}" loading="lazy">
          {% if photo.caption %}
            <figcaption>{{ photo.caption }}</figcaption>
          {% endif %}
        </figure>
      {% endfor %}
    </div>
  </section>
{% endfor %}
