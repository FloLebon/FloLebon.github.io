---
permalink: /
title: "The neuroscience of covert actions"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<style>

/* General text formatting */

.page__content p {
  text-align: justify;
  hyphens: auto;
  -webkit-hyphens: auto;
  line-height: 1.6;
}

/* Academic affiliations */

.home-affiliation {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 112px;
  align-items: center;
  gap: 24px;
  margin: 0 0 1.4em;
}

.home-affiliation p {
  margin: 0;
  text-align: justify;
}

/* Logos */

.home-affiliation img {
  display: block;
  width: 100%;
  height: auto;
  object-fit: contain;
  margin: auto;
  border-radius: 0;
  box-shadow: none;
}

/* SPM logo */

.home-affiliation img.spm-logo {
  width: 100px;
  max-height: 150px;
}

/* IUF logo */

.home-affiliation img.iuf-logo {
  width: 95px;
  max-height: 100px;
}

/* Contact links */

.page__content .home-links {
  text-align: left;
  margin-top: 1.5em;
}

/* Mobile devices */

@media (max-width: 650px) {

  .page__content p,
  .home-affiliation p {
    text-align: left;
    hyphens: none;
    -webkit-hyphens: none;
  }

  .home-affiliation {
    grid-template-columns: minmax(0, 1fr) 70px;
    gap: 14px;
  }

  .home-affiliation img.spm-logo {
    width: 70px;
  }

  .home-affiliation img.iuf-logo {
    width: 65px;
  }

}

</style>


<!-- RESEARCH OVERVIEW -->

My research encompasses cognitive neuroscience and behavioral psychology. I study the neural mechanisms underlying covert actions, cognitive processes that engage the motor system without producing overt movement. These include motor imagery, action observation, movement preparation, and action language. <em>Which neural mechanisms are shared across these covert actions, and which are specific to each?</em>

Through original experimental paradigms (e.g., subliminal presentation of action verbs and non-invasive brain stimulation) and the study of specific populations (e.g., individuals with aphantasia), I am currently developing non-pharmacological interventions to support **motor learning and rehabilitation**. I investigate whether mental practice and non-invasive brain stimulation can enhance motor skill acquisition and promote functional recovery in individuals with sensorimotor disorders.


## Academic background and collaborations


<!-- LYON 1 UNIVERSITY - SPM -->

<div class="home-affiliation">

  <p>
    I am a <strong>Full Professor</strong> in the
    Faculty of Sport and Exercise Science at
    Lyon 1 University, France.
    I am a member of the
    <a href="{{ '/team/' | relative_url }}">
    Simulation, Plasticity and Movement (SPM)</a>
    research team at the Laboratory for
    Interdisciplinary Movement and health Science
    (LIMS).
  </p>

  <img
    class="spm-logo"
    src="{{ '/images/spm.webp' | relative_url }}"
    alt="Simulation, Plasticity and Movement">

</div>


<!-- INSTITUT UNIVERSITAIRE DE FRANCE -->

<div class="home-affiliation">

  <p>
    In 2022, I was appointed a
    <strong>Junior Member of the
    <a href="https://www.iufrance.fr/les-membres-de-liuf/membre/2393-florent-lebon.html"
       target="_blank"
       rel="noopener noreferrer">
    Institut universitaire de France (IUF)</a></strong>
    for a five-year term (2022–2027).
    My IUF research explores how reduced physical
    activity affects cognition and motor learning,
    and how the neurophysiological adaptations
    induced by physical inactivity could contribute
    to motor learning and rehabilitation.
  </p>

  <img
    class="iuf-logo"
    src="{{ '/images/iuf.png' | relative_url }}"
    alt="Institut universitaire de France">

</div>


<!-- ABOUT ME -->

Movement and sport have always been an integral part of my life. I competed in the decathlon at the national level and coached young athletes. Today, I combine my passion for travel and physical activity by exploring new countries and discovering their hidden gems through running and mountain biking.

My latest adventure took me mountain biking through the Belgian Ardennes. What a treasure!

I also put my research into practice by using motor imagery in my own training and as a consultant working with athletes and sports teams to enhance performance and support motor recovery.


<!-- CONTACT AND ACADEMIC PROFILES -->

<p class="home-links">

  <a href="{{ '/cv/' | relative_url }}">
    View my CV
  </a>

  &nbsp;·&nbsp;

  <a href="{{ site.author.orcid }}"
     target="_blank"
     rel="noopener noreferrer">
    ORCID profile
  </a>

  &nbsp;·&nbsp;

  <a href="mailto:{{ site.author.email }}">
    Email me
  </a>

</p>
