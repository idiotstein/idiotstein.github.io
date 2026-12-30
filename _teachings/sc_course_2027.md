---
layout: course
title: "MLIS Science Club classes for BdPhO 2027"
description: "A short course to prepare Maple Leaf students for 17th Bangladesh Physics Olympiad 2027, led by me as the mentor. The recorded lectures can be found here: https://youtube.com/playlist?list=PLHIkHa0b1_NU&si=1DzJfTz-B8HyR7wm"
instructor: Arash Zuhayr
year: 2026
term: Winter
course_id: MLISSCxBDPHO
schedule:
  - week: 1
    date: Nov 28
    topic: Dimensional Analysis
    materials:
      - name: Class 1
        url: /assets/pdf/sc_class_1.pdf

  - week: 1
    date: Nov 30
    topic: Vectors
    materials:
      - name: Class 2
        url: /assets/pdf/sc_class_2.pdf

  - week: 2
    date: Dec 2
    topic: Kinematics
    materials:
      - name: Class 3
        url: /assets/pdf/sc_class_3.pdf

  - week: 3
    date: Dec 5
    topic: Dynamics
    materials:
      - name: Class 4
        url: /assets/pdf/sc_class_4.pdf

  - week: 5
    date: Dec 12
    topic: Thermodynamics
    materials:
      - name: Class 5
        url: /assets/pdf/sc_class_5.pdf

  - week: 6
    date: Dec 19
    topic: Gravity
    materials:
      - name: Class 6
        url: /assets/pdf/sc_class_6.pdf

  - week: 6
    date: Dec 21
    topic: Electrostatics
    materials:
      - name: Class 7
        url: /assets/pdf/sc_class_7.pdf

  - week: 7
    date: Dec 26
    topic: DC Circuits
    materials:
      - name: Class 8
        url: /assets/pdf/sc_class_8.pdf

  - week: 7
    date: Dec 30
    topic: Energy and Momentum
    materials:
      - name: Class 9
        url: /assets/pdf/sc_class_9.pdf
---

{% assign page_background = site.static_files | where_exp: "file", "file.path contains '/assets/jpg/sccourse.jpg'" | first %} {% if page_background %}

<style> body { background-image: linear-gradient(rgba(10, 12, 20, 0.65), rgba(10, 12, 20, 0.65)), url("{{ '/assets/jpg/sccourse.jpg' | relative_url }}"); background-size: cover; background-position: center; background-attachment: fixed; background-repeat: no-repeat; } </style>
{% endif %}
