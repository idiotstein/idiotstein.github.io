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

{% assign page_background = site.static_files | where_exp: "file", "file.path contains '/assets/jpg/bg_home.jpg'" | first %}
{% if page_background %}
  <style>
    body {
      background-image:
        linear-gradient(rgba(10, 12, 20, 0.3), rgba(10, 12, 20, 0.3)),
        url("{{ '/assets/jpg/bg_home.jpg' | relative_url }}");
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
      background-repeat: no-repeat;
    }
  </style>
{% endif %}
