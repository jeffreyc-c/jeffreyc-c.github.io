---
title: "Research"
permalink: /research/
author_profile: true
---

<style>
  .page__content h2 { border-bottom-width:2px; }
  .pub { padding:0.75em 0 0.75em 0.25em; }
  .pub + .pub { border-top:1px solid #e1e4e8; }
  .pub-title { font-weight:bold; }
  .pub-detail { font-style:italic; }
  .paper-buttons { display:flex; gap:6px; margin:0.4em 0 0 0; }
  .paper-buttons a, .paper-buttons button { display:inline-flex; align-items:center; box-sizing:border-box; margin:0; -webkit-appearance:none; appearance:none; font-family:inherit; font-size:0.75em; line-height:1.4; padding:2px 8px; border:1px solid #0366d6; border-radius:4px; text-decoration:none; }
  .paper-buttons a { background-color:#0366d6; color:white; }
  .paper-buttons button { background-color:white; color:#0366d6; }
  .abstract-toggle::after { content:"▾"; display:inline-block; margin-left:4px; }
  .abstract-toggle[aria-expanded="true"]::after { transform:rotate(180deg); }
  .page__content .abstract { margin:0.75em 0 0 0; }
</style>

<script>
  function toggleAbstract(button) {
    var paper = button.closest('.pub');
    var abstract = paper.querySelector('.abstract');
    abstract.hidden = !abstract.hidden;
    button.setAttribute('aria-expanded', !abstract.hidden);
    /* When opening, scroll just enough to show the whole abstract, but never so far that the paper's citation leaves the top of the window. */
    if (!abstract.hidden) {
      var overflow = abstract.getBoundingClientRect().bottom + 16 - window.innerHeight;
      var roomAbove = paper.getBoundingClientRect().top - 16;
      if (overflow > 0) window.scrollBy({ top: Math.min(overflow, roomAbove), behavior: 'smooth' });
    }
  }
</script>

My work centers borderlands as unique geopolitical spaces and local populations as focal actors. Knowledge about the causes and effects of border hardening is abundant, but little is understood about its “on-the-ground” politics. Local communities uniquely experience border governance and the opportunity to engage with neighboring societies. Given this position, my agenda examines the local politics of border hardening on multiple axes: (1) when communities contest the phenomenon, (2) the impact on national identification, and (3) whether hardening drives broader state-building.

## Peer-Reviewed Publications

<div class="pub">
  <div class="pub-title"><a href="https://doi.org/10.1093/isq/sqag083">The Local Politics of Border Hardening: Transnationality, Resistance, and Accommodation</a></div>
  <div><em>International Studies Quarterly</em> 70(4), 2026</div>
  <div class="paper-buttons">
    <button type="button" class="abstract-toggle" aria-expanded="false" onclick="toggleAbstract(this)">Abstract</button>
    <a href="/files/jcc_localpolitics.pdf" download>PDF</a>
    <a href="https://doi.org/10.1093/isq/sqag083">DOI</a>
    <a href="/files/jcc_localpolitics_appendix.pdf" download>Appendix</a>
  </div>
  <p class="abstract" hidden>
      States are increasingly hardening borders. Scholars have uncovered various causes and effects of this phenomenon, but local reactions to it are less understood. This study takes up the challenge of theorizing borderlands as unique geopolitical spaces in order to explain why the communities therein sometimes resist hardening. Borderland communities that are highly transnational are more likely to have both the inclination and the capacity to mobilize against new restrictions. Yet, when a hardening strategy is designed in ways that meaningfully preserve interaction and exchange across borders, resistance is less likely. This theory is both tested and developed via a mixed-methods design leveraging the COVID-19 pandemic during which most states closed borders. Global quantitative analysis finds that an original geospatial measure of transnationality predicts local protest and riot events against closures. Interviews in two U.S. communities near the border with Mexico, which are highly transnational but did not demonstrate against the closure, show that the policy’s accommodation of key flows alleviated the negative impact. Such selective bordering, narrow in its targets, reduces discontent. The findings of this study highlight domestic conflict in international border politics, showing that local communities are focal actors that deserve more attention.
  </p>
</div>

## Submitted Manuscripts

<div class="pub">
  <div class="pub-title">Gender and Public Demands for Border Security: Evidence from the United States</div>
  <div>with Summer Lindsey</div>
  <div class="pub-detail">Revise &amp; resubmit, Security Studies</div>
  <div class="paper-buttons">
    <button type="button" class="abstract-toggle" aria-expanded="false" onclick="toggleAbstract(this)">Abstract</button>
  </div>
  <p class="abstract" hidden>
      Concern about border control is a defining feature of contemporary politics. Citizens demand that their states carry out security in gendered, masculine ways at state borders. We propose that the gendered expectations that people place on their states have important implications for the high public support for border security observed across a range of contexts. We describe two competing ways that updating people's gendered beliefs about their states shift support for border security, and we test these hypotheses in three waves of an original survey experiment conducted in the United States. Contrary to prevailing wisdom that people will react against the notion of a feminine state with demands for more security, we find that people adopt feminized imagery and reduce their support for strong border security action. Our paper demonstrates that gendered conceptions about states drive high public demands for border security and that these gendered conceptualizations are malleable.
  </p>
</div>

<div class="pub">
  <div class="pub-title">The Effect of Border Walls on National Identification</div>
  <div class="paper-buttons">
    <button type="button" class="abstract-toggle" aria-expanded="false" onclick="toggleAbstract(this)">Abstract</button>
    <a href="/files/jcc_wallsidentity.pdf" download>PDF</a>
  </div>
  <p class="abstract" hidden>
      People who live near international borders uniquely experience walls and other forms of hardening. The global phenomenon potentially reshapes local state-society relations. Walling may intensify national identification, but it also may spark a backlash from marginalized minority groups. I test these competing possibilities, and whether the effects attenuate over time, in the context of the United States with a difference-in-differences design leveraging decades of public opinion data and with qualitative fieldwork interviews. The primary results are that people exposed to hardening at the border with Mexico via the Secure Fence Act of 2006 expressed less love for the country and less positive feeling about the national flag. These changes are particularly pronounced among Hispanics, a minority group often targeted in U.S. border politics. The findings demonstrate that border hardening does not necessarily strengthen state control over society and, instead, weakens state-society relations with minority groups and entrenches social hierarchies.
  </p>
</div>

## Works in Progress

<div class="pub">The Last Enclosure: Border Walls and State-Building</div>

<div class="pub">Regulations, Passes, and Zones: How States Delimit Borderlands</div>

<div class="pub">Bottom-up Bordering: The Influence of Local Communities on Policy</div>
