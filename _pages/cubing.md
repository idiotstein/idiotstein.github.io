---
layout: page
permalink: /cubing/
title: Cubing
description: Speedcubing stats, my cube collection, and personal bests.
nav: true
nav_order: 7
---

My speedcubing stats, collection, and times. The tables are ready for you to fill in: edit [`_data/cubing.yml`](https://github.com/idiotstein/idiotstein.github.io/edit/main/_data/cubing.yml) and the page updates when the site rebuilds.

## Cubing stats

| Statistic    | Details                                  |
| :----------- | :--------------------------------------- |
| WCA ID       | {{ site.data.cubing.profile.wca_id       | default: "Not added yet" }} |
| Competitions | {{ site.data.cubing.profile.competitions | default: "Not added yet" }} |
| Main event   | {{ site.data.cubing.profile.main_event   | default: "Not added yet" }} |

## Cube collection

| Cube                                          | Event           | Setup / notes    |
| :-------------------------------------------- | :-------------- | :--------------- |
| {% for cube in site.data.cubing.collection %} | {{ cube.name }} | {{ cube.event }} | {{ cube.setup }} |
{% endfor %}

## Personal times

| Event                                    | Home single      | Home average        | WCA single      | WCA average          |
| :--------------------------------------- | :--------------- | :------------------ | :-------------- | :------------------- |
| {% for time in site.data.cubing.times %} | {{ time.event }} | {{ time.home_single | default: "—" }} | {{ time.home_average | default: "—" }} | {{ time.wca_single | default: "—" }} | {{ time.wca_average | default: "—" }} |
{% endfor %}

Enter times as `seconds.hundredths` (for example `8.42`) and averages in the same format as your source. WCA times should be official results; home times are your own practice records.
