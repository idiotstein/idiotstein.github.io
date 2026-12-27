---
layout: page
permalink: /starmap/
title: Star map
description: Look at the night sky simply sitting on your couch.
nav: true
nav_order: 6
---

<div id="sky-wrap" style="width:96vw;position:relative;left:50%;margin-left:-48vw;min-height:700px;background:#07090e;border-radius:8px;overflow:hidden;padding:12px;box-sizing:border-box;">
  <div style="position:absolute;top:16px;right:16px;z-index:10;display:flex;flex-wrap:wrap;gap:8px;">
    <button type="button" id="btn-cra" style="background:#2b3856;color:#fff;border:1px solid #5670a8;padding:6px 12px;border-radius:4px;cursor:pointer;font-size:13px;">Center on Corona Australis</button>
    <button type="button" id="btn-stereo" style="background:#1b2234;color:#fff;border:1px solid #3a4664;padding:6px 12px;border-radius:4px;cursor:pointer;font-size:13px;">Stereographic</button>
    <button type="button" id="btn-tan" style="background:#1b2234;color:#fff;border:1px solid #3a4664;padding:6px 12px;border-radius:4px;cursor:pointer;font-size:13px;">Gnomonic (TAN)</button>
  </div>
  <div id="celestial-map" style="width:100%;height:80vh;min-height:680px;"></div>
</div>

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/d3-celestial@0.7.35/celestial.css">
<script src="https://cdn.jsdelivr.net/npm/d3-celestial@0.7.35/lib/d3.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/d3-celestial@0.7.35/lib/d3.geo.projection.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/d3-celestial@0.7.35/celestial.min.js"></script>

<script>
(function initMap() {
  if (typeof Celestial === "undefined") {
    return window.addEventListener("load", initMap);
  }
  const craCoords = [279.6, -41.5, 0];
  Celestial.display({
    container: "celestial-map",
    projection: "stereographic",
    transform: "equatorial",
    center: craCoords,
    zoomlevel: 3.5,
    form: false,
    datapath: "https://jsdelivr.net",
    stars: { names: true, proper: true, limit: 6.5, namelimit: 4.5 },
    dsos: { show: true, names: true, limit: 8 },
    constellations: { names: true, lines: true, bounds: true },
    mw: { show: true, style: { fill: "#ffffff", opacity: 0.12 } },
    background: { fill: "#07090e", stroke: "#1c2230", width: 1.5 }
  });
  document.getElementById("btn-stereo").onclick = () => Celestial.apply({ projection: "stereographic", center: craCoords });
  document.getElementById("btn-tan").onclick = () => Celestial.apply({ projection: "gnomonic", center: craCoords });
  document.getElementById("btn-cra").onclick = () => { Celestial.rotate({ center: craCoords }); Celestial.zoomBy(1); };
})();
</script>
