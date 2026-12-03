---
layout: page
permalink: /photos/
title: Photos
nav: true
nav_order: 8
calendar: true
---

<div markdown="1">
## Some of my favorite recent views, from far and near.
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
    {% include figure.liquid loading="eager" path="assets/img/photos-page/IMG_6944.jpeg" title="Image 1" class="img-fluid rounded z-depth-1" %}
    {% include figure.liquid loading="eager" path="assets/img/photos-page/IMG_9374.jpeg" title="Image 4" class="img-fluid rounded z-depth-1" %}
    {% include figure.liquid loading="eager" path="assets/img/photos-page/IMG_9827.jpeg" title="Image 7" class="img-fluid rounded z-depth-1" %}
  </div>
  
  <div>
    {% include figure.liquid loading="eager" path="assets/img/photos-page/IMG_7108.jpeg" title="Image 2" class="img-fluid rounded z-depth-1" %}
    {% include figure.liquid loading="eager" path="assets/img/photos-page/IMG_9410.jpeg" title="Image 5" class="img-fluid rounded z-depth-1" %}
    {% include figure.liquid loading="eager" path="assets/img/photos-page/IMG_9891.jpeg" title="Image 8" class="img-fluid rounded z-depth-1" %}
  </div>

  <div>
    {% include figure.liquid loading="eager" path="assets/img/photos-page/IMG_9035.jpeg" title="Image 3" class="img-fluid rounded z-depth-1" %}
    {% include figure.liquid loading="eager" path="assets/img/photos-page/IMG_9879.jpeg" title="Image 6" class="img-fluid rounded z-depth-1" %}
    {% include figure.liquid loading="eager" path="assets/img/photos-page/IMG_9998.jpeg" title="Image 9" class="img-fluid rounded z-depth-1" %}
  </div>

</div>