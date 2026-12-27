---
layout: page
permalink: /starmap/
title: Star map
description: Custom interactive celestial map.
nav: true
nav_order: 6
---

<link rel="stylesheet" href="https://jsdelivr.net">

<div id="celestial-map" style="width: 100%; margin: 20px auto; border-radius: 10px; overflow: hidden;"></div>
<div id="celestial-form" style="margin-top: 15px;"></div>

<script src="https://jsdelivr.net"></script>
<script src="https://jsdelivr.net"></script>
<script src="https://jsdelivr.net"></script>

<script>
  window.addEventListener("load", function () {
    Celestial.display({
      container: "celestial-map",
      datapath: "https://jsdelivr.net",
      projection: "stereographic",
      transform: "equatorial",
      interactive: true,
      controls: true,
      form: true,
      formFields: {
        location: true,
        general: true,
        stars: true,
        dsos: true,
        constellations: true,
        lines: true,
        other: true,
        download: false
      },
      stars: {
        show: true,
        limit: 6,
        colors: true,
        propername: true,
        propernameLimit: 2.5
      },
      dsos: {
        show: true,
        limit: 6,
        names: true,
        namelimit: 4
      },
      constellations: {
        names: true,
        lines: true,
        bounds: false
      },
      mw: {
        show: true,
        style: { fill: "#ffffff", opacity: 0.12 }
      },
      lines: {
        graticule: { show: true, stroke: "#cccccc", width: 0.6, opacity: 0.3 },
        equatorial: { show: true, stroke: "#ff6666", width: 1.2, opacity: 0.5 },
        ecliptic: { show: true, stroke: "#66cc66", width: 1.2, opacity: 0.5 }
      },
      background: {
        fill: "#0b0d17",
        stroke: "#333333",
        width: 1.5
      }
    });
  });
</script>
