---
layout: page
title: OFC 2027 Call for Submission
site_title: OFC ML Challenge
nav: false
permalink: /2027/submission/
description: Submission deadline, participation instructions, final assessment and awards.
_styles: |
  .ofc-2027 {font-size:1rem;line-height:1.75}
  .ofc-2027 h2,.ofc-2027 h3 {font-family:Georgia,'Times New Roman',serif;font-weight:400;line-height:1.3}
  .ofc-2027 h2 {font-size:1.75rem;margin:0 0 1.2rem}
  .ofc-2027 h3 {font-size:1.3rem;margin:1.4rem 0 .7rem}
  .ofc-2027 .intro {padding:0 0 2rem;border-bottom:1px solid var(--global-divider-color)}
  .ofc-2027 .eyebrow {font-size:.875rem;letter-spacing:.04em;opacity:.8}
  .ofc-2027 .lede {font-size:1.1rem;max-width:52rem}
  .ofc-2027 .section,.ofc-2027 .split-section {padding:2.5rem 0;border-bottom:1px solid var(--global-divider-color)}
  .ofc-2027 .split-section {display:grid;grid-template-columns:minmax(0,1.3fr) minmax(0,1fr);gap:2.5rem}
  .ofc-2027 .split-section>*,.ofc-2027 .task-row>div {min-width:0}
  .ofc-2027 .task-row {display:grid;grid-template-columns:3rem minmax(0,1fr);gap:1.2rem;padding:1.5rem 0;border-top:1px solid var(--global-divider-color)}
  .ofc-2027 .task-row h3 {margin-top:0}
  .ofc-2027 .task-number {font:1.6rem Georgia,serif;opacity:.7}
  .ofc-2027 .code-divider {padding:0 .5rem}
  .ofc-2027 .table-scroll {overflow-x:auto;max-width:100%;margin:1.4rem 0}
  .ofc-2027 table {width:100%;border-collapse:collapse;font-size:.95rem;line-height:1.6}
  .ofc-2027 th,.ofc-2027 td {padding:.8rem;border-bottom:1px solid var(--global-divider-color);vertical-align:top}
  .ofc-2027 th {font-weight:500}
  .ofc-2027 .dates small {display:block;font-size:.875rem}
  .ofc-2027 .deadline-panel {padding:1.7rem;border-left:2px solid #8d9aa6;background:var(--global-code-bg-color);align-self:start}
  .ofc-2027 .deadline-date {font:2rem/1.3 Georgia,serif}
  .ofc-2027 .formula {padding:1.2rem;border-left:2px solid #8d9aa6;background:var(--global-code-bg-color);overflow-x:auto;margin:1.4rem 0}
  .ofc-2027 .formula code {white-space:pre;background:none;color:inherit}
  .ofc-2027 .spaced li,.ofc-2027 .steps li {margin-bottom:1.2rem}
  .ofc-2027 .steps h3 {margin-top:0}
  .ofc-2027 .jump-links,.ofc-2027 .actions {display:flex;flex-wrap:wrap;gap:.75rem 1.5rem;margin:1.5rem 0}
  .ofc-2027 .button {display:inline-block;padding:.6rem 1rem;border:1px solid #733044;border-radius:2px;background:#733044;color:#fff;text-decoration:none}
  .ofc-2027 .button:hover {background:#592737}
  .ofc-2027 .closing {padding:2.5rem 0}
  .ofc-2027 .organiser-credit {margin-top:2rem;font-size:.95rem}
  .ofc-2027 section[id] {scroll-margin-top:6rem}
  @media(max-width:700px) {.ofc-2027 .split-section {grid-template-columns:minmax(0,1fr);gap:1rem}.ofc-2027 .task-row {grid-template-columns:2rem minmax(0,1fr);gap:.6rem}.ofc-2027 th,.ofc-2027 td {padding:.65rem}}
---

<div class="ofc-2027">
<nav class="actions" aria-label="OFC 2027 pages"><a href="{{ '/2027/' | relative_url }}">Challenge</a><a href="{{ '/2027/submission/' | relative_url }}">Call for Submission</a><a href="https://nechoyan.github.io/ofc-2027-ml-challenge/team.html">Team &amp; Support</a></nav>
<section class="intro"><p class="eyebrow">Call for submission</p><h2>Take part in the<br>OFC 2027 ML Challenge</h2><p class="lede">Develop reproducible models for vehicle-event detection and demonstrate the value of complementary fibre sensing measurements.</p></section>
<section class="split-section"><div><h2>Important dates</h2><div class="table-scroll"><table class="dates"><tbody>
<tr><th scope="row">Dataset and instructions release</th><td><time datetime="2026-12-02">2 December 2026</time></td></tr>
<tr class="deadline-row"><th scope="row">Submission deadline</th><td><time datetime="2027-01-30T23:59:59Z">30 January 2027</time><small>23:59:59 UTC</small></td></tr>
<tr><th scope="row">Finalists announced</th><td><time datetime="2027-02-15">15 February 2027</time></td></tr>
<tr><th scope="row">Live competition and winners announced</th><td>During OFC 2027<small>7–11 March 2027</small></td></tr>
</tbody></table></div></div><aside class="deadline-panel"><p class="eyebrow">Submission deadline</p><p class="deadline-date">30 January<br>2027</p><p>23:59:59 UTC</p><a class="button" href="https://www.kaggle.com/competitions/ofc-2027-ml-challenge-fibre-optic-vehicle-detection">Submit on Kaggle</a></aside></section>
<section class="prose section" id="participate"><h2>How to participate</h2><ol class="steps"><li><h3>Access the pilot data</h3><p>Visit the <a href="https://www.kaggle.com/competitions/ofc-2027-ml-challenge-fibre-optic-vehicle-detection">Kaggle challenge</a>, download the data and submission template, and read the task-specific instructions. If the pilot is unavailable to your account, contact the team for access.</p></li><li><h3>Develop the permitted models</h3><p>Follow the <a href="{{ '/2027/' | relative_url }}#evaluation">existing testing and input rules</a>. Generate all four probabilities for every query, including queries with missing or invalid observations.</p></li><li><h3>Submit the prediction CSV</h3><p>Use <code>sample_submission.csv</code> at the root of <code>Competition_Data.zip</code>. Submit all 1,110 rows in template order, with each <code>query_id</code> exactly once. Provide finite probabilities between 0 and 1.</p><div class="formula"><code>query_id,p_das,p_pm1000,p_coherent,p_fusion</code></div></li><li><h3>Prepare reproducible finalist materials</h3><p>Finalists will be asked for runnable code, frozen model parameters, environment details and a short method report. Include individual SOP AP scores, fused AP and <a href="{{ '/2027/' | relative_url }}#scoring">fusion gain</a>.</p></li></ol></section>
<section class="prose section"><h2>Additional final assessment</h2><p>Additional recordings from unseen dates will be used for organiser-run internal marking and final testing of submitted models. This is an additional final assessment; the existing pilot testing description and leaderboard procedure continue to apply.</p></section>
<section class="prose section"><p class="eyebrow">Recognition</p><h2>Awards</h2><ul class="spaced"><li>An invitation for the winning team to contribute papers to the <strong>IEEE/Optica Journal of Optical Communications and Networking (JOCN)</strong>.</li><li>A <strong>dedicated repository</strong> hosting the challenge results and leaderboard.</li><li>Further awards to be announced.</li></ul></section>
<section class="closing"><h2>Questions about participating?</h2><p>For the challenge, datasets or submission process, contact <a href="mailto:Han.jing@bristol.ac.uk">Han.jing@bristol.ac.uk</a> and <a href="mailto:xuewen.chen@bristol.ac.uk">xuewen.chen@bristol.ac.uk</a>.</p><a class="button secondary" href="https://nechoyan.github.io/ofc-2027-ml-challenge/team.html#support">Contact and support</a></section>
</div>

