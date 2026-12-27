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

I love listening to music, all genre and artists but I have a soft spot for Adele, Queen and Taylor Swift. I also enjoy watching football (playing too but I'm the worst player ever), of course Messi is the goat and Visca Barca :3 I am a very big fan of [Jaan Kalda](https://www.linkedin.com/in/jaan-kalda-a61978a/), but I am not good enough to solve his [problems](https://www.ioc.ee/~kalda/ipho/) :(

I won a **Bronze Medal** at the 19th International Olympiad on Astronomy and Astrophysics (IOAA) 2026 in Hanoi, Vietnam, and I am an active member of the speedcubing community through the World Cube Association.

{% assign page_background = site.static_files | where_exp: "file", "file.path contains '/assets/jpg/bg_home.jpg'" | first %}
{% if page_background %}
<style>
  body {
    background-image: url("{{ page_background.path | relative_url }}");
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    background-repeat: no-repeat;
  }
</style>
{% endif %}
