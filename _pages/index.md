---
layout: page
permalink: /
---

I’m Shiyuan Li (李世元), a graduate student at UC Riverside advised by Prof. Greg Ver Steeg.

I work on a real-time, high-FPS VLM with foveated vision.<br>
My long-term goal is to build continual-learning real-world AI.

{% assign trace_gif = '/assets/rtvlm/trace-a.gif' | relative_url %}
<figure id="rtvlm">
  <a href="{{ trace_gif }}" title="Open the full-size animation">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="{{ '/assets/rtvlm/trace-a-still.webp' | relative_url }}">
      <img src="{{ trace_gif }}" width="1200" height="720" decoding="async"
           alt="A 3D trace follows the yellow lid as a hand removes it from a bottle. Captions appear along the path over 90 frames.">
    </picture>
  </a>
  <figcaption>
    <span>Scripted focus and captions on <a href="https://github.com/google-deepmind/perception_test">Perception Test</a> footage (<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>).</span>
    <a href="{{ trace_gif }}">Full-size GIF</a>
  </figcaption>
</figure>
