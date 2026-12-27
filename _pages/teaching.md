---
layout: page
permalink: /teaching/
title: teaching
description: Course materials, schedules, and resources for classes taught.
nav: true
nav_order: 5
calendar: true
---

{% assign page_background = site.static_files | where_exp: "file", "file.path contains '/assets/jpg/bg_teachings.jpg'" | first %}
{% if page_background %}
  <style>
    body {
      background-image:
        linear-gradient(rgba(10, 12, 20, 0.65), rgba(10, 12, 20, 0.65)),
        url("{{ '/assets/jpg/bg_teachings.jpg' | relative_url }}");
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
      background-repeat: no-repeat;
    }
  </style>
{% endif %}

This page displays a collection of courses with detailed schedules, materials, and resources. You can organize your courses by years, terms, or topics.

{% include calendar.liquid calendar_id='test@gmail.com' timezone='Asia/Shanghai' %}

{% include courses.liquid %}
