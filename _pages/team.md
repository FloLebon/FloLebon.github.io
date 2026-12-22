---
layout: archive
title: "Team & Collaborations"
permalink: /team/
author_profile: true
description: "Doctoral and postdoctoral research supervised by Florent Lebon, and collaborations in motor neuroscience."
---

<style>

#flt {
  --accent: #126476;
  --line: var(--global-border-color, #d7e2e4);
  color: var(--global-text-color, #36464c);
  line-height: 1.55;
  overflow-wrap: anywhere;
}

html[data-theme="dark"] #flt {
  --accent: #8dd8e4;
}

#flt * {
  box-sizing: border-box;
}

#flt a {
  color: var(--accent);
  text-decoration: underline;
  text-underline-offset: .2em;
}

#flt :is(a,summary):focus-visible {
  outline: 3px solid var(--accent);
  outline-offset: 3px;
}

#flt p {
  font-size: 1em;
  line-height: 1.55;
  margin: .6em 0;
}

/* Research team introduction */

#flt header {
  border-left: 3px solid var(--accent);
  padding-left: 1em;
  margin: 1.3em 0 2em;
}

#flt header h2 {
  font-size: 1.15em;
  margin: 0;
  padding: 0;
  border: 0;
}

#flt header p {
  font-size: .92em;
  margin: .45em 0;
}

#flt header .links {
  display: flex;
  flex-wrap: wrap;
  gap: .3em 1.2em;
  font-size: .85em;
  margin-top: .8em;
}

/* Expandable sections */

#flt details {
  border-bottom: 1px solid var(--line);
  margin: 0;
  padding: 0;
  scroll-margin-top: 6rem;
}

#flt summary {
  display: grid;
  grid-template-columns: 6.8em minmax(0,1fr) 1.1em;
  gap: .75em;
  align-items: center;
  padding: 1em .2em;
  line-height: 1.36;
  cursor: pointer;
  list-style: none;
}

#flt summary::-webkit-details-marker {
  display: none;
}

#flt summary::marker {
  content: "";
}

#flt summary::after {
  content: "";
  width: .47em;
  height: .47em;
  border: solid var(--accent);
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
  transition: transform .2s ease;
  justify-self: center;
}

#flt details[open] > summary::after {
  transform: rotate(225deg);
}

#flt summary:hover strong,
#flt details[open] > summary strong {
  color: var(--accent);
}

/* Main categories */

#flt .group > summary {
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: var(--accent);
  font-size: 1.15em;
  font-weight: 650;
  padding: 1.1em .3em;
}

#flt .group > summary::after {
  flex: none;
  margin-right: .3em;
}

#flt .group > summary:hover {
  text-decoration: underline;
  text-underline-offset: .2em;
}

#flt .group[open] > summary {
  border-bottom: 2px solid var(--accent);
}

#flt .group > :last-child {
  border-bottom: 0;
}

/* Individual profiles */

#flt .date {
  color: var(--accent);
  font-weight: 600;
  font-size: .84em;
  font-variant-numeric: tabular-nums;
  align-self: start;
  padding-top: .12em;
}

#flt summary small {
  display: block;
  font-size: .87em;
  margin-top: .2em;
  line-height: 1.4;
}

#flt .bio {
  margin: 0 1.9em 1.25em 7.75em;
}

#flt .bio p {
  margin: 0 0 .8em;
  font-size: .94em;
}

#flt dl {
  display: grid;
  grid-template-columns: max-content minmax(0,1fr);
  gap: .45em 1.1em;
  font-size: .84em;
  line-height: 1.5;
  margin: 0;
}

#flt dt,
#flt dd {
  margin: 0;
  padding: 0;
}

#flt dt {
  color: var(--accent);
  font-weight: 650;
}

/* Collaborations */

#flt .partner {
  padding: 1.2em 0;
  border-bottom: 1px solid var(--line);
}

#flt .partner h3 {
  margin: 0 0 .4em;
  font-size: 1.02em;
  color: var(--accent);
}

#flt .partner p {
  font-size: .91em;
  margin: .4em 0 0;
}

/* Mobile devices */

@media(max-width:650px) {

  #flt summary {
    grid-template-columns: minmax(0,1fr) 1.3em;
    gap: .25em .6em;
  }

  #flt summary::after {
    grid-column: 2;
    grid-row: 1/3;
  }

  #flt .group > summary {
    font-size: 1.05em;
  }

  #flt .bio {
    margin: 0 .45em 1.2em .2em;
  }

  #flt dl {
    display: block;
  }

  #flt dd + dt {
    margin-top: .55em;
  }

}

</style>

<div id="flt" markdown="0">

<!-- RESEARCH TEAM -->

<header>

<h2>SPM at Lyon 1 University</h2>

<p>
I am a member of the
<strong>Simulation, Plasticity and Movement (SPM)</strong>
research team at the
<strong>Laboratory for Interdisciplinary Movement and health Science (LIMS)</strong>.
</p>

<p>
<strong>Florent Lebon</strong> · Full Professor,
Faculty of Sport and Exercise Science, Lyon 1 University
</p>

<p class="links">
<a href="{{ '/research/' | relative_url }}">Research interests</a>
<a href="{{ '/cv/' | relative_url }}">CV</a>
<a href="mailto:{{ site.author.email }}">Email</a>
</p>

</header>


<!-- DOCTORAL SUPERVISION -->

<section>

<details class="group">

<summary>Doctoral supervision</summary>


<!-- Anne-Laure Pouzoulet -->

<details id="pouzoulet">

<summary>
<span class="date">2026–present</span>
<span>
<strong>Anne-Laure Pouzoulet</strong>
<small>Motor imagery, body awareness and balance</small>
</span>
</summary>

<div class="bio">

<p>
Anne-Laure studies how the ability to imagine movement
relates to body awareness and proprioception, our sense
of body position and movement. She will compare typical imagers and individuals with 
  visual and/or kinesthetic aphantasia. She will also test whether
six weeks of training that combines motor imagery with
attention to bodily sensations can improve balance,
attention and executive function in older adults.
</p>

<dl>
<dt>Supervision</dt>
<dd>Florent Lebon and Liliane Borel
(CNRS, Centre de Recherche en Psychologie et Neurosciences,
Aix-Marseille Université).</dd>

<dt>Funding</dt>
<dd>Private funding from ISRP - psychomotor therapy school.</dd>
</dl>

</div>

</details>


<!-- Hugo Rougon -->

<details id="rougon">

<summary>
<span class="date">2026–present</span>
<span>
<strong>Hugo Rougon</strong>
<small>Covert actions, vibration, motor deficit, ACL reconstruction</small>
</span>
</summary>

<div class="bio">
<p>
Hugo studies how motor deficits following ACL reconstruction change our ability to imagine, observe and prepare an action.
By means of TMS, peripheral stimulation and vibration, he will also test the inhibitory mechanisms at the central and peripheral level.

</p>
<dl>
<dt>Supervision</dt>
<dd>Florent Lebon and Franck Di Rienzo (SPM team, LIMS lab, Lyon 1 University).</dd>

<dt>Funding</dt>
<dd>Lyon 1 University and the Institut universitaire
de France (IUF).</dd>
</dl>

</div>

</details>


<!-- Mathilde Legrand -->

<details id="legrand">

<summary>
<span class="date">2024-present</span>
<span>
<strong>Mathilde Legrand</strong>
<small>
Motor inhibition, covert actions, chronic low back pain
</small>
</span>
</summary>

<div class="bio">

<p>
How are inhibitory processes shared between covert actions, especially motor imagery and movement preparation.
Mathilde uses behavioral intervention and non-invasive brain stimulation in healthy individuals and patients with chronic low back pain
to study these processes.
</p>

<dl>
<dt>Supervision</dt>
<dd>Florent Lebon and Mathieu Gueugnon,
clinical research coordinator at the Plateforme
d’Investigation Technologique, Dijon University Hospital.</dd>

<dt>Funding</dt>
<dd>Three-year MESR doctoral fellowship awarded through the Science-Santé Doctoral School at the University of Burgundy.</dd>
</dl>

</div>

</details>


<!-- Anastasia Demina -->

<details id="demina">

<summary>
<span class="date">2022–2026</span>
<span>
<strong>Dr Anastasia Demina</strong>
<small>
Brain stimulation and mindfulness in addiction research
</small>
</span>
</summary>

<div class="bio">

<p>
Anastasia investigated how non-invasive brain stimulation
and mindfulness-based interventions interact.
She explored whether combining these approaches could
help address impaired prefrontal control in addiction.
She defended her PhD thesis in 2026.
</p>

<dl>
<dt>Supervision</dt>
<dd>Florent Lebon and Prof. Benoit Trojak,
Dijon University Hospital.</dd>
</dl>

</div>

</details>


<!-- William Dupont -->

<details id="dupont">

<summary>
<span class="date">2019–2022</span>
<span>
<strong>William Dupont</strong>
<small>
Action language, mental imagery and movement
</small>
</span>
</summary>

<div class="bio">

<p>
William investigated the neural processes that link
language, mental representations and movement.
His work examined how reading about an action relates
to imagining it.
</p>

<dl>

<dt>Supervision</dt>
<dd>Florent Lebon and Carol Madden-Lombardi,
CNRS research scientist.</dd>

<dt>Funding</dt>
<dd>Three-year MESR doctoral fellowship awarded through
the Science-Santé Doctoral School at the University
of Burgundy, plus a two-year teaching fellowship.</dd>

<dt>After the PhD</dt>
<dd>William took up a postdoctoral position at the
Laboratoire de Psychologie et NeuroCognition (LPNC),
Université Grenoble Alpes.</dd>

</dl>

</div>

</details>


<!-- Dylan Rannaud Monany -->

<details id="rannaud-monany">

<summary>
<span class="date">2018–2022</span>
<span>
<strong>Dylan Rannaud Monany</strong>
<small>
Sensory feedback after mental practice
</small>
</span>
</summary>

<div class="bio">

<p>
Dylan investigated how sensory feedback after mental
practice helps the motor system update its internal
models. His aim was to identify when feedback can
make mental rehearsal more effective for motor learning.
</p>

<dl>

<dt>Supervision</dt>
<dd>Florent Lebon and Prof. Charalambos Papaxanthis.</dd>

<dt>Funding</dt>
<dd>Three years of support from a French–German ANR
grant awarded to Florent Lebon in partnership with
Prof. Martin Lotze at the University of Greifswald,
Germany.</dd>

<dt>After the PhD</dt>
<dd>Dylan went on to manage an Erasmus Mundus master’s
programme at Université Bourgogne Europe.</dd>

</dl>

</div>

</details>


<!-- Elodie Traverse -->

<details id="traverse">

<summary>
<span class="date">2015–2018</span>
<span>
<strong>Elodie Traverse</strong>
<small>
Mental practice, proprioception and muscle force
</small>
</span>
</summary>

<div class="bio">

<p>
Elodie studied how mental practice changes the
neuromuscular system at the cortical and spinal levels.
She also tested whether combining mental practice
with proprioceptive stimulation could increase
muscle force.
</p>

<dl>

<dt>Supervision</dt>
<dd>Florent Lebon and Prof. Alain Martin.</dd>

<dt>Funding</dt>
<dd>Three-year INSERM doctoral fellowship and
a teaching fellowship.</dd>

<dt>After the PhD</dt>
<dd>Elodie held a postdoctoral position with
Catherine Mercier at CIRRIS, Université Laval,
Québec, Canada, from January to October 2020.
She became a research coordinator there in
November 2020.</dd>

</dl>

</div>

</details>


<!-- Célia Ruffino PhD -->

<details id="ruffino-phd">

<summary>
<span class="date">2015–2017</span>
<span>
<strong>Célia Ruffino</strong>
<small>
Brain plasticity induced by motor imagery
</small>
</span>
</summary>

<div class="bio">

<p>
Célia investigated how mentally rehearsing movements
changes the brain and which neural mechanisms
underlie this plasticity.
</p>

<dl>

<dt>Supervision</dt>
<dd>Florent Lebon and Prof. Charalambos Papaxanthis.</dd>

<dt>Funding</dt>
<dd>Three-year MESR doctoral fellowship awarded through
the Science-Santé Doctoral School at the University
of Burgundy, plus a two-year teaching fellowship.</dd>

<dt>After the PhD</dt>
<dd>Célia worked on projects supported by INSERM,
ANR PIA and CARSAT. She later became a
<span lang="fr">maîtresse de conférences</span>
at the UFR STAPS in Besançon.</dd>

</dl>

</div>

</details>

</details>

</section>


<!-- POSTDOCTORAL SUPERVISION -->

<section>

<details class="group">

<summary>Postdoctoral supervision</summary>


<!-- Mael Delem -->

<details id="delem">

<summary>
<span class="date">2026–present</span>
<span>
<strong>Mael Delem</strong>
<small>Covert actions and aphantasia</small>
</span>
</summary>

<div class="bio">

<p>
Mael investigates which neural mechanisms motor
imagery, action observation, movement preparation
and action language have in common.
He compares people with and without aphantasia using
behavioral tasks, magnetoencephalography (MEG)
and transcranial magnetic stimulation (TMS).
</p>

<dl>

<dt>Supervision</dt>
<dd>Florent Lebon and Franck Di Rienzo.</dd>

<dt>Funding</dt>
<dd>French National Research Agency (ANR) ·
COVACT project.</dd>

</dl>

</div>

</details>


<!-- Quentin Marre -->

<details id="marre">

<summary>
<span class="date">2024–2026</span>
<span>
<strong>Quentin Marre</strong>
<small>Motor imagery and action language</small>
</span>
</summary>

<div class="bio">

<p>
This project uses training experiments to study
how imagining a movement and processing language
about actions influence one another.
</p>

<dl>

<dt>Supervision</dt>
<dd>Florent Lebon and Carol Madden-Lombardi,
each contributing 50%.</dd>

<dt>Funding</dt>
<dd>Two years of support from the ANR LAMI project,
in which Florent Lebon is a research partner.</dd>

</dl>

</div>

</details>


<!-- Célia Ruffino Postdoc -->

<details id="ruffino-postdoc">

<summary>
<span class="date">2020–2022</span>
<span>
<strong>Célia Ruffino</strong>
<small>
Individual and social identity in motor performance
</small>
</span>
</summary>

<div class="bio">

<p>
Célia investigated how motor performance varies
when people focus on their individual identity or
their membership in a social group.
</p>

<dl>

<dt>Supervision</dt>
<dd>Florent Lebon (sole supervisor).</dd>

<dt>Funding</dt>
<dd>Two years of support from TEAM-sports,
a project in the French Programme d’investissements
d’avenir under the « Sports de très haute performance »
research programme for the Paris 2024 Olympic and
Paralympic Games. Florent Lebon was a project partner.</dd>

</dl>

</div>

</details>


<!-- Cécilia Neige -->

<details id="neige">

<summary>
<span class="date">2018–2021</span>
<span>
<strong>Cécilia Neige</strong>
<small>
Neural mechanisms of mental practice
</small>
</span>
</summary>

<div class="bio">

<p>
Cécilia combined complementary methods to investigate
how the nervous system adapts during motor imagery
practice. Her work explored how these adaptations
could inform the use of mental practice in motor
learning and functional recovery.
</p>

<dl>

<dt>Supervision</dt>
<dd>Florent Lebon (sole supervisor).</dd>

<dt>Funding</dt>
<dd>An I-SITE Junior Fellowship awarded to Florent
Lebon by Université Bourgogne Franche-Comté funded
the position for two years, with a nine-month extension.</dd>

</dl>

</div>

</details>

</details>

</section>


<!-- RESEARCH COLLABORATIONS -->

<section>

<details class="group">

<summary>Research collaborations</summary>


<div class="partner">

<h3>Dijon University Hospital · France</h3>

<p>
<strong>Prof. Benoit Trojak</strong> and I share an
interest in combining brain stimulation and mindfulness
in addiction research.
</p>

<p>
My collaboration with <strong>Mathieu Gueugnon</strong>
explores motor inhibition and mental practice in
rehabilitation for chronic low back pain.
</p>

</div>


<div class="partner">

<h3>University of Greifswald · Germany</h3>

<p>
<strong>Prof. Martin Lotze</strong> and I partnered on
a French–German ANR project supporting Dylan Rannaud
Monany’s research on sensory feedback and motor learning.
</p>

</div>

</details>

</section>

</div>
