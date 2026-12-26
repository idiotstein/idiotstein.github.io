---
layout: about
title: Home
permalink: /
profile:
  align: right
  image: m74.jpg
  image_circular: false
  more_info: >
    <p>Messier 74</p> <p>A picture of the beautiful spiral galaxy in the
    constellation of Pisces</p>
selected_papers: false
social: true
latest_posts:
  enabled: true
  scrollable: true
  limit: 3
announcements:
  enabled: true
  scrollable: false
  limit: 3
subtitle: physics and astronomy bhallage
---
I'm Arash, a physics and astronomy enthusiast fascinated by how the universe works. I enjoy working through difficult problems, especially the complex mathematics behind simple physical ideas.

I absolutely HATE biology and computer science. 

I earned a **Bronze Medal** at the 19th International Olympiad on Astronomy and Astrophysics (IOAA) 2026 in Hanoi, Vietnam, and I am an active member of the speedcubing community through the World Cube Association.

{% assign page\_background = site.static\_files | where\_exp: "file", "file.path contains '/assets/jpg/bg\_home.jpg'" | first %}
{% if page\_background %}
  
<style> body { background-image: linear-gradient(rgba(10, 12, 20, 0.65), rgba(10, 12, 20, 0.65)), url("{{ '/assets/jpg/bg_books.jpg' | relative_url }}"); background-size: cover; background-position: center; background-attachment: fixed; background-repeat: no-repeat; } </style>
{% endif %}
