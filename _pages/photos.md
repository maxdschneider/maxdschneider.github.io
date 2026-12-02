---
layout: page
permalink: /photos/
title: Photos
nav: true
nav_order: 8
calendar: true
---

<div markdown="1">
Some of my favorite views, from far and near.
</div>

<style>
  .photos-layout {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1.5rem;
    align-items: start;
  }

  @media (min-width: 768px) {
    .photos-layout {
      grid-template-columns: minmax(0, 4fr) minmax(0, 4fr) minmax(0, 4fr);
    }
  }
</style>

<div class="photos-layout">
  <div>
    {% include figure.liquid loading="eager" path="assets/img/IMG_6944.jpg" title="Image 1" class="img-fluid rounded z-depth-1" %}
        {% include figure.liquid loading="eager" path="assets/img/photos-page/IMG_6944.jpg" title="Statwork image" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

<div class="photos-layout">
  <div>
    {% include figure.liquid loading="eager" path="assets/img/IMG_7108.jpg" title="Image 1" class="img-fluid rounded z-depth-1" %}
        {% include figure.liquid loading="eager" path="assets/img/photos-page/IMG_6944.jpg" title="Statwork image" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

<div class="photos-layout">
  <div>
    {% include figure.liquid loading="eager" path="assets/img/IMG_9035.jpg" title="Image 1" class="img-fluid rounded z-depth-1" %}
        {% include figure.liquid loading="eager" path="assets/img/photos-page/IMG_6944.jpg" title="Statwork image" class="img-fluid rounded z-depth-1" %}
  </div>
</div>