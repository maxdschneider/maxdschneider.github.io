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
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 1.5rem;
    align-items: start;
  }

  @media (min-width: 768px) {
    .photos-layout {
      grid-template-columns: 1fr;
    }
  }
</style>

<div class="photos-layout">
  <section>
    {% include figure.liquid loading="eager" path="assets/img/IMG_6944.jpeg" title="Image 1" class="img-fluid rounded z-depth-1" %}
        {% include figure.liquid loading="eager" path="assets/img/photos-page/IMG_6944.jpeg" title="Statwork image" class="img-fluid rounded z-depth-1" %}
  </section>

  <section>
    {% include figure.liquid loading="eager" path="assets/img/IMG_7108.jpeg" title="Image 1" class="img-fluid rounded z-depth-1" %}
        {% include figure.liquid loading="eager" path="assets/img/photos-page/IMG_6944.jpeg" title="Statwork image" class="img-fluid rounded z-depth-1" %}
  </section>
  
  
  <section>
    {% include figure.liquid loading="eager" path="assets/img/IMG_9035.jpeg" title="Image 1" class="img-fluid rounded z-depth-1" %}
        {% include figure.liquid loading="eager" path="assets/img/photos-page/IMG_6944.jpeg" title="Statwork image" class="img-fluid rounded z-depth-1" %}
  </section>


</div>