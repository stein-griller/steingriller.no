---
layout: standard
tittel: "Utstyret jeg bruker"
---

<style>
  .utstyrsliste {
    margin-top: 1.75rem;
    border-top: 1px solid #444;
  }
  .utstyrsliste .utstyrspost {
    display: grid;
    gap: 1rem;
    padding-block: 1.4rem;
    border-bottom: 1px solid #444;
  }
  .utstyrspost h2 {
    margin: 0 0 .35rem;
    font-size: clamp(1.2rem, 3vw, 1.55rem);
  }
  .utstyrspost p { margin: 0; max-width: 62ch; }
  .utstyrspost img {
    display: block;
    width: 100%;
    aspect-ratio: 3 / 2;
    object-fit: cover;
    border-radius: .35rem;
  }
  .utstyrspost .utstyrslenke {
    display: inline-block;
    margin-top: .4rem;
    color: #e8bd83;
    text-underline-offset: .2em;
  }
  @media (min-width: 650px) {
    .utstyrsliste .utstyrspost--med-bilde {
      grid-template-columns: minmax(0, 14rem) minmax(0, 1fr);
      align-items: start;
      gap: 1.5rem;
    }
  }
</style>

<h1>{{ page.tittel | escape }}</h1>

<div class="utstyrsliste" markdown="0">
{% for utstyr in site.data.utstyr %}
  <section class="utstyrspost{% if utstyr.bilde and utstyr.bilde != empty %} utstyrspost--med-bilde{% endif %}">
    {% if utstyr.bilde and utstyr.bilde != empty %}
    <img src="{{ utstyr.bilde | relative_url | escape }}" alt="{{ utstyr.bildetekst | default: utstyr.navn | escape }}" loading="lazy" decoding="async">
    {% endif %}
    <div>
      <h2>{{ utstyr.navn | escape }}</h2>
      <p>{{ utstyr.beskrivelse | escape }}</p>
      {% if utstyr.lenke and utstyr.lenke != empty %}
      <a class="utstyrslenke" href="{{ utstyr.lenke | escape }}">{{ utstyr.lenketekst | default: utstyr.lenke | escape }}</a>
      {% endif %}
    </div>
  </section>
{% endfor %}
</div>
