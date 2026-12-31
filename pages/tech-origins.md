---
layout: default
title: Tech Origins Podcast
description: "We examine the tech companies that came out of each year. Every season is one year. Every episode is one company. Hosted by Yaakov Bressler."
permalink: /tech-origins
image: /images/tech-origins-podcast.jpeg
youtube_url: https://www.youtube.com/watch?v=b1lNJY8PCuI
apple_url: https://podcasts.apple.com/us/podcast/tech-origins-podcast/id6854439159
---

<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Figtree:wght@500;700&family=Young+Serif&display=swap">
<link rel="stylesheet" href="{{ "/assets/css/tech-origins.css?v=" | append: site.github.build_revision | relative_url }}">

<article class="tech-origins">
  <header class="tech-origins__hero">
    <picture>
      <source srcset="{{ '/images/tech-origins-podcast.webp' | relative_url }}" type="image/webp">
      <img class="tech-origins__cover" src="{{ '/images/tech-origins-podcast.jpeg' | relative_url }}" alt="Tech Origins cover art: glowing tree rings, one lit in neon pink" width="1000" height="1000">
    </picture>
    <div>
      <h1>Tech Origins</h1>
      <p class="tech-origins__lede">We examine the tech companies that came out of each year. First up: 2010.</p>
      <p>Every season is one year. Every episode is one company.</p>
      <div class="tech-origins__listen">
        <a href="{{ site.spotify_url }}" target="_blank" rel="noopener"><i class="fa fa-spotify" aria-hidden="true"></i> Spotify</a>
        {% if page.apple_url %}<a href="{{ page.apple_url }}" target="_blank" rel="noopener"><i class="fa fa-apple" aria-hidden="true"></i> Apple Podcasts</a>{% endif %}
        <a href="{{ page.youtube_url }}" target="_blank" rel="noopener"><i class="fa fa-youtube-play" aria-hidden="true"></i> YouTube</a>
      </div>
    </div>
  </header>

  <section class="tech-origins__episode" aria-labelledby="episode-instagram">
    <p class="tech-origins__label">Season 1, episode 1</p>
    <h2 id="episode-instagram">Tech Origins 2010: Instagram</h2>
    <div class="tech-origins__columns">
      <a class="tech-origins__thumb" href="{{ page.youtube_url }}" target="_blank" rel="noopener" aria-label="Watch Tech Origins 2010: Instagram on YouTube">
        <picture>
          <source srcset="{{ '/images/tech-origins-2010-instagram.webp' | relative_url }}" type="image/webp">
          <img src="{{ '/images/tech-origins-2010-instagram.jpeg' | relative_url }}" alt="Yaakov in a headset inside a neon ring, next to the words: 2010. Were they lucky?" width="1280" height="720" loading="lazy" decoding="async">
        </picture>
      </a>
      <div>
        <p>The idea for Instagram seems obvious now. It was not obvious in 2010.</p>
        <p>A tiny team of 2 people launched it, for iPhone only. 25,000 people signed up the first day.</p>
        <p>Was it luck? Or did Instagram's founders see something everyone else missed?</p>
      </div>
    </div>
    <iframe class="tech-origins__player" title="Tech Origins on Spotify" src="https://open.spotify.com/embed/show/7znRFX1QgfQ0P5xwH2yPSh" height="152" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>
  </section>
</article>
