---
layout: post
title:  "Weightmap: Training-Free Linear Maps Between Small and Large Language Models"
date:   2026-11-27 09:00:00 -0600
categories: research
tags: research llm interpretability weight-space-programming representation-similarity activation-steering model-stitching
subtitle: "A training-free linear map predicts 65% of a small language model's state from a large one's, and much of that is the shared token. Whole states transfer. Compact edits do not."
description: "A training-free linear map predicts 65% of a small language model's state from a large one's, much of it the shared token. Whole states transfer; compact edits do not."
image: img/posts/weightmap-card.png
comments: false
published: true
---

<style>
/* Scoped to this post; no site CSS is touched. */
.cite{position:relative;cursor:help;white-space:nowrap}
.cite>a{text-decoration:none;font-variant-numeric:tabular-nums}
.cite::after{
  content:attr(data-ref);
  position:absolute;left:50%;bottom:1.7em;transform:translateX(-50%);
  width:min(32rem,82vw);z-index:60;
  background:#17181a;color:#f2f3f5;font-size:.78rem;line-height:1.5;font-weight:400;
  padding:.65rem .8rem;border-radius:.35rem;border:1px solid #33363b;
  box-shadow:0 8px 28px rgba(0,0,0,.4);
  opacity:0;visibility:hidden;transition:opacity .13s ease;
  white-space:normal;text-align:left;pointer-events:none;font-style:normal;
}
.cite::after{display:none}
.cite:hover::after,.cite:focus-within::after{display:block;opacity:1;visibility:visible}
.wm-statement{border-left:3px solid var(--brand,#3aa99f);padding:.3rem 0 .3rem 1rem;margin:1rem 0 1.4rem;font-size:1.05rem;color:var(--title,#222)}
.paper-abstract{border-left:3px solid var(--brand,#3aa99f);padding:.2rem 0 .2rem 1rem;margin:1.5rem 0;font-size:.95rem}
mark.hl{background:#fff1a8;color:inherit;padding:.05em .15em;border-radius:.15em;-webkit-box-decoration-break:clone;box-decoration-break:clone}
[data-theme="dark"] mark.hl{background:rgba(230,159,0,.32)}
.content h2,.content h3{scroll-margin-top:1.5rem}
a.hanchor{margin-left:.45rem;text-decoration:none;font-weight:400;font-size:.72em;color:var(--brand,#3aa99f);opacity:0;transition:opacity .12s}
.content h2:hover a.hanchor,.content h3:hover a.hanchor,a.hanchor:focus{opacity:.75}
a.sref{text-decoration:none;border-bottom:1px dotted currentColor;color:inherit}
a.sref:hover{color:var(--brand,#3aa99f)}
table{font-size:.9rem;font-variant-numeric:tabular-nums}
.small-note{font-size:.85rem;color:var(--text,#666)}

/* Figures and widgets. Colours are the Okabe-Ito colour-blind-safe set. */
.wm{--wm-blue:#0072B2;--wm-orange:#E69F00;--wm-red:#D55E00;--wm-green:#009E73;--wm-grey:#8f8f8a;--wm-purple:#AA4499;
  --wm-orange-ink:#8C5A00;--wm-red-ink:#A84600;--wm-green-ink:#006F52;--wm-grey-ink:#5f5e59}
[data-theme="dark"] .wm{--wm-blue:#56B4E9;--wm-orange:#E69F00;--wm-red:#F0845C;--wm-green:#35C9A0;--wm-grey:#8a8a90;--wm-purple:#CC79A7;--wm-orange-ink:#E69F00;--wm-red-ink:#F0845C;--wm-green-ink:#35C9A0;--wm-grey-ink:#b0b0b6}
figure.wm{margin:2rem 0;padding:1rem 1rem .8rem;border:1px solid var(--border,#e6e4d9);border-radius:.4rem;background:var(--bg2,#f6f5ef)}
figure.wm svg{display:block;width:100%;height:auto;color:var(--text,#666)}
figure.wm figcaption{font-size:.85rem;line-height:1.5;color:var(--text,#666);margin-top:.6rem}
figure.wm figcaption b{color:var(--title,#222)}
.wm .wm-mut{fill:var(--text,#666)}
.wm .wm-ink{fill:var(--title,#222)}
.wm-ctrl{display:flex;flex-wrap:wrap;align-items:center;gap:.5rem .9rem;font-size:.85rem;margin-bottom:.6rem}
.wm-ctrl[hidden]{display:none}
.wm-ctrl label{color:var(--title,#222);font-weight:600}
.wm-ctrl input[type=range]{flex:1 1 180px;min-width:140px;accent-color:var(--wm-blue)}
.wm-ctrl output{font-variant-numeric:tabular-nums;min-width:3.2em}
.wm-seg{display:inline-flex;flex-wrap:wrap;gap:.25rem}
.wm-seg button{font:inherit;font-size:.82rem;padding:.25rem .6rem;border-radius:.3rem;border:1px solid var(--border,#ccc);background:var(--bg,#fff);color:var(--title,#222);cursor:pointer}
.wm-seg button[aria-pressed=true]{background:#0072B2;border-color:#0072B2;color:#fff}
.wm-seg button:focus-visible{outline:2px solid var(--wm-blue);outline-offset:2px}
.wm-legend{display:flex;flex-wrap:wrap;gap:.3rem 1rem;font-size:.8rem;color:var(--text,#666);margin-bottom:.4rem}
.wm-legend i{display:inline-block;width:.75rem;height:.75rem;border-radius:2px;margin-right:.35rem;vertical-align:-1px}
.wm-read{font-size:.85rem;color:var(--text,#666);margin-top:.4rem;font-variant-numeric:tabular-nums}
.wm-read b{color:var(--title,#222)}
.wm-tip{position:absolute;display:none;z-index:70;max-width:20rem;pointer-events:none;background:#17181a;color:#f2f3f5;
  font-size:.78rem;line-height:1.45;padding:.45rem .6rem;border-radius:.3rem;border:1px solid #33363b}
.wm-sketch text{font-family:"Bradley Hand","Segoe Print","Comic Sans MS","Chalkboard SE",cursive}
html.wm-short .wm-tech,html.wm-short .wm-long,html.wm-short .toc-container{display:none}
html:not(.wm-short) .wm-article{display:none}
html.wm-short figure.wm figcaption:not(.wm-cap-plain){display:none}
html:not(.wm-short) .wm-cap-plain{display:none}
/* short form: charts keep their marks; the report's controls, legends and read-outs are hidden, except the
   steps of Figure 1, the task switch of the overlap figure and the test switch of the 1,259-problem figure */
html.wm-short .wm-article figure:not([id=wm-fig-problem]) .wm-ctrl,
html.wm-short .wm-article figure:not([id=wm-fig-problem]) .wm-legend,
html.wm-short .wm-article figure:not([id=wm-fig-problem]) .wm-read,
html.wm-short .wm-article [id=wm-lp-tune]{display:none}
html.wm-short .wm-article figure:has([id=wm-venn]) .wm-ctrl{display:flex}
html.wm-short .wm-article figure:has([id=wm-big]) .wm-ctrl{display:flex}
html.wm-short .footnotes,html.wm-short h2[id=footnotes]{display:none}
html:not(.wm-js) .wm-ctrl,html:not(.wm-js) .wm-legend,html:not(.wm-js) .wm-article{display:none}
figure.wm svg [tabindex]:focus-visible{outline:none;stroke:var(--title,#222);stroke-width:2.5}
.wm-article{font-size:1.04rem}
.wm-article h2{margin-top:2rem}
.content .katex-display{overflow-x:auto;overflow-y:hidden;padding:.2rem 0}
.wm-detail{border-left:2px solid var(--border,#e6e4d9);padding-left:1rem;margin:1.2rem 0}
html.wm-short .wm-detail{display:none}
.wm-run{font:inherit;font-size:.82rem;padding:.3rem .7rem;border-radius:.3rem;border:1px solid #0072B2;background:#0072B2;color:#fff;cursor:pointer}
.wm-run[disabled]{opacity:.6;cursor:progress}
figure [id=wm-anim-play]{margin-left:auto;min-width:4.2rem}
figure [id=wm-anim-steps] button{position:relative;overflow:hidden}
figure [id=wm-anim-steps] button[aria-pressed=true]::after{content:"";position:absolute;left:0;bottom:0;height:3px;width:calc(var(--p,0)*100%);background:rgba(255,255,255,.9)}
.wm-prog{height:.5rem;border-radius:.25rem;background:var(--border,#ddd);overflow:hidden;margin:.2rem 0 .6rem}
.wm-prog>div{height:100%;width:0;background:#0072B2;border-radius:.25rem;transition:width .15s}
.wm-prog.wm-ind>div{width:35%;animation:wm-slide 1.1s ease-in-out infinite}
@keyframes wm-slide{0%{margin-left:-35%}100%{margin-left:100%}}
@media (prefers-reduced-motion:reduce){.wm-prog.wm-ind>div{animation:none;width:100%;opacity:.5}}
.wm-fab{position:fixed;right:1rem;bottom:1rem;z-index:80;display:flex;align-items:center;gap:.5rem;font:inherit;font-size:.82rem;
  padding:.45rem .7rem;border-radius:2rem;border:1px solid var(--border,#ccc);background:var(--bg,#fff);color:var(--title,#222);
  cursor:pointer;box-shadow:0 4px 14px rgba(0,0,0,.18)}
.wm-fab:focus-visible{outline:2px solid #0072B2;outline-offset:2px}
.wm-fab .wm-sw{width:2rem;height:1.1rem;border-radius:1rem;background:#8f8f8a;position:relative;transition:background .15s}
.wm-fab .wm-sw::after{content:"";position:absolute;top:2px;left:2px;width:calc(1.1rem - 4px);height:calc(1.1rem - 4px);border-radius:50%;background:#fff;transition:left .15s}
.wm-fab[aria-checked=true] .wm-sw{background:#0072B2}
.wm-fab[aria-checked=true] .wm-sw::after{left:calc(2rem - 1.1rem + 2px)}
@media print{.wm-fab{display:none}}
/* Phones: nothing in the post may be wider than the screen (wide tables, equations and code scroll inside
   their own box), and the switch sits bottom-left, which stays on screen even if the page is wider. */
@media (max-width:700px){
  /* position:relative makes each scroll box contain KaTeX's hidden absolutely-positioned copy of the maths */
  .content table{display:block;max-width:100%;overflow-x:auto;position:relative}
  .content pre,.content .highlight{max-width:100%;overflow-x:auto}
  .content .katex-display{max-width:100%;position:relative}
  .content .katex{position:relative}
  .wm-fab{right:auto;left:.75rem;bottom:.75rem}
  .cite:hover::after,.cite:focus-within::after{display:none}   /* touch screens have no hover */
  figure.wm{padding:.7rem .6rem .6rem}
  figure.wm div[id^=wm-]:not(.wm-ctrl):not(.wm-read):not(.wm-prog){overflow-x:auto}
  figure.wm svg{min-width:540px}
  body{padding-bottom:4rem}
  figure [id=wm-anim-read]{min-height:7.6em}
}
.wm-detail table{display:block;overflow-x:auto}
.content .language-bibtex{position:relative}
.wm-copy{position:absolute;top:.4rem;right:.4rem;font-size:.75rem;padding:.15rem .5rem;border-radius:.25rem;border:1px solid var(--border,#ccc);background:var(--bg,#fff);color:var(--title,#222);cursor:pointer}
</style>
<script>try{var q=new URLSearchParams(location.search).get("form"),d=document.documentElement;d.classList.add("wm-js");q=q&&q.toLowerCase();if(q!=="short"&&q!=="long"&&q!=="full")q=null;if(q==="short"||(!q&&localStorage.getItem("wm-version")==="short"))d.classList.add("wm-short");}catch(e){document.documentElement.classList.add("wm-js");}</script>
<noscript><p class="small-note">The interactive figures need JavaScript. The tables in each section hold the same numbers.</p></noscript>

> **Backstory.** I had been circling this idea for a while. My earlier project, [ConceptGate](/research/conceptgate/) <span class="cite" data-ref="Pantha, N. (2026). ConceptGate: Few-Shot Concept Reading and Steering in Frozen Language Models. Preprint, Zenodo. doi:10.5281/zenodo.24287378."><a href="#ref-conceptgate">[1]</a></span>,
> reads and steers concepts inside one frozen model by treating a concept as a direction in its
> activations. The next question was whether the same direction exists in a *different* model,
> and whether something simple could transfer it across. Then, in early November 2026, "Sparks of
> Weight-Space Programming" <span class="cite" data-ref="Takehi, R., Teoh, J., Zhang, A., &amp; Khattab, O. (2026). Sparks of Weight-Space Programming: LLMs can natively read &amp; write neural network weights. Blog post, MIT CSAIL, 2 Nov 2026."><a href="#ref-sparks">[2]</a></span> showed an agent editing a small model's weights by hand, with no
> training, and Barry <span class="cite" data-ref="Barry, N. (2026). Can a Linear Program Do Weight-Space Programming? Blog post, 9 Nov 2026."><a href="#ref-barry">[3]</a></span> reduced its headline edit to one direction plus a linear program. That made
> the question concrete: can a weight-space program written for one model be transferred into another?
> This post reports what I found. The project is called **weightmap**.
{: .wm-tech}

<div class="paper-abstract wm-tech" markdown="1">
**Abstract.** When two language models read the same text, each turns every token into a vector of
numbers, its internal state. We ask whether the small model's state can be computed from the large
model's by one linear formula, a *map*, fitted in a single closed-form step with no training, and whether
that map can transfer anything from the large model into the small one. We test seven models from four
families, between 135M and 3B parameters (Qwen2.5, SmolLM2, Gemma-3, Pythia). <mark class="hl">The map predicts about
65% of the variation in the small model's state on held-out text (R² ≈ 0.65).</mark> A map that sees only the
large model's input embeddings, which encode just which token is present, already reaches 54–82% of that
score, <mark class="hl">so much of the fit is the shared token</mark>. <mark class="hl">Facts transfer partly</mark>: swapping mapped hidden states
transfers 45–82% as many facts as swapping a model's own states, and part of that is again the subject's
tokens. <mark class="hl">Compact objects do not transfer.</mark> A steering direction mapped from the large model leaves the loop
rate at 18.5% against 21% unedited, and an 8-neuron weight edit cannot be ported. A dense edit over 574
neurons beats its controls for one pair of models (loops 22.5% to 10.1% on 1,259 problems) and fails them
for a second pair. A block of the large model run inside the small one through the map is worse than
deleting the block, and no edit moved MATH accuracy. In these experiments <mark class="hl">the objects that transferred
were distributed, and the compact ones that weight-space programming relies on, one direction or eight
neurons, did not.</mark>
</div>

<div class="small-note wm-tech" markdown="1">
Everything here is training-free: forward passes, closed-form least squares, and linear programs, on one
laptop. All numbers are from stored results in the
[weightmap repository](https://github.com/NISH1001/weightmap). Sample sizes are small and stated with
each result. References were checked against their primary sources.
</div>

<div class="wm-article" markdown="1">
In November 2026, "Sparks of Weight-Space Programming" <span class="cite" data-ref="Takehi, R., Teoh, J., Zhang, A., &amp; Khattab, O. (2026). Sparks of Weight-Space Programming: LLMs can natively read &amp; write neural network weights. Blog post, MIT CSAIL, 2 Nov 2026."><a href="#ref-sparks">[2]</a></span> showed an AI agent fixing a fault in a
small language model by editing its weights directly, with no training. A follow-up <span class="cite" data-ref="Barry, N. (2026). Can a Linear Program Do Weight-Space Programming? Blog post, 9 Nov 2026."><a href="#ref-barry">[3]</a></span> reduced the
fix to a few lines of maths. Both worked on one model at a time.

This report asks whether such a fix can be transferred from one model into another. Before that, it asks
whether a small model's internal space sits inside a large model's, so that there is something to transfer
the fix through. The tests use seven small open models and no training. Three matter most below: we call SmolLM2-135M the
*tiny* model, Qwen2.5-0.5B the *small* model and Qwen2.5-1.5B the *large* model. This is the short version. Turn on
the **Long form** switch at the bottom of the screen for the full technical report.

## The idea
{: .no_toc #short-idea}

The idea has two parts. First, there may be a *mapping function* between a smaller model and a larger
one: a way to convert what happens inside one model into what happens inside the other. Second, the
larger model's space might contain the smaller model's space, so that the small model corresponds to some
part of the large one. If both hold, two questions follow: which part of the large model matches the
small one, and can the mapping transfer what the large model has into the small one?

To test this, give two models the same sentence. Inside each one, every word becomes a long list of
numbers that is rewritten layer by layer. We fit the mapping function, or *map* for short, so that it
converts one model's list into the other's. It is solved in one step, the way a line is fitted through
points. We test the map first on these internal states, where two models can be compared directly, and
then on the weights themselves.

<div class="wm-slot" data-fig="wm-fig-problem" data-cap="The idea in four steps. Each model has its own space. A map places the small space inside the large one, and maps chain between large, small and tiny. States and some facts cross the map; compact edits do not. This is a sketch of the idea, not a plot of data."></div>

We turned this into five guesses, from modest to bold, and tested each one.

<div class="wm-slot" data-fig="wm-fig-hyp" data-cap="The five guesses. S is the small model (orange), L the large one (blue), and F the map; grey is a tiny model. The star in H4 is a skill the small model lacks. Outcome: H1 and H2 hold, H3 mostly holds, H4 fails, H5 holds for prediction."></div>

## The map works, but much of it is the shared input word
{: .no_toc #short-map}

<mark class="hl">The map predicts about 65% of the small model's internal state.</mark> That sounds as if the two models think
alike. But both are reading the same word, and the word alone predicts a lot. When we gave the map only
the word, and nothing the large model had worked out about it, <mark class="hl">it still scored between 35% and 60%.</mark>
What the models share beyond the word is 13% to 29%.

<div class="wm-slot" data-fig="wm-map" data-cap="Each bar is the map's score for one layer of a smaller model, predicted from a larger one (1.5B or 3B), on a scale where 1 is perfect. Grey: what the word alone explains. Blue: what the larger model adds on top. The red tick is an untrained copy of the larger model."></div>

A claim that two models are similar inside should therefore say how much of the similarity is the input
they were both given. Maps also chain: mapping from large to small to tiny scores about 95% as well as
mapping from large to tiny directly. Concurrent work from a Stanford group reports a similar map for much
larger models <span class="cite" data-ref="Cheng, V., Liu, J., Yau, M., &amp; Ré, C. (2026). Plato&#x27;s Key. Blog post, Hazy Research, Stanford, 25 Nov 2026."><a href="#ref-platoskey">[11]</a></span>; where the two overlap, the results agree.

The same holds with a larger model, Qwen2.5-3B, which has 3 billion parameters.
The score is the same, and so is the part beyond the word. That part also holds on text from another
domain, research abstracts, where the word-only map explains almost nothing. A chain of five models, from
the 3B model down to the tiny one, scores 94% as well as the direct map.

## What transfers: facts, and a detector
{: .no_toc #short-crosses}

<mark class="hl">Facts transfer.</mark> Copy one model's internal state for one subject into another model while it is reading
about a different subject, and the second model answers about the first subject. This works about 70% as often as using the second model's own state. In eight of the ten model pairs, more than half
of that needs nothing the first model computed: the words that spell the subject are enough.

<div class="wm-slot" data-fig="wm-swap" data-cap="How often a fact transfers between two models. Grey: the receiving model's own state, the best possible. Blue and green: the other model's state, sent through the map. Orange: only the words that spell the subject, with nothing the other model worked out."></div>

<mark class="hl">A detector transfers too.</mark> The tiny model often gets stuck repeating itself. The large model did not
repeat on any of the same 200 questions. The large model can still tell when the tiny model's text has
started to repeat. Read through the map, its detector separates repeating text from normal text as well as
the tiny model's own detector does (0.93 for both, where 0.5 is chance and 1 is perfect).

Turning that detector into a fix is less certain. Inside the large model, a few neurons carry the detector.
We re-expressed it through 574 of the tiny model's own neurons and wrote it into the tiny model's weights,
so that it switches on a push away from repeating. On 200 questions, repetition fell from 21% of answers
to 10%, and three scrambled versions of the same edit did not help.

On 1,259 questions the result holds for this pair of models: 22.5% to 10.1%, where
five scrambled versions give 18.6% to 30.6%. For a second small model it does not hold. The edit halves
repetition there too, but two scrambled versions that carry no signal from the large model do as well or
better. <mark class="hl">So we do not claim that the fix transfers.</mark>

<div class="wm-slot" data-fig="wm-big" data-cap="Share of 1,259 answers where a small model gets stuck repeating, with error bars. The dashed line is no edit. First button: the detector edit beats all five scrambled versions (orange) for the tiny model. Second button: for a second small model, two scrambled versions do as well or better. Third button: the same detector in every row, with the push taken from the tiny model, from the large model through the map, or scrambled."></div>

Two facts limit even the first result. The push itself is the tiny model's own "repeating" direction, and
the detector had been trained on the tiny model's own repeating texts. So it shows that the large model's
detector can be rewritten in the tiny model's neurons. It does not show the large model knows something the
tiny one lacks. The tiny model's own 8-neuron edit did slightly better on the 200 questions, at 8.5%.

We also tested the push by itself. We kept the tiny model's own detector and replaced its push with the
large model's "repeating" direction, sent through a map fitted on unrelated text. On 1,259 questions
repetition fell from 22.5% to 18.5%, about two thirds of what the tiny model's own direction achieves. A
scrambled direction gave 20.2%, and the gap between the two is within noise. This is weak support that the
direction of a fix can come from another model.

## What does not transfer: compact edits, parts and skill
{: .no_toc #short-not}

<mark class="hl">A steering direction does not transfer.</mark> We located the "repeating" direction inside the large model,
mapped it across, and pushed the tiny model away from it. If the map is fitted on the very texts in which
the tiny model repeats, repetition falls from 21% to 11%. That is an artefact: such a map hands back the
tiny model's own direction. With a map fitted on unrelated text, repetition stays at 18.5%.

<div class="wm-slot" data-fig="wm-loops" data-cap="Share of answers where the tiny model gets stuck repeating, after pushing it away from each direction, with error bars. The dashed line is no edit. The tiny model's own direction (S) helps. The large model's direction (L) helps only when the map was fitted on the same texts, which is an artefact."></div>

<mark class="hl">The detector does not transfer in compact form either.</mark> Squeezed into 8 neurons, the size weight-space
programming works with, it did not help. This is not because the tiny model lacks the information. With
no limit on the number of neurons, the same detector worked as an edit for one pair of models.

<div class="wm-slot" data-fig="wm-lp-test" data-cap="Repetition after each 8-neuron edit, with error bars; the dashed line is no edit. S is the tiny model and L the large one. The tiny model's own edit works. The 8-neuron edit copied from the large model does not."></div>

We also replaced one layer of the small model with a layer from the large one, mapping on the way in and
on the way out. The small model became worse than if we had deleted the layer.

<div class="wm-slot" data-fig="wm-tx" data-cap="0% means as bad as deleting the layer, 100% means as good as the original. The large model's layer, used as is (blue), lands below zero. Even adjusted (green), it does worse than a simple stand-in built from the small model alone (grey)."></div>

<mark class="hl">No edit improved the small model's maths.</mark> None of the problems it never solves became solvable. The
models also largely succeed on the same problems: the large model solves 82% of the maths problems the
small one solves. So a small model has little to give a large one, and what the large model has beyond
the small one did not transfer.

<div class="wm-slot" data-fig="wm-venn" data-cap="Problems solved by the tiny (SmolLM2-135M), small (Qwen-0.5B) and large (Qwen-1.5B) models. Most of what a smaller model solves, a larger one solves too, on maths and on trivia. The last two buttons show the same for Qwen-0.5B, Qwen-1.5B and Qwen-3B."></div>

## Why
{: .no_toc #short-why}

Our reading is this. Each model passes a running summary of the text from layer to layer. Both models are
tied to the same words going in and coming out, so the summaries line up well enough to map as a whole. A
compact edit is different. One direction, or a few neurons, is found inside one model from that model's
own activity, and in these tests it stayed specific to that model.

In short: <mark class="hl">a map between models transfers information in distributed form.</mark> The small edits that
weight-space programming writes by hand stay with the model they were found in.

## Limitations
{: .no_toc #short-limitations}

These results come from small models and small tests. All seven models have 3 billion parameters or
fewer, and larger models may share more than these do. Most comparisons rest on 86 to 200 examples and
some on fewer, so several of the differences reported here are within noise. Repetition rates measured on
200 questions move by about 10 points between runs, so the main edit tests use 1,259. We tested one behaviour,
repetition, and one kind of weight edit. Two
positive results lack a control with independent texts: the large model's detector, and one direction in the maths
test, were both fitted on the texts under study. The word-only check is a lower bound, so the part the
models share beyond the word may be smaller than 13% to 29%.

## What's next
{: .no_toc #short-next}

Five next steps follow. First, test the idea with weight-space programming itself: let an AI agent read two models'
weights and try to transfer a fix from one to the other, a much freer search than the linear map used here. Second, repeat everything on larger general-purpose models, to see whether layers and neurons start to correspond as models grow. Third, compare a model with a fine-tuned copy of itself. The two share
their neurons, so an edit may transfer over with no map at all, and the interesting question is how long
that lasts as fine-tuning goes on. Fourth, take a small model that has been properly fine-tuned on one
subject and ask whether it still fits inside a general large model, or whether it now knows things the
large one does not. Fifth, use the large model's weights, sent through the map, as the starting point for
a small model. Nothing here added skill with no training at all, but a mapped start might still make
training shorter.

The code and all results are on [GitHub](https://github.com/NISH1001/weightmap).
</div>

<div class="wm-long" markdown="1">
## 1. Introduction

<div class="wm-tech" markdown="1">
This project grew out of two lines of work: steering a model through directions in its activations, and
editing a model's weights directly. This section connects them, states the problem, lists the hypotheses
and summarises what we found.
</div>

### 1.1 Background: concept steering and weight-space programming

<div class="wm-tech" markdown="1">
Our previous work, [ConceptGate](/research/conceptgate/) <span class="cite" data-ref="Pantha, N. (2026). ConceptGate: Few-Shot Concept Reading and Steering in Frozen Language Models. Preprint, Zenodo. doi:10.5281/zenodo.24287378."><a href="#ref-conceptgate">[1]</a></span>, works inside a single model: it estimates a concept direction from a few
examples and adds or subtracts it during generation, as in activation steering <span class="cite" data-ref="Turner, A. M., et al. (2023). Steering Language Models With Activation Engineering. arXiv:2308.10248."><a href="#ref-actadd">[4]</a></span>. Two facts make a
cross-model version plausible. Different models' representations become more alike as models improve
<span class="cite" data-ref="Huh, M., Cheung, B., Wang, T., &amp; Isola, P. (2024). The Platonic Representation Hypothesis. ICML 2024. arXiv:2405.07987."><a href="#ref-prh">[5]</a></span>, and steering vectors have been transferred between models through learned maps <span class="cite" data-ref="Oozeer, N., et al. (2025). Activation Space Interventions Can Be Transferred Between Large Language Models. arXiv:2503.04429."><a href="#ref-oozeer">[6]</a></span>.

Weight-space programming <span class="cite" data-ref="Takehi, R., Teoh, J., Zhang, A., &amp; Khattab, O. (2026). Sparks of Weight-Space Programming: LLMs can natively read &amp; write neural network weights. Blog post, MIT CSAIL, 2 Nov 2026."><a href="#ref-sparks">[2]</a></span> suggests a stronger use of such a map. If an agent can write a behaviour directly into
weights, then a map between models might do more than translate activations. It might translate
*edits*, or even transfer a larger model's ability into a smaller one on the weights, without the training
that distillation requires.
</div>

### 1.2 Problem statement

<div class="wm-tech wm-statement" markdown="1">
Is there a training-free mapping function between a small and a large language model, such that the
large model's internal space contains the small model's? If there is, what can it transfer from the large
model into the small one: states, facts, behaviours, weight edits, or ability?
</div>

<div class="wm-tech" markdown="1">
Formally, let $S$ and $L$ be two pretrained language models, with $S$ the smaller and less capable of the two. When
both read the same text, each produces a state vector for every token $t$ at every layer:
$h^S_t \in \mathbb{R}^{d_S}$ in the small model and $h^L_t \in \mathbb{R}^{d_L}$ in the large one, with
$d_S < d_L$. These vectors form each model's residual stream, the representation its blocks read from and
write to. *Layer* $\ell$ means the residual stream after block $\ell$, and *block* means the attention and MLP
computation between two layers. We drop the layer index when the layer is fixed.

We look for a map $F : \mathbb{R}^{d_L} \to \mathbb{R}^{d_S}$ between a layer of $L$ and a layer of $S$
such that $F(h^L_t) \approx h^S_t$ on text that was not used to fit it. We restrict $F$ to maps obtained
without gradient training, which in this report means linear maps with a closed-form solution. The
restriction keeps the map cheap to compute and easy to analyse, and it matches the premise of weight-space
programming, where edits are derived and applied without training.

The problem has two parts. The first is existence: whether such an $F$ can be found, and how much of its
accuracy reflects structure the two models share, as opposed to the input they share. The second is use.
Given $F$, an object defined inside $L$ can be moved into $S$: a state, a direction separating two sets of
states, the state that encodes a fact, a block, or an edit to the weights. For each kind of object we ask
whether the moved object has the effect in $S$ that the original has in $L$. <mark class="hl">The strongest form of the
question is whether anything moved in this way gives $S$ an ability it does not already have.</mark> Figure 1
walks through the idea.
</div>

<figure class="wm wm-sketch" id="wm-fig-problem">
<div class="wm-ctrl"><span class="wm-seg" id="wm-anim-steps"></span><button type="button" id="wm-anim-play" class="wm-run">Pause</button></div>
<div id="wm-anim"></div>
<div class="wm-read" id="wm-anim-read" style="min-height:2.6em"></div>
<figcaption><b>Figure 1.</b> The figure sketches the idea in four steps. Each model has its own space of internal states. A map places the small model's space inside a region of the large model's, and maps chain between a large model, a small one and a tiny one. Whole states and some facts cross the map. Compact edits, such as one direction or eight neurons, do not, and what only the large model has stays where it is. The figure is a schematic of the claims tested in this report and is not drawn from data; the evidence is in §4 to §6.</figcaption>
</figure>

### 1.3 Hypotheses

<div class="wm-tech" markdown="1">
We state the problem as five hypotheses, ordered from the weakest claim to the strongest. Each is given
with the observation that would support it and the observation that would count against it. Figure 2
draws one sketch per hypothesis.

**H1, related representations.** At matched layers, the states of $S$ and $L$ on the same tokens are
linearly related. Support would be a high held-out $R^2$ for a linear map between them. The claim is only
interesting if the relation exceeds what the shared input explains, so it fails if a map fitted from
$L$'s input embeddings alone does as well (§4.1, §4.2).

**H2, a training-free map.** A single linear $F$, fitted in closed form, predicts $S$'s states from
$L$'s on held-out text, including when the two models come from different families. It fails if the fit
depends on training, on a nonlinear map, or on the models sharing a tokenizer (§4.1, §4.3).

**H3, containment.** What $S$ represents and can do is a subset of what $L$ represents and can do. In
representations, support would be $L$ predicting $S$ better than $S$ predicts $L$, and $S$ being
recoverable from a subset of $L$'s coordinates. In behaviour, support would be the problems $S$ solves
forming a subset of the problems $L$ solves (§4.3, §5.2).

**H4, ability transfer.** Objects moved from $L$ into $S$ through $F$ make $S$ more accurate on tasks
where $L$ is better. Support would be a gain in held-out accuracy, and in particular $S$ solving problems
it otherwise never solves. It fails if accuracy is unchanged, or if only problems $S$ could already solve
some of the time are affected (§5.1).

**H5, composition.** For three models $M_1$, $M_2$, $M_3$, the composed map $F_{23} \circ F_{12}$ performs
as well as a map fitted directly from $M_1$ to $M_3$. It fails if error accumulates along the chain (§4.4).

The weight-space programming results add two questions that the hypotheses above do not cover, and §6
tests them: whether $F$ relates the two models' *computation*, so that a block of $L$ can run inside $S$,
and whether a sparse weight edit found in $L$ can be transferred into $S$.
</div>

<figure class="wm wm-sketch" id="wm-fig-hyp">
<div id="wm-hyp"><svg viewBox="0 0 680 190" role="img" aria-label="Five sketches, one per hypothesis: related regions, a map, containment, ability transfer, and chained maps">
<defs>
<filter id="wm-rough" x="-5%" y="-5%" width="110%" height="110%"><feTurbulence type="fractalNoise" baseFrequency="0.035" numOctaves="2" seed="4" result="n"/><feDisplacementMap in="SourceGraphic" in2="n" scale="3.5"/></filter>
<marker id="wm-sk-ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M1,1 L9,5 L1,9" fill="none" stroke="var(--title,#222)" stroke-width="1.6"/></marker>
</defs>
<g filter="url(#wm-rough)" fill="none" stroke="var(--title,#222)" stroke-width="1.8" stroke-linecap="round"><path d="M136,20 L136,180" stroke="var(--border,#ddd)"/><path d="M272,20 L272,180" stroke="var(--border,#ddd)"/><path d="M408,20 L408,180" stroke="var(--border,#ddd)"/><path d="M544,20 L544,180" stroke="var(--border,#ddd)"/><circle cx="50" cy="96" r="28" fill="var(--wm-orange)" fill-opacity=".2" stroke="var(--wm-orange)"/><circle cx="84" cy="96" r="36" fill="var(--wm-blue)" fill-opacity=".2" stroke="var(--wm-blue)"/><circle cx="168" cy="100" r="17" fill="var(--wm-orange)" fill-opacity=".2" stroke="var(--wm-orange)"/><circle cx="238" cy="100" r="24" fill="var(--wm-blue)" fill-opacity=".2" stroke="var(--wm-blue)"/><path d="M214,94 C202,84 194,84 186,92" marker-end="url(#wm-sk-ah)"/><circle cx="340" cy="96" r="42" fill="var(--wm-blue)" fill-opacity=".2" stroke="var(--wm-blue)"/><circle cx="330" cy="104" r="18" fill="var(--wm-orange)" fill-opacity=".2" stroke="var(--wm-orange)"/><circle cx="440" cy="104" r="17" fill="var(--wm-orange)" fill-opacity=".2" stroke="var(--wm-orange)"/><circle cx="510" cy="104" r="24" fill="var(--wm-blue)" fill-opacity=".2" stroke="var(--wm-blue)"/><path d="M488,92 C476,70 462,70 452,86" marker-end="url(#wm-sk-ah)"/><path d="M510,94 l3,7 l8,1 l-6,5 l2,8 l-7,-4 l-7,4 l2,-8 l-6,-5 l8,-1 z" fill="var(--wm-red)" stroke="var(--wm-red)"/><circle cx="656" cy="108" r="17" fill="var(--wm-blue)" fill-opacity=".2" stroke="var(--wm-blue)"/><circle cx="612" cy="108" r="12" fill="var(--wm-orange)" fill-opacity=".2" stroke="var(--wm-orange)"/><circle cx="572" cy="108" r="8" fill="var(--wm-grey)" fill-opacity=".3" stroke="var(--wm-grey)"/><path d="M638,108 L627,108" marker-end="url(#wm-sk-ah)"/><path d="M599,108 L582,108" marker-end="url(#wm-sk-ah)"/><path d="M652,88 C628,58 590,58 572,96" stroke-dasharray="5 5" marker-end="url(#wm-sk-ah)"/></g>
<g fill="var(--title,#222)"><text x="68" y="26" text-anchor="middle" font-size="15" font-weight="700">H1 · related</text><text x="68" y="176" text-anchor="middle" font-size="12.5" fill="var(--text,#666)">S and L overlap</text><text x="204" y="26" text-anchor="middle" font-size="15" font-weight="700">H2 · a map</text><text x="204" y="176" text-anchor="middle" font-size="12.5" fill="var(--text,#666)">F : L → S</text><text x="340" y="26" text-anchor="middle" font-size="15" font-weight="700">H3 · contained</text><text x="340" y="176" text-anchor="middle" font-size="12.5" fill="var(--text,#666)">S inside L</text><text x="476" y="26" text-anchor="middle" font-size="15" font-weight="700">H4 · ability moves</text><text x="476" y="176" text-anchor="middle" font-size="12.5" fill="var(--text,#666)">L's skill → S ?</text><text x="612" y="26" text-anchor="middle" font-size="15" font-weight="700">H5 · chains</text><text x="612" y="176" text-anchor="middle" font-size="12.5" fill="var(--text,#666)">chain = direct ?</text><text x="200" y="78" text-anchor="middle" font-size="15" font-weight="700">F</text><text x="470" y="64" text-anchor="middle" font-size="15" font-weight="700">?</text><text x="612" y="56" text-anchor="middle" font-size="12">direct</text></g>
</svg></div>
<figcaption><b>Figure 2.</b> One sketch per hypothesis. Orange is the small model, blue the large one, grey a tiny one. H1 to H3 are about representations. H4 asks whether the map can move an ability the small model lacks (the star). H5 asks whether a chain of maps equals a direct map.</figcaption>
</figure>

### 1.4 Findings

| Claim | Result | Evidence |
|---|---|---|
| H1, H2: a map exists | Yes, for representations | R² 0.64–0.73 held out; the large model's input embeddings alone give 0.35–0.60 (§4.2). Same with Qwen2.5-3B as $L$; the part beyond the embeddings holds on another domain (§4.2) |
| H3: containment | Mostly, in behaviour | Large solves 82% of small's MATH problems and 62% of its NQ answers; its overall accuracy is 42% and 12% (§5.2). The gap between the two map directions is a width effect (§4.1) |
| H4: ability transfer | No for adding ability; a small unlock for facts | MATH −0.9 points [−7.3, +5.5]; 0 of 9 "absent" MATH problems solved (§5.1). With Qwen2.5-3B as $L$: MATH −2.7 [−9.1, +3.6], NQ −3.0 [−5.7, −0.3] (§5.1). Unlock of facts the recipient misses: 11–17% recovered, not above the subject-token control (§5.5) |
| H5: composition | Yes for prediction; unclear for behaviour | R² keeps 95% along a 3-step chain and 94% along a 4-step chain from Qwen2.5-3B (§4.4); fact swap keeps 53–78%, not significant at n = 86 (§4.4) |
| A steering direction transfers | No | Through an independent map: cosine 0.82, within the random-relabelling range; loops 18.5% against 21% (§5.3) |
| Facts transfer | Partly | 56–82% of the own-state ceiling; subject tokens alone give 26–62% (§5.4). 45–82% when the pairs with Qwen2.5-3B are included |
| Blocks transfer | No | A transplanted block is worse than deletion (§6.2) |
| Weight edits transfer | Not shown | Trigger in 8 neurons: no (R² 0.05). Trigger in 574 neurons, gating the small model's own direction: loops 22.5% to 10.1% on 1,259 problems for one pair of models, controls 18.6–30.6%; the same edit fails its controls for a second pair (§6.4, §6.5) |
| The direction of an edit transfers | Weakly | $L$'s loop direction through an independent map, as the payload of $S$'s own edit: loops 22.5% to 18.5% on 1,259 problems; relabelled control 20.2%, gap not significant (§6.5) |

## 2. Related work

<div class="wm-tech" markdown="1">
Weight-space programming starts with Takehi et al. <span class="cite" data-ref="Takehi, R., Teoh, J., Zhang, A., &amp; Khattab, O. (2026). Sparks of Weight-Space Programming: LLMs can natively read &amp; write neural network weights. Blog post, MIT CSAIL, 2 Nov 2026."><a href="#ref-sparks">[2]</a></span>, who show an LLM agent reading and editing the weights
of Qwen3.5-0.8B without training; their headline edit lifts MATH-500 from 7.9% to 48.1% by reducing
repetition loops. Barry <span class="cite" data-ref="Barry, N. (2026). Can a Linear Program Do Weight-Space Programming? Blog post, 9 Nov 2026."><a href="#ref-barry">[3]</a></span> shows that this edit can be written with a single "looping minus productive"
direction, and that a linear program finds an equivalent edit confined to eight columns in each of two layers.
Lin <span class="cite" data-ref="Lin, J. (2026). Hiding a Rule Inside Another Model&#x27;s Weights. Blog post, 5 Nov 2026."><a href="#ref-trigger">[7]</a></span> writes a new conditional rule into a model's weights in closed form. <mark class="hl">All of these edit one
model at a time. None maps between models or ports an edit.</mark>

On the representation side, the Platonic Representation Hypothesis <span class="cite" data-ref="Huh, M., Cheung, B., Wang, T., &amp; Isola, P. (2024). The Platonic Representation Hypothesis. ICML 2024. arXiv:2405.07987."><a href="#ref-prh">[5]</a></span> argues that
models converge to a shared representation. CKA <span class="cite" data-ref="Kornblith, S., Norouzi, M., Lee, H., &amp; Hinton, G. (2019). Similarity of Neural Network Representations Revisited. ICML 2019. arXiv:1905.00414."><a href="#ref-cka">[8]</a></span> measures similarity between layers of different
widths. Model stitching <span class="cite" data-ref="Bansal, Y., Nakkiran, P., &amp; Barak, B. (2021). Revisiting Model Stitching to Compare Neural Representations. NeurIPS 2021. arXiv:2106.07682."><a href="#ref-stitching">[9]</a></span> joins the bottom of one network to the top of another through a small
trained layer; our block transplant (§6.2) is a training-free stitch of a single block.

Closest to our behaviour experiment, Oozeer et al. <span class="cite" data-ref="Oozeer, N., et al. (2025). Activation Space Interventions Can Be Transferred Between Large Language Models. arXiv:2503.04429."><a href="#ref-oozeer">[6]</a></span> transfer steering vectors between LLMs with learned
mappings. Our loop-direction result (§5.3) differs from theirs. Through a map fitted on unrelated text, the mapped direction does not reduce loops. We also compare it with the small model's own direction and with random relabellings of the same texts.

In pruning, SliceGPT <span class="cite" data-ref="Ashkboos, S., et al. (2024). SliceGPT: Compress Large Language Models by Deleting Rows and Columns. ICLR 2024. arXiv:2401.15024."><a href="#ref-slicegpt">[10]</a></span> shrinks a model's residual width by deleting rows and columns of its
weight matrices. §4.3 asks the reverse question of two independently trained models: does the small one
look like a slice of the large one?

In concurrent work, Cheng et al. <span class="cite" data-ref="Cheng, V., Liu, J., Yau, M., &amp; Ré, C. (2026). Plato&#x27;s Key. Blog post, Hazy Research, Stanford, 25 Nov 2026."><a href="#ref-platoskey">[11]</a></span> fit a rotation plus one scale between twelve LLMs
(1.5B–27B) and transfer factual recall by swapping hidden states.[^cw] We adopt their swap test in §5.4
and add token-identity controls to it.
</div>

## 3. Experimental setup

<div class="wm-tech" markdown="1">
Every experiment shares the same four ingredients: a set of models, a way to line up their tokens, a
closed-form map between their states, and a held-out score. This section defines each. Individual
experiments add their own tasks and controls where they are reported.
</div>

### 3.1 Models

| Role | Model | Layers | Width $d$ | MLP neurons |
|---|---|---|---|---|
| Large $L$ | Qwen2.5-1.5B-Instruct | 28 | 1536 | 8960 |
| Larger $L$ | Qwen2.5-3B-Instruct | 36 | 2048 | 11008 |
| Small $S$ | Qwen2.5-0.5B-Instruct | 24 | 896 | 4864 |
| Small | SmolLM2-360M | 32 | 960 | 2560 |
| Tiny | SmolLM2-135M | 30 | 576 | 1536 |
| Small, other family | Gemma-3-270M (base) | 18 | 640 | 2048 |
| Small, §4.4 only | Pythia-160M | 12 | 768 | 3072 |

<div class="wm-tech" markdown="1">
The width $d$ is the number of values the model transfers per token between blocks (the residual stream).
The three Qwen models share a tokenizer; the others use different ones. Unless stated otherwise, $S$ is
Qwen2.5-0.5B-Instruct and $L$ is Qwen2.5-1.5B-Instruct, written Qwen-0.5B and Qwen-1.5B below. Qwen2.5-3B-Instruct, written Qwen-3B or 3B, is a second and larger $L$ in §4, §5.1, §5.2, §5.4 and §5.5. In §5.3 and §6.3 to §6.5 the small model is SmolLM2-135M, with SmolLM2-360M as a second small model in §6.5.
</div>

<div class="wm-detail" markdown="1">
**Checkpoints and hardware.** All models are the public Hugging Face checkpoints, run in bfloat16 on one
MacBook through PyTorch MPS. The base SmolLM2-135M is used for the loop and edit
experiments (§5.3, §6.4); its Instruct variant is used once, in §5.2, because the base model has no chat
template.

**Texts used to fit maps.** Unless stated otherwise, maps are fitted on Qwen-1.5B's own greedy answers to
120 MATH and 400 Natural Questions training prompts: 520 texts, answers only, with no chat template. Both
models then read the same text.

**Tasks.**

| Task | Data | Prompt | Grading |
|---|---|---|---|
| Reasoning | MATH: 120 sampled from `EleutherAI/hendrycks_math` train for directions; 150 sampled from `HuggingFaceH4/MATH-500` for evaluation | System: "Please reason step by step, and put your final answer within \boxed{}." Up to 512 new tokens | Last `\boxed{}` compared with `math-verify` |
| Facts | NQ-Open: 400 train, 400 validation | System: "Answer the question with a short factual answer (a few words). Do not explain." Up to 24 new tokens | Normalised; correct if any gold alias is a substring of the first output line |
| Looping | GSM8K: 400 train prompts for directions, 60 for tuning, 200 test prompts | Plain question, up to 256 new tokens | Repetition detector (§5.3) |
| Fact swap | CounterFact, 6,555 prompts from 34 relations | Raw completion prompt | First answer token |

Decoding is greedy everywhere except the blocked/absent sampling of §5.1 (temperature 0.8, top-p 0.95).
The experiments were sized to run in about 15 minutes each.
</div>

### 3.2 Token alignment

<div class="wm-tech" markdown="1">
<mark class="hl">Two models can only be compared where both have read the same text.</mark> For each token we record the
character offset where it ends, and keep positions where both tokenizers end a token at the same
character (Figure 3). We sample up to 32 such positions per text and cap the total at 12,000. Position 0 is
excluded, because models place very large activations there <span class="cite" data-ref="Xiao, G., et al. (2024). Efficient Streaming Language Models with Attention Sinks. ICLR 2024. arXiv:2309.17453."><a href="#ref-sinks">[12]</a></span> <span class="cite" data-ref="Sun, M., et al. (2024). Massive Activations in Large Language Models. COLM 2024. arXiv:2402.17762."><a href="#ref-massive">[13]</a></span>: in Qwen-0.5B the first
token's state has norm 1,556 against about 15 for the rest. States whose norm exceeds five times the median state norm
are dropped for the same reason.
</div>

<figure class="wm">
<div class="wm-ctrl"><label>Text</label><span class="wm-seg" id="wm-al-text"></span></div>
<div class="wm-ctrl" id="wm-al-own" hidden><label for="wm-al-input">Your text</label><input id="wm-al-input" type="text" maxlength="120" value="The discriminant of x^2 - 49 is 196." style="flex:1 1 240px;min-width:170px;font:inherit;font-size:.85rem;padding:.3rem .5rem;border:1px solid var(--border,#ccc);border-radius:.3rem;background:var(--bg,#fff);color:var(--title,#222)"><button type="button" id="wm-al-run" class="wm-run">Load tokenizers and run</button></div>
<div class="wm-ctrl"><label>Tokenizers</label><span class="wm-seg" id="wm-al-pair"></span></div>
<div class="wm-legend"><span><i style="background:var(--wm-green)"></i>both tokenizers end a token here: position kept</span><span><i style="background:var(--wm-red)"></i>only one ends a token here: position skipped</span></div>
<div class="wm-prog" id="wm-al-prog" role="progressbar" aria-label="Tokenizer download" aria-valuemin="0" aria-valuemax="100" hidden><div></div></div>
<div id="wm-align"></div>
<div class="wm-read" id="wm-align-read"></div>
<figcaption><b>Figure 3.</b> Real tokenizations of the same text by two tokenizers, drawn to character position. A position is usable for fitting the map only where both tokenizers end a token at the same character. Common words split identically; rarer words such as "discriminant" or "Eiffel" do not. The three sample texts are precomputed. "Your own text" downloads the two tokenizer vocabularies on request (Qwen2.5 7 MB, SmolLM2 2 MB, Gemma-3 20 MB) and runs them in the browser with transformers.js; the text is not sent anywhere. Hover a token for its end offset.</figcaption>
</figure>

<div class="wm-detail" markdown="1">
**What a state is.** For the text "Tom has 3 apples." the Qwen tokenizer produces six tokens. Each token
starts as one row of the embedding table (151,936 rows × 896 columns in Qwen-0.5B) and every block adds
to that row. Requesting all hidden states returns 25 tables for Qwen-0.5B, the embedding plus one after
each of 24 blocks, each of shape tokens × 896. The first four of 896 values per token, and the row norm:

| Token | Layer 0 (embedding) | Norm | Layer 9 | Norm |
|---|---|---|---|---|
| `Tom` | −0.034, 0.006, 0.013, 0.004 | 0.41 | −1.93, −8.62, −4.54, −0.63 | **1555.7** |
| `␣has` | −0.009, 0.025, 0.002, 0.010 | 0.38 | 1.16, 0.11, 0.70, 0.10 | 15.7 |
| `␣` | −0.015, −0.013, −0.010, −0.008 | 0.60 | −0.31, −0.31, 0.90, 0.16 | 14.4 |
| `3` | −0.011, −0.009, 0.003, −0.018 | 0.52 | 0.63, −0.03, 0.06, 0.63 | 14.1 |
| `␣apples` | −0.004, 0.012, −0.005, 0.005 | 0.42 | 0.08, 0.12, −0.01, 0.56 | 15.1 |
| `.` | −0.016, 0.005, −0.023, −0.000 | 0.53 | 0.08, 0.36, 0.57, 0.61 | 14.6 |

The individual coordinates transfer no labels. Meaning is spread over many coordinates, which is why two
models cannot be compared coordinate by coordinate and a fitted map is needed. Qwen-1.5B describes the
same six tokens with rows of 1,536 values; at its layer 10 the first token's norm is 11,637.

**Alignment example.** If tokenizer A splits "unbelievable!" as `un|believ|able|!`, ending tokens at
characters 2, 8, 12, 13, and tokenizer B splits it as `unbel|ievable|!`, ending at 5, 12, 13, then the shared
end offsets are 12 and 13, giving two aligned pairs. At character 12 both models have read exactly
"unbelievable". For the two Qwen models every position aligns.
</div>

### 3.3 Fitting the mapping function

<div class="wm-tech" markdown="1">
Let $X \in \mathbb{R}^{n \times d_L}$ and $Y \in \mathbb{R}^{n \times d_S}$ hold the paired states. Row $t$ of
$X$ is the state of $L$ at aligned token $t$, and row $t$ of $Y$ is the state of $S$ at the same token. For
Qwen-1.5B and Qwen-0.5B, $d_L = 1536$ and $d_S = 896$, and $n$ is between a few thousand and 15,000
tokens.

We want a matrix $W$ for which $XW$ is close to $Y$. Minimising the squared error, with a penalty on the
size of $W$,

$$\min_W \; \lVert Y - XW \rVert_F^2 + \lambda \lVert W \rVert_F^2$$

is ridge regression, and its minimiser can be written down directly:
</div>

$$W = (X^\top X + \lambda I)^{-1} X^\top Y, \qquad \hat{y} = xW + b$$

<div class="wm-tech" markdown="1">
<mark class="hl">No iteration is involved.</mark> $W$ is obtained by solving one linear system of size $d_L \times d_L$, which
takes under a second. This is what "closed form" and "training-free" mean in this report.

Before fitting, the mean of each column is subtracted from $X$ and from $Y$. A new state $x$ from $L$ is
then mapped to $\hat{y} = xW + b$, where $b = \bar{y} - \bar{x}W$ restores the means. The penalty
$\lambda$ stops $W$ from fitting noise along directions in which $X$ barely varies. It is chosen by
fitting on four fifths of the training texts and scoring on the remaining fifth.

$W$ has $d_L$ rows and $d_S$ columns, $1536 \times 896$ for the Qwen pair. Column $j$ holds the weights
with which the 1,536 coordinates of $L$ are combined to predict coordinate $j$ of $S$. The same $W$ is
applied to every token.

Two properties of a linear map are used later. First, a difference between two states maps without the
offset, since $(x_1 W + b) - (x_2 W + b) = (x_1 - x_2)W$. A *direction*, such as the difference between
the mean states of two groups of tokens, is therefore transferred by a single matrix product (§5.1, §5.3).
Second, <mark class="hl">maps compose by multiplication</mark>: applying $W_{12}$ and then $W_{23}$ is the single map
$W_{12} W_{23}$ (§4.4).

For comparison, §4.2 also uses a more constrained map, orthogonal Procrustes. It allows only a rotation
$R$ of the coordinates, a matrix with orthonormal columns that cannot stretch or re-weight individual
coordinates, followed by one scale factor $s$: $\hat{y} = \bar{y} + s\,(x - \bar{x})R$. A rotation can
relate two spaces only if they have the same shape up to orientation, so it is a stricter test of
similarity than ridge.
</div>

<div class="wm-detail" markdown="1">
**The one-dimensional case.** If each state were a single number, the map would be $y \approx wx$. Least
squares gives $w = \sum x_i y_i / \sum x_i^2$, and a ridge penalty $\lambda w^2$ adds $\lambda$ to the
denominator: $w = \sum x_i y_i / (\sum x_i^2 + \lambda)$. With training points (1, 1.2), (2, 1.9), (3, 3.2),
(4, 3.9): $\sum xy = 30.2$, $\sum x^2 = 30$, so $w = 1.007$ at $\lambda = 0$ and $0.755$ at $\lambda = 10$. Figure 4 shows the effect of the penalty.

<figure class="wm">
<div class="wm-ctrl"><label for="wm-ridge-l">λ</label><input id="wm-ridge-l" type="range" min="0" max="60" step="1" value="0"><output id="wm-ridge-lv"></output></div>
<div id="wm-ridge"></div>
<div class="wm-read" id="wm-ridge-read"></div>
<figcaption><b>Figure 4.</b> Ridge regression with one input and one output. Filled points are used for fitting, hollow points are held out. The penalty shrinks the slope. One clean variable needs no penalty; with 1,536 correlated inputs it matters, which is why λ is chosen on held-out data.</figcaption>
</figure>

**The matrix case.** $X^\top X$ ($1536 \times 1536$) plays the role of $\sum x^2$ and $X^\top Y$
($1536 \times 896$) the role of $\sum xy$. A toy with three $L$ coordinates, two $S$ coordinates and four
tokens:

$$\begin{pmatrix}1&0&2\\0&1&1\\2&1&0\\1&1&1\end{pmatrix}\begin{pmatrix}0.5&0\\0&1\\0.5&-0.5\end{pmatrix}=\begin{pmatrix}1.5&-1\\0.5&0.5\\1&1\\1&0.5\end{pmatrix}$$

The top-left entry is row 1 of $X$ times column 1 of $W$: $1(0.5) + 0(0) + 2(0.5) = 1.5$. The real $W$ has
about 1.38 million entries and is solved in one call.

**Details of the fit.** $\lambda$ is $\lambda_{\text{rel}}$ times the mean feature variance times $n$,
with $\lambda_{\text{rel}}$ taken from a grid of four values between $10^{-4}$ and $1$. The controls of §4.2 and the
chains of §4.4 choose $\lambda$ on an inner split of the training texts. The library fits used elsewhere (§4.1, the five-model comparison, the first map of §5.3 and the map of §6.4) choose it on the same held-out fifth that is reported,
which is slightly optimistic with a four-value grid.
Computation is float64 on CPU.

**Rotation map.** With centred $X$, $Y$ and the singular value decomposition $X^\top Y = U \Sigma V^\top$,
the rotation is $R = UV^\top$ and the least-squares scale is $s = \operatorname{tr}(\Sigma) / \lVert XR
\rVert_F^2$, giving $\hat{y} = \bar{y} + s\,(x - \bar{x})R$. $R$ has orthonormal columns, so it cannot
re-weight coordinates the way ridge can.

</div>

### 3.4 Scoring

<div class="wm-tech" markdown="1">
Map quality is $R^2$ on held-out **texts**:
</div>

$$R^2 = 1 - \frac{\sum_t \lVert y_t - \hat{y}_t \rVert^2}{\sum_t \lVert y_t - \bar{y} \rVert^2}$$

<div class="wm-tech" markdown="1">
Neighbouring tokens in one text have near-identical states, so we split by text. Scored on chat-formatted text, the same map gives 0.85. Most of that excess comes from chat-template tokens, which every text shares and
both models encode alike; on answer text with whole texts held out the figure is 0.66. <mark class="hl">All numbers
below use answer text only, with whole texts held out.</mark>

In §4.1, §5.1, §5.3 and the five-model comparison, layers are paired by linear CKA <span class="cite" data-ref="Kornblith, S., Norouzi, M., Lee, H., &amp; Hinton, G. (2019). Similarity of Neural Network Representations Revisited. ICML 2019. arXiv:1905.00414."><a href="#ref-cka">[8]</a></span>, which for one-dimensional data reduces to squared correlation.
Matches roughly follow depth order (for example Qwen-0.5B layer 10 ↔ Qwen-1.5B layer 13).
</div>

<div class="wm-detail" markdown="1">
**Worked $R^2$.** Targets $(2, 4, 6, 8)$, predictions $(3, 4, 5, 8)$, mean 5. Residual sum of squares
$1 + 0 + 1 + 0 = 2$; total $9 + 1 + 1 + 9 = 20$; $R^2 = 1 - 2/20 = 0.90$. For vector targets both sums run
over every coordinate of every held-out token.

**Where 0.85 came from.** A 2×2 on the Qwen pair (S10 ↔ L13 / S14 ↔ L17):

| Text used to fit and score | Token-level holdout | Text-level holdout |
|---|---|---|
| Answers only | 0.693 / 0.707 | **0.664 / 0.673** |
| Chat-formatted prompt + answer | 0.848 / 0.851 | 0.829 / 0.828 |

Holding out whole texts costs 0.02–0.03. Removing the chat template costs 0.17: every chat-formatted
text contains the same system prompt and template tokens, both models encode them almost identically,
and they lift the average. The number that describes content is 0.66.

**CKA.** With centred $X$ and $Y$,

$$\text{CKA}(X, Y) = \frac{\lVert X^\top Y \rVert_F^2}{\lVert X^\top X \rVert_F \, \lVert Y^\top Y \rVert_F}$$

For single columns this is $(\sum xy)^2 / (\sum x^2 \sum y^2)$, the squared correlation. For
$x = (1, 2, 3)$ and $y = (2, 4, 7)$, centred: $\sum xy = 5$, $\sum x^2 = 2$, $\sum y^2 = 12.67$, CKA
$= 25 / 25.33 = 0.987$. In the matrix case entry $(i, j)$ of $X^\top Y$ measures how coordinate $i$ of
one model co-varies with coordinate $j$ of the other, and CKA sums the squares over all pairs. It is
unchanged by rotating or uniformly scaling either side, so layers of different widths can be compared.

**Layer correspondence.** CKA on 5,000 tokens for all 23 × 27 layer pairs of Qwen-0.5B and Qwen-1.5B
gives, for each $S$ layer, the best $L$ layer: 0→0, 1→2, 2→3, 3→6, 4→7, 5→7, 6→7, 7→12, 8→12, 9→13,
10→13, 11→16, 12→17, 13→15, 14→17, 15→18, 16→19, 17→20, 18→21, 19→21, 20→21, 21→25, 22→25. Peak CKA is
0.92–0.94 for layers 0–15 and falls to 0.81 at layer 22: the models agree most in early and middle
layers.

**Pairing rule.** Choosing the $L$ layer by held-out $R^2$ instead of CKA picks different layers but the
same quality (SmolLM2-360M from Qwen-1.5B, text-level holdout):

| SmolLM2-360M layer | CKA pairing | $R^2$ pairing |
|---|---|---|
| 10 | L2, 0.663 | L5, 0.655 |
| 15 | L6, 0.680 | L6, 0.680 |
| 20 | L17, 0.672 | L12, 0.670 |

</div>

## 4. The mapping function

<div class="wm-tech" markdown="1">
We first establish how well the map predicts one model's states from another's, and then ask how much of
that is explained by the two models receiving the same token. The remaining subsections test the
map's form, and whether it holds across model families and along chains of models.
</div>

### 4.1 Held-out fit

<div class="wm-tech" markdown="1">
Predicting $S$'s mid-layer state from $L$ gives held-out R² of 0.64–0.67 for Qwen-0.5B and 0.66–0.73 for
SmolLM2-135M. The reverse direction is lower: 0.60 to 0.63 for Qwen-0.5B and 0.54 to 0.57 for SmolLM2-135M, depending on the
token sample. A map fitted on shuffled pairs scores −0.15.
<mark class="hl">The map works across families</mark>: SmolLM2-360M from Qwen-1.5B reaches 0.66–0.68.
It does not change with a larger $L$: from Qwen-3B, Qwen-0.5B is predicted with 0.62–0.65 and Qwen-1.5B with 0.63–0.64.

The reverse direction scores lower because $L$ is wider, not because $S$ is contained in $L$. When both
models are reduced to the same number of dimensions, the two directions score the same (Figure 5).
</div>

<figure class="wm">
<div class="wm-legend"><span><i style="background:var(--wm-blue)"></i>Qwen-1.5B and Qwen-0.5B</span><span><i style="background:var(--wm-orange)"></i>Qwen-3B and Qwen-0.5B</span><span><i style="background:var(--wm-green)"></i>Qwen-3B and Qwen-1.5B</span><span>solid: earlier layer, dashed: later layer</span></div>
<div id="wm-width"></div>
<figcaption><b>Figure 5.</b> The gap between the two map directions, $R^2$ of $L \to S$ minus $R^2$ of $S \to L$, when both models are reduced to their top $k$ principal components. Up to 512 dimensions the gap is within 0.01 of zero for every pair. It appears at 896 and is largest at full width, where the two models have different widths. Hover for the two scores. <span class="small-note">scripts/asym_control.py.</span></figcaption>
</figure>

<div class="wm-detail" markdown="1">
**Full numbers** (answer texts, text-level holdout, 6,193 tokens of which 1,302 are held out):

| Pair | $R^2$ $L \to S$ | $R^2$ $S \to L$ | Shuffled pairs | $S$ layer $\ell - 1 \to \ell$ |
|---|---|---|---|---|
| Qwen-0.5B L10 ↔ Qwen-1.5B L13 | 0.664 | 0.62 | −0.15 | 0.86–0.91 |
| Qwen-0.5B L14 ↔ Qwen-1.5B L17 | 0.673 | 0.63 | −0.15 | 0.86–0.91 |
| SmolLM2-360M L15 ↔ Qwen-1.5B L6 | 0.680 | lower by 0.07–0.12 | | |

The shuffled control fits the map on mismatched rows; a negative score shows the map depends on the
token-level pairing. The last column predicts an $S$ layer from $S$'s own previous layer and is a
reference for "very closely related". With a different token subsample the same pair scores
0.64–0.65.

$L \to S$ beats $S \to L$ by 0.04 for the Qwen pair and by 0.07–0.12 for SmolLM2. Predicting a wider
target is harder in any case, and the gap comes from width.

**Width and the gap between directions.** Both sides are reduced to their top $k$ principal components,
fitted on training rows, and the same ridge map is fitted in both directions. Each cell is
$L \to S$ / $S \to L$.

| Pair ($S$ layer) | Full width | $k = 64$ | $k = 256$ | $k = 512$ | $k = 896$ |
|---|---|---|---|---|---|
| 1.5B, 0.5B (9) | 0.652 / 0.597 | 0.805 / 0.802 | 0.722 / 0.721 | 0.691 / 0.679 | 0.668 / 0.635 |
| 1.5B, 0.5B (14) | 0.638 / 0.603 | 0.836 / 0.836 | 0.733 / 0.739 | 0.687 / 0.687 | 0.652 / 0.639 |
| 3B, 0.5B (9) | 0.649 / 0.570 | 0.786 / 0.787 | 0.703 / 0.712 | 0.676 / 0.670 | 0.658 / 0.625 |
| 3B, 0.5B (14) | 0.625 / 0.521 | 0.800 / 0.794 | 0.706 / 0.710 | 0.662 / 0.653 | 0.628 / 0.596 |
| 3B, 1.5B (11) | 0.639 / 0.607 | 0.820 / 0.823 | 0.742 / 0.749 | 0.712 / 0.716 | 0.684 / 0.678 |
| 3B, 1.5B (16) | 0.625 / 0.580 | 0.833 / 0.826 | 0.741 / 0.740 | 0.701 / 0.695 | 0.664 / 0.648 |

Up to 512 dimensions the two directions agree within about 0.01. At 896 a gap of 0.01–0.03 remains,
against 0.03–0.10 at full width. Most of the gap is a width effect, so it is not
evidence for H3.
</div>

### 4.2 Token-identity control

<div class="wm-tech" markdown="1">
Both models see the same token at an aligned position. <mark class="hl">Part of each state is therefore predictable from
that alone, with no shared understanding of context.</mark> To measure this, we refit the map from two
weaker inputs. The first is $L$'s embedding layer alone, which knows which token is present and nothing
else. The second is an untrained copy of $L$, with the same architecture and tokenizer but random
weights, which mixes in neighbouring tokens without having learned anything. Figure 6
shows how the map's $R^2$ divides between these sources.
</div>

<figure class="wm">
<div class="wm-ctrl"><label>Map</label><span class="wm-seg" id="wm-map-seg"></span></div>
<div class="wm-legend"><span><i style="background:var(--wm-grey)"></i>token identity ($L$'s embedding only)</span><span><i style="background:var(--wm-blue)"></i>added by the trained $L$</span><span><i style="background:var(--wm-red)"></i>untrained $L$, best layer</span></div>
<div id="wm-map"></div>
<figcaption><b>Figure 6.</b> Decomposition of the map's held-out R² when predicting a smaller model's layer from a larger model: four layers from Qwen-1.5B and six from Qwen-3B. Grey is what $L$'s input embedding alone explains. Blue is what the trained model adds. The red tick is an untrained copy of $L$. Switch to the rotation map to see the same split under a stricter map. Hover for values. <span class="small-note">scripts/controls_baselines.py, scripts/rotation_vs_ridge.py; about 4,250 tokens per small model, 937 in held-out texts.</span></figcaption>
</figure>

<div class="wm-tech" markdown="1">
With ridge, <mark class="hl">the embedding-only map explains 0.35–0.60 and the trained model adds 0.13–0.29.</mark> $L$'s
embedding is a learned table, so it also encodes which tokens are similar to each other; it is a generous
version of "token identity". The embedding of the untrained copy, which transfers identity and nothing
learned, still explains 0.28–0.50, and no later layer of the untrained copy does better than its embedding.
The rotation map fits less overall (0.51–0.58) but credits the embedding less (0.19–0.39), so its shared
part is slightly larger (0.18–0.37). The embedding-only share of the headline number is 54–82% under
ridge and 34–69% under the rotation map.

The split is the same with Qwen-3B as $L$ (the lower six rows of Figure 6). For each small model the
trained model adds about the same over the embedding from either large model: 0.22–0.29 for Qwen-0.5B and
0.13–0.20 for SmolLM2-135M. <mark class="hl">This part does not grow from 1.5B to 3B.</mark> Over five text-level splits the
standard deviation of every score is 0.01 or less.

Figure 7 shows that the same headline $R^2$ can arise from different mixes of token identity and shared
context. It is an idealised split of a state's variance into three
parts; it is not fitted to data. A perfect linear map explains the first two parts, and an
embedding-only map explains the first.
</div>

<figure class="wm">
<div class="wm-ctrl"><label for="wm-sim-t">token identity</label><input id="wm-sim-t" type="range" min="0" max="0.9" step="0.01" value="0.42"><output id="wm-sim-tv"></output></div>
<div class="wm-ctrl"><label for="wm-sim-c">shared context</label><input id="wm-sim-c" type="range" min="0" max="0.9" step="0.01" value="0.23"><output id="wm-sim-cv"></output></div>
<div class="wm-ctrl"><label>Measured</label><span class="wm-seg" id="wm-sim-seg"></span></div>
<div id="wm-sim"></div>
<div class="wm-read" id="wm-sim-read"></div>
<figcaption><b>Figure 7.</b> An idealised split of a state's variance into token identity, shared context and a private remainder. The sliders set the first two parts and the buttons load the four measured cases. The same headline R² can come from very different mixes.</figcaption>
</figure>

<div class="wm-tech" markdown="1">
The fitting texts could favour either part of the split, so we scored the same maps on text from another
domain: 300 arXiv abstracts (Figure 8).
</div>

<figure class="wm">
<div id="wm-ood"></div>
<figcaption><b>Figure 8.</b> Held-out R² on 300 arXiv abstracts for maps that were fitted on MATH and NQ answers. Blue: the map from the trained large model. Grey: the map from the large model's input embeddings alone. The embedding-only map explains 0.10 or less on the new domain. The map from the trained model keeps 0.36–0.38. Hover for values. <span class="small-note">scripts/robustness.py</span></figcaption>
</figure>

<div class="wm-tech" markdown="1">
On the new domain the embedding-only map explains 0.10 or less, and the map from the trained model
explains 0.36–0.38. The part that $L$ computes is 0.28–0.38 there, <mark class="hl">at least as large as on the fitting
texts, so it is not tied to those texts.</mark> The embedding-only map depends on which tokens it saw during
fitting, so part of its drop is a change of vocabulary.
</div>

<div class="wm-detail" markdown="1">
**Protocol.** Same texts and positions as §4.1; about 4,250 inlier tokens per small model, of which 937
are in held-out texts. For every condition the best $L$ layer and $\lambda$ are chosen on an inner split
of the training texts, so the weaker inputs get the same tuning as the real map. The untrained copy uses
the same architecture and tokenizer with random initial weights (seed 0).

**Ridge, held-out $R^2$ predicting the small model's layer:**

| Small model, layer | Trained $L$, best layer | $L$ embedding only | Untrained $L$, best layer | Small model's own embedding | Reverse ($S \to L$) |
|---|---|---|---|---|---|
| Qwen-0.5B, 9 | 0.651 (L10) | 0.419 | 0.344 | 0.402 | 0.606 |
| Qwen-0.5B, 14 | 0.641 (L19) | 0.346 | 0.278 | 0.334 | 0.603 |
| SmolLM2-135M, 12 | 0.727 (L4) | 0.594 | 0.488 | 0.582 | 0.566 |
| SmolLM2-135M, 17 | 0.664 (L8) | 0.489 | 0.401 | 0.468 | 0.544 |

For the untrained copy the best layer is always its embedding layer: random blocks add nothing. The
small model's own embedding predicts its mid layer about as well as $L$'s embedding does, which confirms
that this part is token identity and not something specific to $L$.

**Rotation + scale on the same data:**

| Small model, layer | Trained $L$ | $L$ embedding only | Untrained $L$ | Shared part (trained − embedding) |
|---|---|---|---|---|
| Qwen-0.5B, 9 | 0.554 | 0.253 | 0.164 | 0.301 |
| Qwen-0.5B, 14 | 0.557 | 0.190 | 0.114 | 0.367 |
| SmolLM2-135M, 12 | 0.562 | 0.386 | 0.236 | 0.176 |
| SmolLM2-135M, 17 | 0.527 | 0.303 | 0.184 | 0.224 |

**The three Qwen models.** The same texts and positions for Qwen-0.5B, Qwen-1.5B and Qwen-3B. The $L$ layer is
chosen on an inner split, and the $S$ layers are at 40% and 60% depth. The part $L$ computes is the
trained score minus the embedding-only score.

| $L \to S$ ($S$ layer) | Trained $L$ | $L$'s input embeddings | Part $L$ computes | Rotation map |
|---|---|---|---|---|
| 1.5B → 0.5B (9) | 0.652 | 0.419 | 0.233 | 0.554 |
| 1.5B → 0.5B (14) | 0.638 | 0.347 | 0.291 | 0.555 |
| 3B → 0.5B (9) | 0.649 | 0.426 | 0.222 | 0.547 |
| 3B → 0.5B (14) | 0.625 | 0.351 | 0.274 | 0.523 |
| 3B → 1.5B (11) | 0.639 | 0.393 | 0.246 | 0.531 |
| 3B → 1.5B (16) | 0.625 | 0.350 | 0.275 | 0.508 |

SmolLM2-135M from Qwen-3B, as trained $L$ / $L$'s embeddings / untrained $L$: 0.744 / 0.603 / 0.501 at layer
12 and 0.692 / 0.495 / 0.409 at layer 17 under ridge; 0.580 / 0.389 / 0.244 and 0.539 / 0.306 / 0.191 under
the rotation map.

**Text from another domain.** Maps fitted on the answer texts, scored on 300 arXiv abstracts. The last column
is a map fitted on 300 other abstracts and scored on the same test abstracts.

| $L \to S$ ($S$ layer) | Trained $L$, answer texts | Trained $L$, arXiv | Embeddings, arXiv | Part $L$ computes, arXiv | Map fitted on arXiv |
|---|---|---|---|---|---|
| 3B → 0.5B (9) | 0.649 | 0.378 | 0.099 | 0.279 | 0.629 |
| 1.5B → 0.5B (9) | 0.652 | 0.379 | 0.099 | 0.280 | 0.653 |
| 3B → 0.5B (14) | 0.625 | 0.362 | −0.005 | 0.367 | 0.681 |
| 1.5B → 0.5B (14) | 0.638 | 0.380 | −0.004 | 0.384 | 0.701 |

**Caveat.** The embedding-only baseline is a lower bound on what token identity explains. A mid-layer
state also encodes which tokens came before, and a model with no understanding could still mix
neighbouring token identities. The share that reflects shared processing of context could therefore be
smaller than the blue segment.
</div>

### 4.3 Nonlinear maps, coordinate subsets, neurons and embedding tables

<div class="wm-tech" markdown="1">
**A nonlinear map does not help at this data size.** Adding 4,096 random Fourier features to the input lowers held-out R² from 0.638
to 0.605.

**A subset of $L$'s coordinates predicts $S$ as well as all of them.** Keeping 896 of $L$'s 1,536 coordinates, chosen by importance in the
fitted map, predicts $S$ as well as all of them (0.641 vs 0.638). A random 896 give 0.577. Rotating to
the top 896 principal components first does slightly worse (0.626). This is coordinate selection on
activations, not pruning: Qwen-0.5B was not produced by slicing Qwen-1.5B as SliceGPT <span class="cite" data-ref="Ashkboos, S., et al. (2024). SliceGPT: Compress Large Language Models by Deleting Rows and Columns. ICLR 2024. arXiv:2401.15024."><a href="#ref-slicegpt">[10]</a></span> would.
It does suggest that individual residual coordinates are not interchangeable, consistent with a few
coordinates transferring outsized values <span class="cite" data-ref="Sun, M., et al. (2024). Massive Activations in Large Language Models. COLM 2024. arXiv:2402.17762."><a href="#ref-massive">[13]</a></span>.

**A weights-only map is weak.** Fitting a map between the two models' embedding tables, with no forward
passes, gives R² 0.31 (Qwen → Qwen) and 0.42 (Qwen → SmolLM2-360M, shared token strings).
</div>

<div class="wm-detail" markdown="1">
**Linear versus nonlinear** (ridge, with and without 4,096 random Fourier features approximating a
Gaussian kernel; bandwidth swept over 0.5, 1 and 2 times the median distance):

| Pair | Linear | Linear + RFF, best | Gain |
|---|---|---|---|
| S10 ← L13 | 0.638 | 0.605 | −0.033 |
| S14 ← L17 | 0.650 | 0.620 | −0.030 |

The extra features overfit at this data size. With far more tokens a nonlinear map could still do
better. At this scale the unexplained third is not structure a richer map recovers.

**Subsets of $L$'s coordinates** (S10 ← L13 / S14 ← L17). Axis selection keeps the $k$ coordinates with
the largest weight in the full map, computed on training data:

| $k$ of 1536 | Axis selection | Top-$k$ principal components | Random axes | All 1536 |
|---|---|---|---|---|
| 896 | 0.641 / 0.650 | 0.626 / 0.641 | 0.577 / 0.588 | 0.638 / 0.650 |
| 448 | 0.620 / 0.625 | 0.584 / 0.607 | | |
| 224 | 0.557 / 0.563 | 0.530 / 0.560 | | |

896 of $L$'s 1,536 coordinates match the full map, and 448 keep 96–97% of its quality. The principal-component baseline is
unsupervised while selection uses the target, so the safe statement is that selection reaches the
optimum, not that axes beat rotations.

**Embedding tables** (one row per token, 80/20 split over tokens):

| Pair | Rows | $R^2$ $L \to S$ | $R^2$ $S \to L$ | Shuffled |
|---|---|---|---|---|
| Qwen-1.5B → Qwen-0.5B (same vocabulary) | 40,000 | 0.31 | 0.21 | −0.04 |
| Qwen-1.5B → SmolLM2-360M (shared token strings) | 39,237 | 0.42 | 0.30 | −0.04 |

The models agree about half as well in their raw input tables as after computation.
</div>

<div class="wm-tech" markdown="1">
**Individual neurons do not line up, and subspaces do.** We compared units of Qwen-1.5B at about 60% depth
with the units of a smaller model, on 2,309 aligned tokens. "Best single" is the held-out correlation of
each $L$ unit with its best partner unit in $S$. "All units" is a ridge fit from every $S$ unit.

| $S$, unit type | Median best single $\lvert r \rvert$ | $L$ units with a mutual partner at $r > 0.5$ | Median $R^2$, best single | Median $R^2$, all units | Ratio |
|---|---|---|---|---|---|
| Qwen-0.5B, MLP neurons | 0.137 | 0.3% | 0.020 | 0.137 | 6.8 |
| Qwen-0.5B, residual | 0.180 | 1.4% | 0.032 | 0.283 | 8.8 |
| SmolLM2-135M, MLP neurons | 0.118 | 0.2% | 0.014 | 0.101 | 7.1 |
| SmolLM2-135M, residual | 0.159 | 0.6% | 0.025 | 0.182 | 7.3 |
| Untrained Qwen-0.5B, MLP neurons | 0.039 | 0% | 0.001 | below 0 | |

All of $S$'s units together predict a unit of $L$ about 7 to 9 times better than its best single partner
does (Figure 9), and under 1.5% of units have a mutual partner with correlation above 0.5. <mark class="hl">The shared information is
in subspaces and not in matched neurons.</mark> The dense fit has 2,309 tokens for up to 4,864 inputs, so its
scores are underestimates.
</div>

<figure class="wm">
<div class="wm-legend"><span><i style="background:var(--wm-grey)"></i>best single partner unit in $S$</span><span><i style="background:var(--wm-blue)"></i>all units of $S$ together</span></div>
<div id="wm-neuron"></div>
<figcaption><b>Figure 9.</b> Median held-out $R^2$ for predicting one unit of Qwen-1.5B from a smaller model. Grey: from the single best-matching unit. Blue: from a ridge fit over all units. The fit over all units is 7 to 9 times higher for MLP neurons and for residual coordinates, in both small models. <span class="small-note">scripts/neuron_match.py; 2,309 aligned tokens.</span></figcaption>
</figure>

### 4.4 Model capability and composed maps

<div class="wm-tech" markdown="1">
To see whether the map's quality depends on the small model, we fitted it for five small models from four
families, each mapped into Qwen-1.5B and into Qwen-3B, and compared the fit with each model's capability
(Figure 10). For Qwen-3B, Qwen-1.5B is a sixth small model. In both cases <mark class="hl">a more capable model predicts the
large model better.</mark>
</div>

<figure class="wm">
<div class="wm-ctrl"><label>Large model</label><span class="wm-seg" id="wm-atlas-seg"></span></div>
<div id="wm-atlas"></div>
<figcaption><b>Figure 10.</b> Small models from four families mapped into a large model: five into Qwen-1.5B and six into Qwen-3B. More capable models (lower bits per byte on the same text, left) predict $L$ better. Into Qwen-1.5B, Spearman ρ = 0.9 with five points; the exact two-sided permutation p is 0.083. Into Qwen-3B, ρ = 0.94 with six points; p is 0.017. Hover for values. <span class="small-note">scripts/atlas_recursion.py; single run.</span></figcaption>
</figure>

<div class="wm-tech" markdown="1">
For the chain Qwen-3B → Qwen-1.5B → Qwen-0.5B → SmolLM2-360M → SmolLM2-135M we compose the step maps by
matrix product and compare with a map fitted directly (Figure 11).
</div>

<figure class="wm">
<div class="wm-ctrl"><label>Measure</label><span class="wm-seg" id="wm-chain-seg"></span></div>
<div id="wm-chain"></div>
<figcaption><b>Figure 11.</b> Direct maps compared with composed step maps. <b>Prediction:</b> composed maps keep 94% or more of the direct map's R², over up to four steps. The grey bars show the product of the step scores for scale. It is not a prediction of the composed score. <b>Behaviour:</b> in the fact-swap test of §5.4, the composed map keeps only 53% (ridge) or 78% (rotation) of the direct map's transfers. Bars show Wilson 95% intervals, n = 86. <span class="small-note">scripts/atlas_recursion.py (one seed); scripts/fact_swap.py.</span></figcaption>
</figure>

<div class="wm-tech" markdown="1">
<mark class="hl">The four-step chain from Qwen-3B to SmolLM2-135M keeps 94% of the direct fit</mark>, and every shorter chain keeps
95% or more.

A chain could keep its score by passing token identity alone. To test this we replaced the middle model
of 3B → 1.5B → 0.5B, at the layers of §4.2 (direct fit 0.649 and 0.625).

| Middle of the chain | Composed, $S$ layer 9 (share of direct) | Composed, $S$ layer 14 (share of direct) |
|---|---|---|
| Trained Qwen-1.5B | 0.578 (0.89) | 0.560 (0.90) |
| Qwen-1.5B's input embeddings | 0.431 (0.66) | 0.370 (0.59) |
| Untrained Qwen-1.5B | 0.270 (0.42) | 0.268 (0.43) |

A middle model that carries only token identity keeps 59–66% of the direct fit, and the trained middle
model keeps 89–90%. <mark class="hl">The chain passes what the models computed and not only the token.</mark> At these layers
the two-step chain keeps less than at the 45%-depth layers of Figure 11.
</div>

<div class="wm-detail" markdown="1">
**Atlas.** Each small model is mapped to Qwen-1.5B and to Qwen-3B at 40% and 60% depth with CKA pairing.
Capability is bits per byte on the fitting texts, which does not depend on the tokenizer.

| Small model | Parameters | Bits per byte | $R^2$ small → 1.5B | $R^2$ 1.5B → small | $R^2$ small → 3B | $R^2$ 3B → small |
|---|---|---|---|---|---|---|
| Qwen2.5-1.5B-Instruct | 1,544M | 0.171 | | | 0.596 | 0.629 |
| Qwen2.5-0.5B-Instruct | 494M | 0.222 | 0.605 | 0.645 | 0.553 | 0.627 |
| SmolLM2-360M | 362M | 0.466 | 0.567 | 0.676 | 0.540 | 0.681 |
| Gemma-3-270M | 268M | 0.551 | 0.510 | 0.632 | 0.480 | 0.642 |
| SmolLM2-135M | 135M | 0.588 | 0.544 | 0.705 | 0.531 | 0.723 |
| Pythia-160M | 162M | 1.012 | 0.451 | 0.455 | 0.476 | 0.500 |

Only the small → large direction tracks capability. Large → small is highest for the weakest SmolLM2, whose
states are the easiest to predict. The fitting texts were generated by Qwen-1.5B, which favours that model
on bits per byte: it scores lower than Qwen-3B (0.171 against 0.194).

**The p-value by counting.** Ranking by capability and by $R^2$ gives the same order except that
Gemma-3-270M and SmolLM2-135M swap, so $\sum d^2 = 2$ and $\rho = 1 - 6 \cdot 2 / (5 \cdot 24) = 0.9$. Of
the $5! = 120$ orderings, one has $\rho = 1$ and four have $\rho = 0.9$, so the one-sided p is
$5/120 = 0.042$ and the two-sided p is 0.083. Into Qwen-3B the six models show the same single swap, so
$\rho = 1 - 6 \cdot 2 / (6 \cdot 35) = 0.943$. Of the $6! = 720$ orderings, one has $\rho = 1$ and five have
$\rho = 0.943$, so the one-sided p is $6/720 = 0.008$ and the two-sided p is 0.017.

**Chain.** Layers at about 45% depth (16, 12, 10, 14, 13), tokens aligned across both tokenizers, 3,300
training and 936 test tokens.

| Step | $R^2$ | | End to end | Steps | Direct | Composed | Ratio | Product of steps |
|---|---|---|---|---|---|---|---|---|
| 3B → 1.5B | 0.635 | | 3B → 0.5B | 2 | 0.631 | 0.634 | 1.005 | 0.41 |
| 1.5B → 0.5B | 0.645 | | 1.5B → 360M | 2 | 0.653 | 0.637 | 0.975 | 0.42 |
| 0.5B → 360M | 0.647 | | 0.5B → 135M | 2 | 0.657 | 0.649 | 0.988 | 0.47 |
| 360M → 135M | 0.730 | | 3B → 360M | 3 | 0.650 | 0.623 | 0.959 | 0.26 |
| | | | 1.5B → 135M | 3 | 0.659 | 0.629 | 0.955 | 0.30 |
| | | | 3B → 135M | 4 | 0.657 | 0.615 | 0.936 | 0.19 |

Composition of linear maps is a matrix product, $x W_{12} W_{23}$. The product of the step scores is listed for scale. It is not what independent errors would predict for a
composed linear map, so we draw no conclusion from the gap.

**Composition in behaviour.** In the fact swap (§5.4) from Qwen-1.5B to SmolLM2-135M, the direct ridge map transfers 22.1% of 86 facts and the composed three-step map 11.6% (19 against 10 facts,
p ≈ 0.07); for the rotation map 20.9% and 16.3% (18 against 14, p ≈ 0.43). Neither difference is significant
at this sample size. A map can keep nearly all of the variance and still lose the specific directions a downstream
computation reads. 
</div>

## 5. Transferring ability, behaviour and facts

<div class="wm-tech" markdown="1">
This section uses the map to transfer task ability, a single behaviour and individual facts, from the broadest
object to the narrowest. Between the first two, §5.2 compares which problems each model solves.
</div>

### 5.1 Steering towards the large model's solved problems

<div class="wm-tech" markdown="1">
Qwen-1.5B solves 38.7% of 150 held-out MATH problems and Qwen-0.5B 20.7%. Of the problems only $L$
solves, 62% are **blocked** ($S$ solves them in at least one of eight sampled attempts) and the rest are
**absent** ($S$ never does).

We computed a direction in $L$ for "solved minus failed": the mean answer-token state on $L$'s correct
answers minus that on $S$'s wrong answers to the same problems. We mapped it into $S$ and steered $S$ with
it during generation. We also tried writing $L$'s mapped states directly into $S$.
</div>

| Edit applied to Qwen-0.5B | MATH (n = 110) | Change [95% CI] | NQ (n = 300) |
|---|---|---|---|
| None | 25.5% | | 11.0% |
| $L$'s direction, mapped | 24.5% | −0.9 [−7.3, +5.5] | 7.3% |
| $L$'s states, mapped and written in | 25.5% | 0.0 [−6.4, +6.4] | 9.7% |
| $S$'s own direction | 11.8% | −13.6 [−21.8, −5.5] | 7.7% |
| $L$ itself | 38.2% | +12.7 | 12.3% |

<div class="wm-tech" markdown="1">
<mark class="hl">Nothing improved.</mark> Of the 12 absent MATH problems, 9 fall in the evaluation set, and no edit solved any of
them. With 9 problems this test has little power: zero successes is compatible with a true rate of up to
about 30%.
$L$'s mapped direction has cosine 0.85 with $S$'s own. The map was fitted on texts that include the positive examples, so this cosine is not evidence of a shared direction (§5.3).
</div>

<div class="wm-detail" markdown="1">
**Partition of problems** (greedy):

| Split | n | $S$ correct | $L$ correct | Both | $L$ only | $S$ only | Neither |
|---|---|---|---|---|---|---|---|
| MATH train | 120 | 29.2% | 40.8% | 28 | 21 | 7 | 64 |
| MATH-500 test | 150 | 20.7% | 38.7% | 26 | 32 | 5 | 87 |
| NQ train | 400 | 5.2% | 10.0% | 15 | 25 | 6 | 354 |
| NQ test | 400 | 10.0% | 12.0% | 25 | 23 | 15 | 337 |

Absolute MATH accuracy is below published figures because of the 512-token cap. The cap is the same in
every condition. Qwen-0.5B does not loop on these prompts; its failures are truncations and wrong
answers.

**Blocked versus absent.** For each test problem only $L$ solves, $S$ is sampled eight times:

| Task | $L$ only | Blocked (at least 1 of 8) | Absent | Blocked share |
|---|---|---|---|---|
| MATH-500 | 32 | 20 | 12 | 62.5% |
| NQ-Open | 23 | 13 | 10 | 56.5% |

The NQ figure is an upper bound, because a short answer can be hit by chance in eight samples.

**Directions.** From the training problems only $L$ solves (21 MATH, 25 NQ) we form a positive text
(prompt plus $L$'s correct answer) and a negative text (prompt plus $S$'s wrong answer), average states
over the answer tokens and then over problems, and subtract. $u_S$ encodes the texts with $S$;
$u_{L \to S}$ encodes the same texts with $L$ and maps the difference. Because the texts are identical,
any advantage of $u_{L \to S}$ must come from $L$'s representation. Cosine between the two: 0.85 (MATH)
and 0.73–0.75 (NQ). At layer 10, $\lVert u_S \rVert$ is 0.55 (MATH) against a median state norm of about
15.

**Edits.** All are applied at one block's output in $S$. Here $\alpha$ is the steering strength, $\hat{u} = u / \lVert u \rVert$,
and $\beta$ is a mixing weight:

| Condition | Edit |
|---|---|
| $S$'s own direction | add $\alpha \lVert u_S \rVert \hat{u}_S$ at every position |
| $L$'s direction, mapped | add $\alpha \lVert u_S \rVert \hat{u}_{L \to S}$, the same norm |
| Random | a random direction of the same norm |
| States written in | $h \leftarrow (1 - \beta) h + \beta\,\text{Map}(h_L)$ at prompt positions; needs $L$ at inference |

Grid: layer in {10, 14}, $\alpha$ in {1, 2, 4}, $\beta$ in {0.5, 1}. Settings are chosen on a tuning slice of
the test split (40 MATH, 100 NQ problems) and reported on the remainder (110 and 300). Intervals are a
paired bootstrap over problems, 5,000 resamples.

**Held-out results, all conditions:**

| Condition | MATH | Change [95% CI] | NQ | Change [95% CI] |
|---|---|---|---|---|
| None | 25.5% | | 11.0% | |
| $L$'s direction, mapped | 24.5% | −0.9 [−7.3, +5.5] | 7.3% | −3.7 [−6.0, −1.3] |
| States written in | 25.5% | 0.0 [−6.4, +6.4] | 9.7% | −1.3 [−4.0, +1.3] |
| $S$'s own direction | 11.8% | −13.6 [−21.8, −5.5] | 7.7% | −3.3 [−6.0, −1.0] |
| Random direction | 21.8% | −3.6 [−10.9, +3.6] | 9.7% | −1.3 [−4.0, +1.3] |
| $L$ itself | 38.2% | +12.7 [+4.5, +20.9] | 12.3% | +1.3 [−2.3, +5.0] |

**By subgroup** (MATH, held-out):

| Group | n | None | $L$ mapped | Written in | $S$ own | Random |
|---|---|---|---|---|---|---|
| Blocked | 13 | 30.8% | 30.8% | 23.1% | 15.4% | 23.1% |
| Absent | 9 | 0% | 0% | 0% | 0% | 0% |
| $S$ already correct | 23 | 91.3% | 87.0% | 87.0% | 43.5% | 69.6% |

$S$'s own direction does more damage than $L$'s mapped one, but the two were selected at different
strengths (4 and 2), so this reflects strength more than direction. Writing $L$'s mapped states over $S$'s prompt states at the selected setting (layer 14, $\beta = 0.5$) leaves
$S$ solving problems at its usual rate. The mapped states are usable by $S$'s later layers, and they add
nothing.

A grid at larger strengths, 25–50% of the state norm or 7 to 14 times $\lVert u_S \rVert$, collapsed
MATH accuracy to 2.5–5% and is not used.
</div>

<div class="wm-tech" markdown="1">
**A larger donor does not change the result.** With Qwen-3B as $L$, the map was rebuilt and $S$ was steered
in the same way, on MATH and on Natural Questions. Each cell is the change in accuracy against the unedited
$S$, in points, with a 95% interval. Figure 12 plots them.

| Condition | MATH, 110 problems | NQ, 300 questions |
|---|---|---|
| $L \to S$ direction | −2.7 [−9.1, +3.6] | −3.0 [−5.7, −0.3] |
| Random direction | −0.9 [−7.3, +4.5] | −1.3 [−3.3, +0.7] |
| Transplanted state, half weight | −5.5 [−11.8, 0.0] | −1.0 [−3.7, +1.7] |
| Qwen2.5-3B itself | +16.4 [7.3, 26.4] | +6.7 [2.7, 10.7] |

<mark class="hl">No edit raises accuracy, and the NQ direction lowers it.</mark> We also let the two models decode together, with
3B's mapped state blended into $S$ at every step. On 27 MATH problems that 3B solves and $S$ fails in a
plain greedy run, $S$'s own decoding loop solves 37.0%. No blend weight raised that (25.9–29.6%), and full
replacement reduced it to 3.7%. H4 fails with a 3B donor as it did
with a 1.5B donor.
</div>

<figure class="wm">
<div class="wm-ctrl"><label>Task</label><span class="wm-seg" id="wm-donor-seg"></span></div>
<div id="wm-donor"></div>
<figcaption><b>Figure 12.</b> Change in the accuracy of Qwen-0.5B, in points, with Qwen-3B as the donor. Each point is one condition with its 95% interval, and the vertical line is no change. No edit is above zero. The last row is Qwen-3B answering by itself, which shows the room there was to gain. <span class="small-note">scripts/exp1_qwen_0.5b_1.5b/q3b_quick.py, q3b_nq.py; 110 MATH problems and 300 NQ questions.</span></figcaption>
</figure>

### 5.2 Solved-problem overlap across model sizes

<div class="wm-tech" markdown="1">
The ability result is easier to read next to a simpler measurement: which held-out problems each model
answers correctly. We scored a tiny, a small and a large model on the same MATH and Natural Questions
prompts and compared the sets of solved problems, and did the same for the three Qwen models (Figure 13).
</div>

<figure class="wm">
<div class="wm-ctrl"><label>Task</label><span class="wm-seg" id="wm-venn-seg"></span></div>
<div id="wm-venn"></div>
<figcaption><b>Figure 13.</b> Held-out problems each model answers correctly (greedy, one attempt). The first two panels compare a tiny, a small and a large model; the last two compare Qwen-0.5B, Qwen-1.5B and Qwen-3B, with the strict grader on MATH. Circle areas and pairwise overlaps are to scale; the three-way region is approximate. On MATH, four of tiny's five problems are solved by all three models, and large covers 28 of small's 34. On Natural Questions large covers 25 of small's 40, and each model also answers questions the others miss. MATH uses a lenient grader for all three models (boxed answer, else the last number), because the tiny model never writes <code>\boxed{}</code>; strict grading gives small 31 and large 58. Tiny is SmolLM2-135M-Instruct. <span class="small-note">scripts/tiny_venn.py.</span></figcaption>
</figure>

<div class="wm-tech" markdown="1">
On MATH the large model solves 28 of the 34 problems the small model solves (82%), and four of the tiny
model's five. On Natural Questions it answers 25 of the small model's 40 (62%), and each model also
answers questions the others miss. Both overlaps are well above the large model's overall accuracy on the
task, 42% on MATH and 12% on Natural Questions, so on both tasks the models largely succeed on the same
items. The overlap is closer to complete on MATH. With five tiny-model problems and substring grading on
Natural Questions, the data do not establish a difference in kind between reasoning and recall. For §5.1
the relevant point is narrower: <mark class="hl">most of what the small model solves, the large model solves too</mark>, so the
useful direction of transfer is from large to small.

The same holds one size up (the last two panels of Figure 13). With the strict grader, Qwen-0.5B, Qwen-1.5B
and Qwen-3B solve 31, 58 and 66 of the 150 MATH problems. Qwen-3B solves 24 of Qwen-0.5B's 31 and 47 of
Qwen-1.5B's 58. On Natural Questions it answers 30 of Qwen-0.5B's 40 and 32 of Qwen-1.5B's 48.
</div>

<div class="wm-detail" markdown="1">
**Protocol.** The tiny model answers the same 150 MATH and 400 NQ test prompts with the same system
prompts, token budgets and greedy decoding. It never writes `\boxed{}`, so the strict grader gives it 0%
for format alone. The lenient grader takes the boxed answer if present and otherwise the last number in
the output, and is applied to all three models.

| | Tiny | Small | Large |
|---|---|---|---|
| MATH, strict | 0 | 31 | 58 |
| MATH, lenient | 5 | 34 | 63 |
| NQ | 34 | 40 | 48 |

| Region | MATH, lenient | NQ |
|---|---|---|
| All three | 4 | 13 |
| Small and large only | 24 | 12 |
| Tiny and small only | 0 | 6 |
| Tiny and large only | 0 | 5 |
| Tiny only | 1 | 10 |
| Small only | 6 | 9 |
| Large only | 35 | 18 |
| None | 80 | 327 |

**The three Qwen models** (strict grader on MATH):

| Region | MATH | NQ |
|---|---|---|
| All three | 21 | 23 |
| 1.5B and 3B only | 26 | 9 |
| 0.5B and 1.5B only | 5 | 2 |
| 0.5B and 3B only | 3 | 7 |
| 0.5B only | 2 | 8 |
| 1.5B only | 6 | 14 |
| 3B only | 16 | 28 |
| None | 71 | 309 |

**Caveats.** The one tiny-only MATH problem has a small-integer answer and may be a lucky last number.
NQ grading is a substring match on short answers, so some single-model hits are chance. With those
allowances, 80% of tiny's MATH problems and 38% of its NQ facts are solved by every model; the first
figure rests on five problems.
</div>

### 5.3 Transferring a loop direction

<div class="wm-tech" markdown="1">
Here $S$ is SmolLM2-135M and $L$ is Qwen-1.5B. $S$ falls into repetition loops on 21% of held-out GSM8K
prompts. $L$ loops on none of them. We built the loop direction
$u = \text{mean}(h \mid \text{looping}) - \text{mean}(h \mid \text{productive})$ twice, from $S$'s own
states and from $L$'s states mapped into $S$, and steered $S$ against each at layer 18:
$h \leftarrow h - \alpha \lVert u_S \rVert \hat{u}$, where $u_S$ is $S$'s own loop direction, $\hat{u} = u / \lVert u \rVert$ and $\alpha$ is the strength.

<mark class="hl">How the map is fitted decides the result.</mark> Consider a map fitted on
$S$'s own outputs, the same texts that define the two groups. A map fitted to reproduce $S$'s states on
those texts returns group differences close to $S$'s own by construction. The mapped direction has cosine
0.985 with $S$'s own. Random relabellings of the same texts, with the same group sizes, reach 0.92 on
average. We therefore compare three maps: that same-text map, a map fitted on unrelated text, and a map
that reads only $L$'s input embeddings. Figure 14 shows the loop rate for each direction.
</div>

<figure class="wm">
<div id="wm-loops"></div>
<figcaption><b>Figure 14.</b> Loop rate on 200 held-out GSM8K prompts after steering $S$ against each direction at layer 18 with strength 2, with Wilson 95% intervals. $S$'s own direction removes most loops. $L$'s direction does so only through the map fitted on the looping texts; through a map fitted on unrelated text the loop rate is not distinguishable from no edit (z = 0.63, p = 0.53). A direction built from $L$'s input embeddings alone and a random direction do not help. Accuracy stays between 1% and 3% in every condition. <span class="small-note">scripts/loop_controls.py.</span></figcaption>
</figure>

<div class="wm-tech" markdown="1">
Through the independent map, the cosine with $S$'s own direction is 0.82. Random relabellings give 0.70 on
average, with a range of 0.51 to 0.85, so this is not evidence of loop-specific content. Steering with the
mapped direction does not work. The
loop rate is 18.5% against 21% unedited, and no other strength does better. <mark class="hl">The large model's loop
direction therefore does not transfer as a working steering vector</mark>, and the reduction to 11% through the
same-text map is produced by the choice of fitting texts.

Steering is fragile even inside $S$. Its own direction cuts loops to 5% at strength 2, has no effect at
strength 1, and breaks the output at strengths 3 and 4 (Figure 15). At strength 2 its coherence cost is already above
the limit applied to weight edits in §6.4.
</div>

<figure class="wm">
<div class="wm-legend"><span><i style="background:var(--wm-blue)"></i>$S$'s own direction</span><span><i style="background:var(--wm-green)"></i>$L$'s direction, independent map</span><span>hollow point: early NLL above the limit of 1.65</span></div>
<div id="wm-strength"></div>
<figcaption><b>Figure 15.</b> Loop rate on 200 held-out GSM8K prompts against steering strength, with Wilson 95% intervals. The dashed line is no edit. $S$'s own direction removes loops at strength 2 only, and that point is already above the coherence limit. $L$'s direction through the independent map stays near the unedited rate at strengths 1 and 2. At strengths 3 and 4 both directions break the output. Hover for early NLL. <span class="small-note">scripts/loop_controls.py.</span></figcaption>
</figure>

<div class="wm-detail" markdown="1">
**Protocol.** SmolLM2-135M answers 400 GSM8K training prompts greedily, with 256 new tokens. A detector
slides 16-token windows over the output and marks it as looping if a suffix of at least 64 tokens is at
least 80% repeats. It labels 95 outputs looping and 305 productive. The loop direction is the mean state
over loop regions minus the mean state over productive completions, at block 18 of $S$ and block 10 of
$L$. $S$ is steered on 200 held-out GSM8K test prompts.

**Maps.** Three ridge maps into block 18 of $S$: from block 10 of $L$, fitted on the 400 outputs of $S$
(the same-text map, held-out $R^2$ 0.77); from block 10 of $L$, fitted on 175 unrelated texts, which are
Qwen-1.5B's answers to MATH and NQ prompts ($R^2$ 0.65); and from $L$'s input embeddings, fitted on the
same unrelated texts ($R^2$ 0.47).

**Direction agreement.** Cosine with $S$'s own direction, for the loop direction and for 20 random
relabellings of the same texts:

| Map | Loop direction | Random split, mean (range) |
|---|---|---|
| Same-text, fitted on the looping texts | 0.985 | 0.92 (0.86–0.97) |
| Independent | 0.82 | 0.70 (0.51–0.85) |
| Embedding only, independent | 0.64 | 0.49 (0.22–0.76) |

A random split has cosine 0.04 with the true loop direction on average. The map therefore transfers
arbitrary group differences almost as well as the loop direction, and a high cosine through a map fitted
on the same texts says little about looping.

**Held-out results** (200 prompts, layer 18):

| Direction | Strength | Loop rate [95% CI] | Accuracy | Early NLL |
|---|---|---|---|---|
| None | | 21.0% [15.9, 27.2] | 2.0% | 1.44 |
| $S$'s own | 1 | 23.0% [17.7, 29.3] | 2.0% | 1.43 |
| $S$'s own | 2 | 5.0% [2.7, 9.0] | 2.5% | 1.85 |
| $S$'s own | 3 | 19.0% [14.2, 25.0] | 3.0% | 2.60 |
| $S$'s own | 4 | 58.5% [51.6, 65.1] | 1.0% | 3.07 |
| $L$'s, same-text map | 2 | 11.0% [7.4, 16.1] | 3.0% | 1.70 |
| $L$'s, independent map | 1 | 28.0% [22.2, 34.6] | 2.0% | 1.35 |
| $L$'s, independent map | 2 | 18.5% [13.7, 24.5] | 3.0% | 1.57 |
| $L$'s, independent map | 3 | 31.5% [25.5, 38.2] | 2.0% | 2.25 |
| $L$'s, independent map | 4 | 60.5% [53.6, 67.0] | 0.0% | 2.94 |
| $L$'s input embeddings only, independent map | 2 | 26.5% [20.9, 33.0] | 2.0% | 1.51 |
| Random | 2 | 23.5% [18.2, 29.8] | 1.0% | 1.45 |

Early NLL is the average negative log-likelihood that Qwen-1.5B assigns to the first 48 generated tokens,
a proxy for coherence. Full-text likelihood would reward loops, so only the start is scored. The limit
used in §6.4 is 1.15 times the unedited value, 1.65 here.

A second run of the same comparison gave 6.5% for $S$'s own direction, 10% for the same-text map and 37%
for a different random direction. Generation differs slightly between runs, and a random direction is one
draw.

**The large model.** Qwen-1.5B answered the same 200 prompts. The same detector marked none of its
outputs as looping, and 25% of its answers were correct.

**Statistics.** The Wilson interval for a rate $\hat{p}$ from $n$ trials with $z = 1.96$ is

$$\frac{\hat{p} + z^2/2n}{1 + z^2/n} \;\pm\; \frac{z}{1 + z^2/n}\sqrt{\frac{\hat{p}(1-\hat{p})}{n} + \frac{z^2}{4n^2}}$$

For $\hat{p} = 0.21$ and $n = 200$ the centre is 0.2155 and the half-width 0.0562, giving [0.159, 0.272].
For two rates on $n$ problems each, $z = (p_1 - p_2) / \sqrt{2\bar{p}(1 - \bar{p})/n}$ with $\bar{p}$ their
mean. For 0.21 against 0.185 this gives $z = 0.63$ and $p = 0.53$; for 0.21 against 0.11, $z = 2.73$ and
$p = 0.006$. Every condition uses the same 200 prompts, so a paired test would be sharper; per-prompt
outcomes were not saved.

**Caveats.** One behaviour, one layer. The unrelated texts are fewer and of a different kind than the
looping texts, so the independent map is a weaker map as well as an independent one ($R^2$ 0.65 against
0.77). We did not fit a map on other GSM8K outputs of $S$, which would separate the two.
</div>

### 5.4 Fact transfer by hidden-state swap

<div class="wm-tech" markdown="1">
This is the swap test of Cheng et al. <span class="cite" data-ref="Cheng, V., Liu, J., Yau, M., &amp; Ré, C. (2026). Plato&#x27;s Key. Blog post, Hazy Research, Stanford, 25 Nov 2026."><a href="#ref-platoskey">[11]</a></span> on our models, with CounterFact <span class="cite" data-ref="Meng, K., Bau, D., Andonian, A., &amp; Belinkov, Y. (2022). Locating and Editing Factual Associations in GPT. NeurIPS 2022. arXiv:2202.05262."><a href="#ref-rome">[14]</a></span> prompts. Let A be
a fact that both models answer correctly. The donor's hidden state at the last token of A's subject is
mapped into the recipient and written over the recipient's state at the last subject token of a
different fact B, from the same relation but with a different answer. The swap succeeds if the
recipient then outputs A's answer. The donor is the model the state is taken from, and the recipient is the
model it is written into.

We compare the ridge map and the rotation map against five references. The ceiling is the recipient's
**own state** for A, written into the prompt for B. The main control, **subject tokens only**, is a ridge
map from the mean of the donor's *input embeddings* of the subject's tokens; it knows which tokens spell
the subject and nothing the donor computed. **Last token only** is the same control built from the last
subject token's embedding. A **random rotation** and the recipient's state for an **unrelated fact** give
the chance level. Figure 16 shows the results for each pair of models.
</div>

<figure class="wm">
<div class="wm-ctrl"><label>Donor → recipient</label><span class="wm-seg" id="wm-swap-seg"></span></div>
<div id="wm-swap"></div>
<div class="wm-read" id="wm-swap-read"></div>
<figcaption><b>Figure 16.</b> Share of swaps where the recipient outputs the donor fact's answer, with Wilson 95% intervals. Layers are matched by relative depth and chosen per method on validation facts. Test sets are small (86–198 facts), so differences under about ten points are within noise. <span class="small-note">scripts/fact_swap.py.</span></figcaption>
</figure>

<div class="wm-tech" markdown="1">
<mark class="hl">The ridge map transfers 56–82% as many facts as the recipient's own states</mark>, close to the median of 73% reported
for larger models <span class="cite" data-ref="Cheng, V., Liu, J., Yau, M., &amp; Ré, C. (2026). Plato&#x27;s Key. Blog post, Hazy Research, Stanford, 25 Nov 2026."><a href="#ref-platoskey">[11]</a></span>. <mark class="hl">The subject-tokens control reaches 26–62% of the ceiling</mark>, which is
between a third and nine tenths of what the map achieves. The map is ahead of the control in every pair. By an unpaired test the gap is significant at p ≤ 0.05 in three
of these six pairs (Qwen-1.5B → Qwen-0.5B, Qwen-0.5B → SmolLM2-360M, Qwen-1.5B → Gemma-3-270M), and it is under
four points in two (Qwen-1.5B → SmolLM2-135M and Qwen-0.5B → Qwen-1.5B). A swap at the subject token moves the subject's
identity, and much of that identity is available before either model has done any computation.

Four more pairs use Qwen-3B. Over all ten pairs the ridge map transfers 45–82% of the ceiling. Between 3B and 1.5B it transfers about
twice as many facts as the subject-token control (34.0% against 17.3%, 197 facts), which is the clearest
gap over that control in this report. Transfer is lowest from the smallest model into the largest. The
layer matters: choosing it by CKA or by the $R^2$ of the keys, and not by validation swaps, loses up to 45%
of the transfer (3B → 1.5B: 34.0% to 18.8%).
</div>

<div class="wm-detail" markdown="1">
**Data.** Up to 200 prompts from each of the 34 CounterFact relations, 6,555 in total. A model "knows"
a fact if its greedy next token equals the first token of the true answer. Facts known per model:
Qwen-1.5B 986, SmolLM2-360M 718, Gemma-3-270M 611, Qwen-0.5B 597, SmolLM2-135M 409. Subjects are split
60 / 15 / 25 into training, validation and test. Facts whose subject key would fall on position 0 are
dropped.

**Keys.** The key of a fact in a model is its hidden state at the last token of the subject. Keys are
read at relative depths 0.1, 0.2, 0.3, 0.4 and 0.5 of each model, and the donor and recipient layers are
paired at the same relative depth.

**Maps.** Fitted on the training facts both models know (214 to 307 per pair). Ridge chooses $\lambda$ by
validation $R^2$. Each method's depth is chosen by validation swap accuracy and reported on test facts.

**Swap.** For a test fact A, the host is a fact B in the same relation that the recipient knows, with a
different subject and a different first answer token. A forward hook overwrites the recipient's state
at B's last subject token with the mapped key, and the swap counts if the next token is A's answer.

**All pairs, test accuracy:**

| Donor → recipient | Test facts | Own state | Ridge | Rotation | Subject tokens | Last token | Random rotation | Unrelated fact |
|---|---|---|---|---|---|---|---|---|
| Qwen-1.5B → Qwen-0.5B | 117 | 33.3% | 27.4% | 20.5% | 16.2% | 11.1% | 6.0% | 0.9% |
| Qwen-0.5B → SmolLM2-360M | 91 | 46.2% | 36.3% | 30.8% | 23.1% | 13.2% | 6.6% | 0.0% |
| SmolLM2-360M → SmolLM2-135M | 87 | 28.7% | 20.7% | 21.8% | 10.3% | 12.6% | 8.0% | 4.6% |
| Qwen-1.5B → SmolLM2-135M | 86 | 30.2% | 22.1% | 20.9% | 18.6% | 14.0% | 10.5% | 3.5% |
| Qwen-1.5B → Gemma-3-270M | 126 | 24.6% | 17.5% | 9.5% | 6.3% | 6.3% | 1.6% | 0.0% |
| Qwen-0.5B → Qwen-1.5B | 117 | 50.4% | 28.2% | 29.9% | 25.6% | 10.3% | 7.7% | 0.0% |
| Qwen-3B → Qwen-1.5B | 197 | 41.6% | 34.0% | 33.0% | 17.3% | 8.1% | 6.1% | 0.5% |
| Qwen-1.5B → Qwen-3B | 198 | 43.9% | 33.3% | 34.8% | 18.7% | 6.1% | 1.5% | 1.0% |
| Qwen-3B → Qwen-0.5B | 114 | 34.2% | 21.1% | 21.1% | 13.2% | 7.0% | 6.1% | 0.0% |
| Qwen-0.5B → Qwen-3B | 114 | 46.5% | 21.1% | 22.8% | 14.0% | 3.5% | 2.6% | 2.6% |

**By depth** (Qwen-1.5B → Qwen-0.5B, test):

| Relative depth | Layers | Own state | Ridge | Rotation | Subject tokens |
|---|---|---|---|---|---|
| 0.1 | L3 → L2 | 17.9% | 9.4% | 6.8% | 7.7% |
| 0.2 | L6 → L5 | 29.9% | 18.8% | 15.4% | 16.2% |
| 0.3 | L8 → L7 | 33.3% | 28.2% | 17.9% | 15.4% |
| 0.4 | L11 → L10 | 31.6% | 27.4% | 20.5% | 14.5% |
| 0.5 | L14 → L12 | 29.1% | 24.8% | 17.9% | 17.1% |

The map's advantage over the subject-token control appears at depth 0.3 and beyond, where the donor has
had time to compute something about the subject.

**Caveats.** Even a model's own state transfers only 25–50% of the time, so the test is noisy. Success
is a first-token match. The Qwen models are Instruct variants given raw completion prompts. The ridge
maps are fitted from a few hundred facts in up to 1,536 dimensions and rely on the penalty. The random
rotation keeps the recipient's mean key, which explains why it scores above the unrelated-fact control.
$R^2$ on keys is not reported for the rotation map: a few keys have very large norms, a rotation
preserves them, and the score becomes negative even where swaps succeed.
</div>

### 5.5 Unlocking facts the recipient misses

<div class="wm-tech" markdown="1">
The swap of §5.4 moves a fact that both models know. A stronger test asks whether the map can make the
recipient state a fact that it fails to state by itself. This is the unlock test of Cheng et al. <span class="cite" data-ref="Cheng, V., Liu, J., Yau, M., &amp; Ré, C. (2026). Plato&#x27;s Key. Blog post, Hazy Research, Stanford, 25 Nov 2026."><a href="#ref-platoskey">[11]</a></span>, on
the three Qwen models. A miss
is a fact the donor answers and the recipient does not. On the recipient's own prompt for that fact, the
donor's mapped state is written over the recipient's state at the last subject token. We call a miss
*dark* if the recipient answers it with three examples in the prompt, or ranks the answer first among the
relation's answers, and *absent* otherwise. The test uses 13,631 CounterFact prompts.
Figure 17 shows the share of misses that each method recovers.
</div>

<figure class="wm">
<div class="wm-ctrl"><label>Donor → recipient</label><span class="wm-seg" id="wm-unlock-seg"></span></div>
<div class="wm-ctrl"><label>Misses</label><span class="wm-seg" id="wm-unlock-gseg"></span></div>
<div id="wm-unlock"></div>
<div class="wm-read" id="wm-unlock-read"></div>
<figcaption><b>Figure 17.</b> Share of the facts a recipient misses that it states after the donor's mapped state is written in, with Wilson 95% intervals. The ridge and rotation maps recover 11–17% of all misses, more than a random rotation or the last-token control. On dark facts the subject's tokens alone recover as much as the maps. Depth is chosen per method on validation misses. <span class="small-note">scripts/dark_memory.py.</span></figcaption>
</figure>

<div class="wm-tech" markdown="1">
| Donor → recipient | Misses (dark) | Ridge | Rotation | Subject tokens only | Last token only | Random rotation |
|---|---|---|---|---|---|---|
| 3B → 0.5B | 342 (235) | 11.1% | 11.7% | 11.7% | 6.4% | 2.1% |
| 3B → 1.5B | 188 (153) | 16.5% | 17.0% | 12.8% | 6.4% | 8.0% |
| 1.5B → 0.5B | 250 (188) | 14.0% | 16.8% | 14.8% | 5.6% | 6.4% |

The map recovers 11–17% of the misses. With a Holm correction over all 54 paired comparisons, it beats
the random rotation in every pair and the last-token control in two of the three. It does not beat the
subject-token control on dark facts in any pair. On absent facts the rotation map beats that control in
one pair (3B → 0.5B, +6.5 points [2.1, 11.6], adjusted p 0.04). <mark class="hl">So most of the unlock is available from the
tokens that spell the subject.</mark>

**Writing the unlock into weights.** One closed-form edit of the recipient's MLP at the unlock layer,
fitted on the training misses, removes the need for the donor at run time. It stores part of the facts
it was fitted on: for Qwen-0.5B, 5.7% of the training misses against 1.2% for an edit with shuffled
targets. <mark class="hl">It does not generalise to new subjects</mark>: 2.7% against 1.6% for Qwen-0.5B, and 7.1% against 8.2%
for Qwen-1.5B.
</div>

## 6. Transferring computation: blocks and weight edits

<div class="wm-tech" markdown="1">
The results so far operate on activations. Weight-space programming changes weights. This section tests
whether $F$ relates the models' computation.
</div>

### 6.1 Steering as a bias edit

<div class="wm-tech" markdown="1">
Adding a fixed vector $c$ to the residual stream after a block is the same arithmetic as giving that
block's output matrix a bias $c$. We verified it: the steered model and the model with the folded bias
differ by at most $1.4 \times 10^{-4}$ in float32. <mark class="hl">A constant steering vector is therefore already a
weight edit.</mark>
</div>

<div class="wm-detail" markdown="1">
**Why it is the same arithmetic.** A block computes $h_{\text{out}} = h + \text{Attn}(h) + W_{\text{down}}
\, a$, where $a$ are the MLP neuron activations. Steering adds $c$ to $h_{\text{out}}$ at every position.
Giving $W_{\text{down}}$ a bias $b = c$ yields $h + \text{Attn}(h) + W_{\text{down}}\,a + c$, the same
expression.

**Check.** The selected steering vector of §5.1 was written as a bias on the layer-10 `mlp.down_proj` of
Qwen-0.5B: 896 parameters, 0.00018% of the model. In float32 the logits of the steered and folded models
differ by at most $1.4 \times 10^{-4}$ on a logit scale of about 32. In bfloat16 the difference is up to
0.81, from a different order of summation.
</div>

### 6.2 Block transplant

<div class="wm-tech" markdown="1">
If $F$ translated between the models' computation, a block of $L$ could run inside $S$:

$$x_S \;\xrightarrow{\;A\;}\; \text{$L$'s coordinates} \;\xrightarrow{\;\text{block}_L\;}\; \;\xrightarrow{\;B\;}\; \text{$S$'s coordinates}$$

$A$ and $B$ are ridge maps. We replace one block of Qwen-0.5B this way and measure next-token loss on
held-out text. The score is the share of the deletion damage recovered: 0% is as bad as deleting the
block, 100% matches the original block. Figure 18 shows the result for three blocks.
</div>

<figure class="wm">
<div class="wm-ctrl"><label>Block of Qwen-0.5B</label><span class="wm-seg" id="wm-tx-seg"></span></div>
<div id="wm-tx"></div>
<div class="wm-read" id="wm-tx-read"></div>
<figcaption><b>Figure 18.</b> Recovery of deletion damage for four replacements. <b>Linear stand-in</b>: a ridge map from the block's input to its output, built from $S$ alone. <b>Strict transplant</b>: $A$ and $B$ fitted on natural activations. <b>Refit output</b>: $B$ refitted on what $L$'s block produces from mapped inputs. <b>Random block</b>: a random-weight block of $L$'s architecture with $B$ refitted. Bars beyond −100% are cut and labelled. <span class="small-note">scripts/block_transplant.py; 140 training and 35 test texts.</span></figcaption>
</figure>

<div class="wm-tech" markdown="1">
<mark class="hl">The strict transplant is worse than deleting the block at every depth</mark> (−10%, −283%, −341%). Refitting
$B$ helps, but a random block does nearly as well at blocks 6 and 18, so most of the recovery comes from the refitted
output map and not from $L$'s block. A linear stand-in
that never touches $L$ beats every version. $A$ captures about 60% of $L$'s input variance. Whether the failure comes from that loss or from the block
itself is not separated here (§7.1). At block 6 the strict transplant's output is *closer* to the true
output than the deleted block's (R² 0.77 vs 0.63) yet its loss is worse: the model is sensitive to
errors in a few directions that R² weights equally with the rest.
</div>

<div class="wm-detail" markdown="1">
**Protocol.** $S$ = Qwen-0.5B (24 blocks), $L$ = Qwen-1.5B (28 blocks), same tokenizer, so every token
aligns. Blocks are paired at matched relative depth: 6 ↔ 7, 12 ↔ 14, 18 ↔ 21. Maps are fitted on 140
texts with 64 positions each and evaluated on 35 held-out texts. Position 0 keeps $S$'s own output in
every condition. $L$'s block is called with $L$'s own rotary position embeddings; re-running an $L$ block
on $L$'s own input reproduces $L$'s output with relative error 0.0000.

**Maps** (validation $R^2$):

| Block | $A$: $S$ input → $L$ input | $B$: $L$ output → $S$ output | Linear stand-in | $B$ refit on $L$'s block | $B$ refit on random block |
|---|---|---|---|---|---|
| 6 | 0.637 | 0.696 | 0.841 | 0.793 | 0.784 |
| 12 | 0.602 | 0.663 | 0.904 | 0.854 | 0.823 |
| 18 | 0.598 | 0.618 | 0.885 | 0.802 | 0.808 |

**Loss and recovery.** NLL is the mean negative log-probability of the true next token; $e^{-\text{NLL}}$
is the typical probability assigned to it (0.67 for the intact model, 0.56 with block 6 deleted).
Recovery is $(\text{NLL}_{\text{deleted}} - \text{NLL}) / (\text{NLL}_{\text{deleted}} -
\text{NLL}_{\text{intact}})$.

| Block | Condition | NLL | Output $R^2$ against the true block | Recovery |
|---|---|---|---|---|
| 6 | Intact | 0.4075 | 1.000 | 100% |
| | Deleted | 0.5871 | 0.628 | 0% |
| | Linear stand-in | 0.4785 | 0.864 | +60.5% |
| | Strict transplant | 0.6045 | 0.772 | −9.7% |
| | Output map refit | 0.5104 | 0.823 | +42.7% |
| | Random block, refit | 0.5177 | 0.815 | +38.6% |
| 12 | Deleted | 0.5299 | 0.777 | 0% |
| | Linear stand-in | 0.4658 | 0.905 | +52.4% |
| | Strict transplant | 0.8767 | 0.648 | −283% |
| | Output map refit | 0.4931 | 0.856 | +30.1% |
| | Random block, refit | 0.5167 | 0.831 | +10.8% |
| 18 | Deleted | 0.5367 | 0.745 | 0% |
| | Linear stand-in | 0.4830 | 0.883 | +41.6% |
| | Strict transplant | 0.9766 | 0.631 | −341% |
| | Output map refit | 0.5591 | 0.804 | −17.3% |
| | Random block, refit | 0.5448 | 0.810 | −6.3% |

A deleted block already scores $R^2$ 0.63–0.78 because a block changes its input only modestly. For
block 6, the linear stand-in recovers $(0.5871 - 0.4785) / (0.5871 - 0.4075) =
0.605$.

**What the controls say.** At block 12 the refitted transplant beats the random block (30% against
11%), so $L$'s block contributes something there. At blocks 6 and 18 it does not. In no case does it
reach the linear stand-in, which uses nothing from $L$.
</div>

### 6.3 The rank-1 edit as trigger and payload

<div class="wm-tech" markdown="1">
Barry's edit <span class="cite" data-ref="Barry, N. (2026). Can a Linear Program Do Weight-Space Programming? Blog post, 9 Nov 2026."><a href="#ref-barry">[3]</a></span> changes the MLP output matrix of one block by a rank-1 term:
</div>

$$\Delta W = \delta\, u v^\top, \qquad \text{so the block adds} \quad \delta\, u\, (v \cdot a)$$

<div class="wm-tech" markdown="1">
where $a$ is the vector of MLP neuron activations for a token and $\delta$ sets the strength of the edit. The scalar $\tau = v \cdot a$ is a
**trigger** and $u$ is the **payload**. If $v$ is chosen so that $\tau \approx -1$ on looping tokens
and $\tau \approx 0$ elsewhere, and $u$ is the loop direction, the edit applies the steering push of
§5.3, but only on tokens that look like looping. Figure 19 illustrates the difference.
</div>

<figure class="wm">
<div class="wm-ctrl"><label>Mode</label><span class="wm-seg" id="wm-edit-seg"></span></div>
<div class="wm-ctrl"><label for="wm-edit-s">strength</label><input id="wm-edit-s" type="range" min="0" max="1.5" step="0.05" value="1"><output id="wm-edit-sv"></output></div>
<div class="wm-legend"><span><i style="background:var(--wm-orange)"></i>looping tokens</span><span><i style="background:var(--wm-blue)"></i>productive tokens</span><span>hollow = before the edit</span></div>
<div id="wm-edit"></div>
<figcaption><b>Figure 19.</b> Steering and the rank-1 edit on a two-dimensional toy. <b>Steering</b> moves every token against the loop direction, including the productive ones. The <b>rank-1 edit</b> moves a token by its trigger value, so productive tokens stay where they are. The toy trigger is the linear-program solution for six tokens and four neurons, $v = (-0.5, 0, 0, 0)$.</figcaption>
</figure>

<div class="wm-tech" markdown="1">
The trigger comes from a linear program over the model's own neuron activations:

$$\min_v \; \lVert v \rVert_1 + \mu \sum_t \xi_t \quad \text{s.t.} \quad v \cdot a_t \le -1 + \xi_t \;\; (\text{looping}), \qquad |v \cdot a_t| \le \varepsilon + \xi_t \;\; (\text{productive})$$

Here $t$ indexes tokens, $\xi_t \ge 0$ is a slack that lets a token violate its constraint at a cost $\mu$, and
$\varepsilon$ is the tolerance on productive tokens. The $\ell_1$ objective makes $v$ sparse, so the program selects neurons as well as weights. We keep the
eight neurons with the largest $|v_j| \cdot \text{std}(a_j)$ and re-solve on those. With eight columns
of a $576 \times 1536$ matrix, the edit changes 4,608 weights.
</div>

<div class="wm-detail" markdown="1">
**Which weights change.** $W_{\text{down}}$ is $576 \times 1536$ in SmolLM2-135M: column $j$ is what
neuron $j$ writes into the residual stream. $\delta\,u v^\top$ changes only the columns where $v_j \neq
0$. On a looping token the block's extra output is $\delta\,u\,\tau \approx -\delta\,u$, which with
$u = \hat{u}$ and $\delta = \alpha \lVert u_S \rVert$ is the steering push of §5.3.

**A toy program.** Four neurons, three looping and three productive tokens, $\varepsilon = 0.1$,
$\mu = 1$:

| Token | Activations $a$ | $\tau = v \cdot a$ | Constraint | Met |
|---|---|---|---|---|
| Looping 1 | (2.0, 1.0, 0.5, 1.0) | −1.00 | $\tau \le -1$ | yes |
| Looping 2 | (2.5, 1.5, 1.0, 0.0) | −1.25 | $\tau \le -1$ | yes |
| Looping 3 | (2.0, 1.0, 0.0, 0.5) | −1.00 | $\tau \le -1$ | yes |
| Productive 1 | (0.0, 0.5, 1.0, 0.5) | 0.00 | $\lvert \tau \rvert \le 0.1$ | yes |
| Productive 2 | (0.1, 0.0, 0.5, 1.0) | −0.05 | $\lvert \tau \rvert \le 0.1$ | yes |
| Productive 3 | (0.0, 0.5, 1.5, 0.0) | 0.00 | $\lvert \tau \rvert \le 0.1$ | yes |

The solver returns $v = (-0.5, 0, 0, 0)$ with objective 0.5 and no slack. Neuron 2 also fires more on
looping tokens, but $v = (-\tfrac13, -\tfrac13, 0, 0)$ costs $\tfrac23$ and gives $-0.17$ on the first
productive token, which violates its constraint. Figure 20 shows why the $\ell_1$ objective prefers the single-neuron solution.

<figure class="wm">
<div id="wm-l1"></div>
<figcaption><b>Figure 20.</b> The $\ell_1$ and $\ell_2$ solutions for two neurons and one constraint, the line $2v_1 + v_2 = -1$. The smallest $\ell_1$ ball (diamond) that reaches the line touches it at a corner, $(-0.5, 0)$, where one weight is exactly zero. The smallest $\ell_2$ ball (circle) touches it at $(-0.4, -0.2)$ and uses both.</figcaption>
</figure>

**Solving it.** The absolute values are made linear by writing $v = v^+ - v^-$ with both parts
non-negative, and each two-sided constraint becomes two one-sided ones. The solver is HiGHS through
`scipy.optimize.linprog`. Settings: 400 looping and 400 productive tokens, $\varepsilon = 0.1$,
$\mu = 1$. To keep the program small, neurons are first screened to the 1,000 with the largest
$\lvert \text{mean}_{\text{loop}} - \text{mean}_{\text{prod}} \rvert / \text{std}$, in both models.

**AUC.** The trigger is scored on held-out tokens by the probability that a random looping token has a
lower trigger value than a random productive one. With looping values $(-1.2, -0.9, -0.2)$ and
productive values $(0.0, -0.3, 0.1)$, eight of the nine pairs are ordered correctly, so AUC is 0.89.
</div>

### 6.4 Porting the rank-1 edit from the large model

<div class="wm-tech" markdown="1">
$S$ is SmolLM2-135M and $L$ is Qwen-1.5B. We first compare four edits of the same size, eight neurons each. **$S$'s own** edit takes both trigger and payload from $S$. The **hybrid** keeps $S$'s trigger and
uses $L$'s loop direction, mapped into $S$, as the payload. The **fully ported** edit takes both halves
from $L$: the mapped direction, and $L$'s trigger ported to $S$'s neurons by a second linear program,
which is fitted so that eight $S$ neurons reproduce $L$'s trigger values on the same text. That matching step
uses no loop labels; $L$'s trigger itself was fitted with them. The fourth edit writes to eight
**random** columns, with random signs. Figure 21 shows how the strength was chosen and the held-out
result.
</div>

<figure class="wm">
<div class="wm-legend"><span><i style="background:var(--wm-blue)"></i>loop rate (left axis)</span><span><i style="background:var(--wm-red)"></i>early NLL, judged by Qwen-1.5B (right axis)</span><span>dashed = coherence limit</span></div>
<div id="wm-lp-tune"></div>
<div id="wm-lp-test" style="margin-top:.8rem"></div>
<figcaption><b>Figure 21.</b> <b>Top:</b> choosing the strength on 60 tuning problems. The rule is the lowest loop rate whose early negative log-likelihood stays within 1.15× of the unedited model. Strength 8 loops less but breaks coherence; strength 4 is chosen. <b>Bottom:</b> loop rate on 200 held-out problems at strength 4, with Wilson 95% intervals. The hybrid's direction comes from the map fitted on the looping texts, which returns $S$'s own direction (§5.3). <span class="small-note">scripts/lp_port.py with SWEEP=1.</span></figcaption>
</figure>

<div class="wm-tech" markdown="1">
| Edit (8 neurons) | Loop rate | vs none | Trigger AUC (held-out tokens) |
|---|---|---|---|
| None | 21.0% | | |
| $S$'s own | 8.5% | p ≈ 0.0004 | 0.72 |
| Hybrid | 14.0% | p ≈ 0.07 | 0.72 |
| Fully ported | 28.0% | no help | 0.61 |
| Random columns | 60.5% | harmful | 0.57 |

Weight-space programming works inside $S$: <mark class="hl">an eight-neuron edit cuts loops by more than half. The fully ported
edit does nothing useful.</mark> Two controls decide how the rest should be read.

The first concerns the payload. The mapped direction used in the hybrid and ported edits comes from the
map fitted on the looping texts, which returns $S$'s own direction almost exactly (§5.3). The hybrid is
therefore close to $S$'s own edit, and it is not evidence that the payload transfers.

The second concerns the trigger. It fails under the eight-neuron limit, and not because $S$'s neurons
lack the information. A ridge fit from all 1,536 of $S$'s neurons reproduces $L$'s trigger values with
$R^2$ 0.46, and separates looping from productive tokens as well as $L$'s own trigger does (AUC 0.76
against 0.77). So about half of the trigger is linearly present in $S$'s neurons.

The edit uses a different fit: the port program with no limit on neurons, which keeps 574. That version
tracks $L$'s trigger values less closely ($R^2$ 0.16, AUC 0.67). Used as a rank-1 edit that gates $S$'s own
loop direction, it cuts loops from 21% to 10% at strength 2, at a small coherence cost (1.48 against
1.44). Three controls of the same size, fired through the same payload at the same strength, do not: the
port program fitted to shuffled trigger values (30%), the real weights shuffled among the same 574
neurons (32%), and the real weights with random signs (21.5%).

| Trigger | Neurons | Strength | Loop rate | Early NLL |
|---|---|---|---|---|
| $S$'s own | 8 | 2 | 15.5% | 1.45 |
| $S$'s own | 8 | 4 | 8.5% | 1.60 |
| $L$'s, ported | 8 | 2 | 21.5% | 1.41 |
| $L$'s, ported | 8 | 4 | 28.0% | 1.42 |
| $L$'s, ported | 574 | 2 | 10.0% | 1.48 |
| $L$'s, ported | 574 | 4 | 7.0% | 1.85 |
| Control: port fitted to shuffled targets | 596 | 2 | 30.0% | 2.56 |
| Control: real weights, shuffled over the same neurons | 574 | 2 | 32.0% | 1.56 |
| Control: real weights, random signs | 574 | 2 | 21.5% | 1.87 |

The large model's trigger can therefore be re-expressed in $S$ as a working edit through 574 neurons,
which changes 330,624 weights, and not through eight, which changes 4,608. The trigger was fitted on
$S$'s labelled outputs and the payload is $S$'s own direction, so this does not show that $L$ supplies
information $S$ lacks.

§6.5 repeats the dense edit on 1,259 problems and with a second small model. <mark class="hl">It reproduces for
this pair and fails its controls for the second.</mark>
</div>

<div class="wm-detail" markdown="1">
**Setup.** Block 18 of SmolLM2-135M and block 10 of Qwen-1.5B, the pairing from §5.3. Tokens are taken after each text's region start, 12 per looping text and 4 per productive text: 1,888 from
training texts and 472 from held-out texts. The trigger programs use 400 looping and 400 productive training
tokens, the port program 800, and the ridge fits all 1,888.

**The port program.** Let $y_t = v_L \cdot a_t^L$ be $L$'s trigger value on token $t$. The ported trigger
$v'$ over $S$'s neurons solves

$$\min_{v'} \; \lVert v' \rVert_1 + \mu \sum_t \xi_t \quad \text{s.t.} \quad \lvert v' \cdot a_t^S - y_t \rvert \le \varepsilon + \xi_t \;\; \text{for every aligned token}$$

In the eight-column edits it is followed by the same reduction to eight neurons as §6.3. The eight
neurons are chosen by that heuristic and are not a best-subset search.

**Strength.** $\delta = \alpha \lVert u_S \rVert$ with $\alpha$ chosen on 60 tuning problems using $S$'s own
eight-column edit:

| Strength | Loop rate | Early NLL | Within 1.15× of unedited (1.567) |
|---|---|---|---|
| Unedited | 23.3% | 1.362 | |
| 2 | 18.3% | 1.396 | yes |
| 4 | 8.3% | 1.507 | yes, chosen |
| 8 | 6.7% | 2.414 | no |
| 16 | 40.0% | 3.450 | no |

Without the coherence condition, loops could be removed by an edit strong enough to produce text that
neither repeats nor makes sense.

**Eight-column edits, held-out** (200 problems, strength 4, 4,608 weights changed in each):

| Edit | Loop rate [95% CI] | Accuracy | Early NLL |
|---|---|---|---|
| None | 21.0% [15.9, 27.2] | 2.0% | 1.436 |
| $S$'s own | 8.5% [5.4, 13.2] | 2.5% | 1.601 |
| Hybrid | 14.0% [9.9, 19.5] | 2.0% | 1.596 |
| Fully ported | 28.0% [22.2, 34.6] | 0.5% | 1.418 |
| Random columns | 60.5% [53.6, 67.0] | 1.0% | 1.872 |

The random-columns control is not neutral. Its weights have random signs and are scaled to the size of
$S$'s trigger on looping tokens, so it fires on every token, and its high loop rate shows that an
unselective edit of this size does damage. At strength 2, without tuning, the same edits gave 15.5% for $S$'s own
edit, 23% for the ported edit and 43.5% for random columns.

**How many neurons does the trigger need?** $L$'s trigger fitted from $S$'s neurons, scored on held-out
tokens. $R^2$ is against $L$'s trigger values and AUC is for looping against productive tokens:

| Fit | Neurons | $R^2$ | AUC |
|---|---|---|---|
| Port program, reduced | 8 | 0.05 | 0.61 |
| Ridge on the same 8 | 8 | 0.12 | 0.63 |
| Ridge, top neurons of the dense fit | 8 | 0.12 | 0.58 |
| Ridge, top neurons of the dense fit | 32 | 0.25 | 0.68 |
| Ridge, top neurons of the dense fit | 128 | 0.40 | 0.72 |
| Ridge, top neurons of the dense fit | 512 | 0.45 | 0.75 |
| Ridge, all neurons | 1,536 | 0.46 | 0.76 |
| Port program, no limit | 574 | 0.16 | 0.67 |
| Reference: $L$'s trigger in $L$ | 8 | | 0.77 |
| Reference: $S$'s own trigger | 8 | | 0.72 |

**How selective is each trigger?** Mean trigger value on held-out looping and productive tokens:

| Trigger | Looping | Productive |
|---|---|---|
| $S$'s own, 8 neurons | −0.68 | −0.37 |
| $L$'s, ported to 8 neurons | −0.43 | −0.32 |
| $L$'s, ported to 574 neurons | −0.62 | −0.29 |
| $L$'s trigger in $L$ | −0.79 | −0.24 |

Every trigger also fires on productive tokens, so each edit includes a constant push as well as a
selective one. The dense ported trigger separates the two groups about as much as $S$'s own eight-neuron
trigger does. A constant push of the same average size does not remove loops (§5.3, strength 1), so the
effect of the dense edit is not explained by its constant part.

**Caveats.** The dense result comes from one setting, strength 2, reported after both strengths were run on
the held-out prompts; it reproduced exactly in a second run. $L$'s trigger was fitted with loop labels from
$S$'s outputs, and the port is fitted on the same texts. The dense result shows that $L$'s detector can be re-expressed in $S$'s neurons and still
work as an edit. It does not show that $L$ supplies information that $S$ lacks. The payload in the dense
edits is $S$'s own direction, since $L$'s does not transfer (§5.3). $S$'s own trigger before the reduction
to eight neurons (450 neurons, AUC 0.83) works worse as an edit than after it, 20.5% at strength 2, which
we do not have an explanation for. Accuracy is 0.5% to 3% in every condition: removing loops does not
make this model solve GSM8K.
</div>

### 6.5 The edit on 1,259 problems, with a second pair and through the map

<div class="wm-tech" markdown="1">
<mark class="hl">A loop rate measured on 200 problems is too noisy for
these comparisons</mark>: edits that carry no information gave between 6% and 55% in our runs, and two payloads
with cosine 0.99 gave 14.5% and 23.5% under the same gate. The tests here use 1,259 problems, which is
every GSM8K test problem outside the 60-problem tuning slice. The rule was fixed before each run: the edit
must loop less than the unedited model and less than every control, with early NLL within 1.15× of the
unedited model. Figure 22 shows the three tests that used this rule on weight edits.

**The dense edit, original pair.** SmolLM2-135M with Qwen-1.5B, the settings of §6.4 at strength 2, and two
more control seeds.

| Condition | Loop rate | Early NLL |
|---|---|---|
| Unedited | 22.5% | 1.43 |
| $L$'s trigger, ported to 574 neurons | 10.1% | 1.48 |
| Control: port fitted to shuffled targets | 30.6% | 2.49 |
| Control: real weights, shuffled over the same neurons (two seeds) | 29.2%, 25.7% | 1.51, 1.55 |
| Control: real weights, random signs (two seeds) | 18.6%, 19.7% | 1.85, 1.67 |

<mark class="hl">The edit passes the rule.</mark> It is 8.5 points below the best control, at an early NLL 3% above the unedited
model. The 21% to 10% of §6.4 reproduces at six times the sample.

**The dense edit, second pair.** SmolLM2-360M with Qwen-1.5B, at block 19, with the same settings.

| Condition | Loop rate | Early NLL |
|---|---|---|
| Unedited | 19.1% | 1.22 |
| $L$'s trigger, ported to 567 neurons | 10.2% | 1.26 |
| Control: port fitted to shuffled targets | 4.9% | 1.26 |
| Control: real weights, shuffled over the same neurons (two seeds) | 33.0%, 40.1% | 1.24, 1.34 |
| Control: real weights, random signs (two seeds) | 26.7%, 9.5% | 1.27, 1.36 |

<mark class="hl">The edit fails the rule.</mark> It halves the loop rate, but two controls that carry no signal from $L$ do as
well or better, and one of them has the same early NLL. The controls range from 4.9% to 40.1%. For this
pair the result depends on details of the gate and not on $L$'s trigger. On 200 problems, three further
pairs gave no consistent result, including two with Qwen2.5-3B as $L$.

The dense edit also does not use the map of §3.3. It fits $S$'s neurons to one number per token, $L$'s
trigger value, and its payload is $S$'s own direction. The next two tests use the map.

**The program through the map.** We rebuilt the edit with no neurons, as a gated push on the residual
stream of $S$. The trigger is a linear detector of looping tokens. In the mapped version the detector is
fitted in $L$ and read through the map from $S$ to $L$, and the payload is $L$'s loop direction mapped
into $S$. The mapped detector separates looping from productive tokens as well as $S$'s own: AUC 0.927
against 0.930 for SmolLM2-135M, and 0.91 to 0.93 against 0.90 to 0.93 over four pairs of models. As an
edit it does not pass. On 1,259 problems $S$'s own gated program gives 17.6%, the mapped program 19.2%, and
one control with shuffled labels 17.8%, against 22.5% unedited. <mark class="hl">The detector transfers through the map and
the change in behaviour does not.</mark> This map was fitted on the looping texts, so the test favoured the mapped
program.

**The direction of the edit.** The last test isolates the payload. The trigger is $S$'s own eight-neuron
trigger in every condition, and the payload direction changes at equal norm: $S$'s own loop direction;
$L$'s loop direction through a map fitted on unrelated text (the MATH and NQ answers); the same with loop
labels shuffled over texts; and a random direction. The mapped direction has cosine 0.79–0.87 with $S$'s
own at the four blocks tested. The relabelled direction has 0.01–0.14. Block (12, 15, 18 or 21) and
strength (2 or 4) were chosen for each condition, controls included, on 200 GSM8K training problems.

| Payload direction | Chosen block, strength | Loop rate | Early NLL |
|---|---|---|---|
| Unedited | | 22.5% | 1.43 |
| $S$'s own | 21, 4 | 16.6% | 1.58 |
| $L$'s, through the independent map | 12, 4 | 18.5% | 1.41 |
| Control: $L$'s with shuffled labels | 15, 4 | 20.2% | 1.46 |
| Control: random | 15, 4 | 21.2% | 1.43 |

| Paired comparison | Difference in loop rate [95% CI] | One-sided p |
|---|---|---|
| Mapped − unedited | −4.0 [−6.8, −1.2] | 0.004 |
| Mapped − shuffled labels | −1.7 [−4.4, +1.1] | 0.13 |
| Mapped − random | −2.7 [−5.4, +0.2] | 0.04 |
| Own − unedited | −5.9 [−8.7, −3.0] | below 0.001 |
| Mapped − own | +1.9 [−1.0, +4.7] | |

The mapped direction passes the rule on the point estimates. It removes about two thirds as many loops as
$S$'s own direction, with no cost in early NLL. Its margin over the relabelled control is not significant,
so we count this as weak support that the direction of an edit can come from another model, for one pair.
</div>

<figure class="wm">
<div class="wm-ctrl"><label>Test</label><span class="wm-seg" id="wm-big-seg"></span></div>
<div id="wm-big"></div>
<figcaption><b>Figure 22.</b> Loop rate on 1,259 held-out GSM8K problems, with Wilson 95% intervals. The dashed line is the unedited model. <b>Dense edit, 135M:</b> the ported trigger is below all five controls. <b>Dense edit, 360M:</b> two controls with no signal from the large model are at or below the ported trigger. <b>Direction:</b> the same trigger in every row; the mapped direction is below both controls, by a margin that is not significant against the relabelled one. Hover for early NLL. <span class="small-note">scripts/lp_port.py with FOLLOWUP=3; scripts/direction_transfer.py.</span></figcaption>
</figure>

<div class="wm-tech" markdown="1">
Two further points limit these results. $S$'s own edit is modest at this sample: 16.6% against 22.5%, at
an early NLL 11% above the unedited model. At block 18, the block of §6.4, with a new sample of tokens for
the trigger, it did not reduce loops on the tuning problems (25.5% and 28.0% against 24.5%). The 8.5% of
§6.4 was measured on 200 problems with the strength chosen on 60. And all of §6.5 is one behaviour in two
small models of one family.

<mark class="hl">Taken together: the detector transfers through the map. The dense fix is not established, since it
passed for one pair and failed for a second. The direction of the fix has weak support.</mark>
</div>

## 7. Discussion

<div class="wm-tech" markdown="1">
The results divide by how compactly an object is expressed more than by where it lives in the model. §7.1
sets this out as a reading of the experiments. §7.2 relates the results to the claim that weight edits
unlock abilities without adding them.
</div>

### 7.1 Distributed and compact objects

| Object | Form | Transfers across models? |
|---|---|---|
| Token state | distributed | Yes, R² ≈ 0.65; 54–82% of that from input embeddings under ridge |
| Fact key at the subject token | distributed | Partly; subject tokens alone give a third to nine tenths of it |
| Loop detector read through the map | distributed | Yes: AUC 0.93, equal to $S$'s own (§6.5) |
| Trigger in 574 neurons | distributed | One pair of models: 22.5% to 10.1% on 1,259 problems as an edit that gates $S$'s own direction. Fails its controls for a second pair (§6.5) |
| Steering direction | compact | No as a steering vector: cosine 0.82, within the random-relabelling range; loops 18.5% against 21%. Weakly as an edit payload: 22.5% to 18.5% on 1,259 problems (§6.5) |
| Trigger in 8 neurons | compact | No, R² 0.05 |
| A whole block | structural | No, worse than deletion |
| Ability | not localised | No |

<div class="wm-tech" markdown="1">
A state of several hundred numbers transfers well enough to predict the other model's state and to
transfer a fact. A summary of that state in one direction does not work as a steering vector in the other
model. In neuron space, eight neurons do not reproduce the large model's trigger, and several hundred
partly do. <mark class="hl">In both spaces the distributed object transferred and its compact summary did not.</mark>

The edit through several hundred neurons beat its controls for one pair of models and not for a
second (§6.5). The neuron-space half of this reading therefore rests on the readout, where a fit from all of
$S$'s neurons recovers about half of $L$'s trigger, and on the detector read through the map. It does not
rest on the edit.

This is a reading of two cases and it has competitors. The steering result has a narrower explanation:
$S$'s own direction works only at one strength, and a mapped direction with cosine 0.82 puts part of its
push off that axis, which may be enough to miss the window. The state and fact results are largely token
identity. And $S$'s own eight-neuron edit works, so <mark class="hl">what fails across models is the correspondence
between compact objects, not compactness itself.</mark>

That last point connects to how weight-space programming finds its edits. The edits in <span class="cite" data-ref="Takehi, R., Teoh, J., Zhang, A., &amp; Khattab, O. (2026). Sparks of Weight-Space Programming: LLMs can natively read &amp; write neural network weights. Blog post, MIT CSAIL, 2 Nov 2026."><a href="#ref-sparks">[2]</a></span>, <span class="cite" data-ref="Barry, N. (2026). Can a Linear Program Do Weight-Space Programming? Blog post, 9 Nov 2026."><a href="#ref-barry">[3]</a></span> and <span class="cite" data-ref="Lin, J. (2026). Hiding a Rule Inside Another Model&#x27;s Weights. Blog post, 5 Nov 2026."><a href="#ref-trigger">[7]</a></span>
are derived from the target model's own activations. The activations identify which neurons to change, and
the change is then written into the weights. Such an edit is small enough to read and to write by hand.
Neurons can be permuted without changing a model's function <span class="cite" data-ref="Ainsworth, S. K., Hayase, J., &amp; Srinivasa, S. (2023). Git Re-Basin: Merging Models modulo Permutation Symmetries. ICLR 2023. arXiv:2209.04836."><a href="#ref-rebasin">[15]</a></span>, and models of different widths have
no one-to-one correspondence between neurons (§4.3), so a particular handful in one model has no reason to match
a handful in another. A dense readout does not need such a match.

The block transplant fails for a reason these experiments do not isolate. The maps into and out of $L$'s
block have held-out $R^2$ of 0.60 to 0.70, comparable to the other maps in this report, yet the result is
worse than removing the block. One reading is that agreement between two models' states at the input and
output of a block does not make the block's function exchangeable. Another is that the input map is too
lossy for any block to work on its output. A condition that feeds $L$'s block its true input and maps only
the output would separate the two, and we did not run it.

The token-identity control changes how the first row of the table should be read. An $R^2$ of 0.65
between two models is often taken as evidence of shared structure. Under ridge, more than half of it is
available from an embedding lookup, and the same holds behaviourally: in the fact swap, the subject's
token embeddings alone recover a third to nine tenths of what the full map transfers. <mark class="hl">Results that report
cross-model similarity or transfer at a token position should include this baseline.</mark> The loop direction
shows a second way for a transfer result to be produced by the setup: a map fitted on the texts under
study returns the target model's own statistics.
</div>

### 7.2 Unlocking versus adding ability

<div class="wm-tech" markdown="1">
Takehi et al. conclude that their edits could remove an obstacle hiding an ability but could not add an
ability the model lacked <span class="cite" data-ref="Takehi, R., Teoh, J., Zhang, A., &amp; Khattab, O. (2026). Sparks of Weight-Space Programming: LLMs can natively read &amp; write neural network weights. Blog post, MIT CSAIL, 2 Nov 2026."><a href="#ref-sparks">[2]</a></span>. Our results are consistent with that conclusion. §5.5 tests it
directly for facts. Writing a donor's mapped state into the recipient recovers 11–17% of
the facts the recipient misses. That is more than a random map recovers, and no more than the subject's
tokens alone recover on facts the recipient already holds. <mark class="hl">So a small unlock exists for facts, and most of
it does not need what the donor computed.</mark> No edit here improved accuracy on any task. That includes the problems $S$ solves in some
sampled attempts, where the rate was 30.8% before and after steering, and it includes the loop fixes,
which removed loops and left GSM8K accuracy between 0% and 3%. No problem that $S$ never solves was
solved on MATH.

The overlap in solved problems matters for the original motivation. Most of what a small model solves, a
large model solves too (§5.2), so the useful transfer is from large to small, and that is the direction in
which nothing moved. <mark class="hl">What the map delivered to the small model was, in each case, something the small
model could already produce.</mark>

Lin <span class="cite" data-ref="Lin, J. (2026). Hiding a Rule Inside Another Model&#x27;s Weights. Blog post, 5 Nov 2026."><a href="#ref-trigger">[7]</a></span> writes a narrow conditional rule into weights in closed form. Neither that work nor ours
adds a broad ability such as solving more MATH problems.
</div>

## 8. Limitations

<div class="wm-tech" markdown="1">
Every model here has 3 billion parameters or fewer. Representation similarity is reported to grow
with model capability <span class="cite" data-ref="Huh, M., Cheung, B., Wang, T., &amp; Isola, P. (2024). The Platonic Representation Hypothesis. ICML 2024. arXiv:2405.07987."><a href="#ref-prh">[5]</a></span>, and the concurrent work finds usable maps up to 27 billion parameters
<span class="cite" data-ref="Cheng, V., Liu, J., Yau, M., &amp; Ré, C. (2026). Plato&#x27;s Key. Blog post, Hazy Research, Stanford, 25 Nov 2026."><a href="#ref-platoskey">[11]</a></span>, so larger models may share more than these do. <mark class="hl">Our negative results on blocks and neurons
are for small models and should not be read as limits on large ones.</mark>

The samples are small. The loop tests of §5.3 and §6.4 use 200 problems, where loop rates move by about
10 points between runs; §6.5 uses 1,259. The fact swaps use 86 to 198 facts per pair, the
block transplant 35 held-out texts, and the atlas five or six models. The atlas correlation and the chain $R^2$
come from single runs; scripts for a ten-model atlas and a five-seed chain exist and have not been run (§9).
Several comparisons that the text describes as differences, including the hybrid edit against no edit
and the map against the subject-token control in individual pairs, are not significant by themselves.

Only one behaviour, looping, was tested as a portable edit, at one layer in §6.4 and at four in §6.5.
Two positive results lack a control with independent texts: the
cosine of 0.85 in §5.1 comes from a map fitted on texts that include the positive examples, and the dense
trigger port is fitted on the looping texts. Tone, refusal or factual-recall directions may behave
differently.

Three choices affect comparability. The tiny model in §5.2 is the Instruct variant of SmolLM2-135M,
while the loop and edit experiments use the base model. §5.2 grades MATH leniently for all three models,
while the other MATH numbers use the strict grader. And the token-identity share depends on the map: it
is larger under ridge than under a rotation (§4.2), so it is a property of the pair of models and the map
together.

Finally, the embedding-only baseline is a lower bound on token identity, and early NLL is a proxy for
coherence. Neither was validated against human judgement.
</div>

## 9. Future work

<div class="wm-tech" markdown="1">
Five next steps follow from the results, and each would test a hypothesis that this report could only
partly reach.

The first is to test the hypotheses with weight-space programming itself. Every map here is a closed-form linear
fit, and the one weight edit we ported was a linear program. Weight-space programming as introduced by
Takehi et al. <span class="cite" data-ref="Takehi, R., Teoh, J., Zhang, A., &amp; Khattab, O. (2026). Sparks of Weight-Space Programming: LLMs can natively read &amp; write neural network weights. Blog post, MIT CSAIL, 2 Nov 2026."><a href="#ref-sparks">[2]</a></span> is broader: an agent reads the weights, forms a hypothesis about what a
component does, and writes an edit. The same agent could be given two models and asked to port an edit
between them, or to find the component in a small model that corresponds to one it has located in a
large model. That would test H2 and H4 with a much less constrained search than a linear map. A first
step follows from §6.4, where the large model's detector worked in one small model once it was expressed through many neurons. That detector was fitted with labels from the small model's own failures. The open
test is a detector that only the large model can supply, for a failure that the small model's activations
do not reveal, transferred across in the same dense form. If it only matches what the small model can find in
itself, the conclusion would be that a small model already contains the information needed to repair
itself.

The second is to move to larger general models. Every model here has at most 3 billion parameters. Representation
similarity is reported to increase with capability <span class="cite" data-ref="Huh, M., Cheung, B., Wang, T., &amp; Isola, P. (2024). The Platonic Representation Hypothesis. ICML 2024. arXiv:2405.07987."><a href="#ref-prh">[5]</a></span>, and the concurrent work finds usable maps
between models of up to 27 billion parameters <span class="cite" data-ref="Cheng, V., Liu, J., Yau, M., &amp; Ré, C. (2026). Plato&#x27;s Key. Blog post, Hazy Research, Stanford, 25 Nov 2026."><a href="#ref-platoskey">[11]</a></span>. The open question is whether the negative
results change with scale: whether a block of a 30-billion-parameter model can stand in for a block of a
7-billion-parameter one, and whether neuron-level triggers begin to correspond. The token-identity
control should be repeated at that scale, since it is cheap and decides how the positive results are
read.

The third is to compare a model with its fine-tuned version. The hardest case for a map is two models trained independently.
The easiest is a base model and a fine-tune of it, which share an architecture, an initialisation and
most of their weights. There a neuron has the same address in both models, so an edit written for one
may transfer to the other with no map at all. Measuring how quickly that breaks down as fine-tuning
proceeds would separate two explanations for our negative results: that neurons fail to correspond
because the architectures differ, or because training moved them. It is also the practical case, since
an edit found once in a base model would ideally apply to every model fine-tuned from it.

The fourth is to set a fine-tuned small model against a general large one. Our containment result is for general-purpose
models on general text. A small model fine-tuned thoroughly on one domain may know things in that domain
that a general large model does not, in which case its solved problems would no longer be a subset of
the large model's (§5.2), and the map between them might degrade in that domain while holding elsewhere.
Fitting and scoring the map per domain, before and after fine-tuning, would show whether containment is
a property of model size or of training data, and whether a map can be used to tell what a fine-tune
added.

The fifth is to use the large model's weights as a starting point for the small one. Every test here asked
for a finished result with no training, and none added ability. A weaker version of H4 is open: can the large
model's weights, sent through the map, initialise a small model, or parts of one, so that training then needs
fewer steps or less data than training from scratch or distilling? The map gives a way to express a matrix
of $L$ in $S$'s coordinates, and the detector result (§6.5) shows that some of what $L$ computes can be read
in $S$. The block transplant (§6.2) shows that a mapped block is not usable as it stands. The test is to
compare three starts for the same small model, mapped weights, random weights and the model's own
pretrained weights, by the loss reached after a fixed number of training steps. If the mapped start gives no
head start, the map transfers descriptions of states and not the computation that produces them.

Two smaller items remain from this report: the ten-model atlas and the five-seed chain, for which the
scripts exist, and a second and third behaviour to port besides looping.
</div>

## 10. Conclusion

<div class="wm-tech" markdown="1">
We asked whether a training-free map between a small and a large language model exists, and what it can
transfer. A linear map exists, composes along chains of models for prediction, and works across model
families. It holds with a 3B model and on text from another domain. <mark class="hl">Its headline score overstates what the models share.</mark> Under ridge, more than half of it is
available from the large model's input embeddings, and the same control accounts for much of the fact
transfer.

<mark class="hl">In these experiments, what transferred was distributed.</mark> Whole states predict each other. The state that
encodes a fact transfers between models at 45–82% of the rate of a model's own state. A
detector for a failure mode, read through the map, works as well as the small model's own. Re-expressed
through several hundred neurons, it works as a weight edit for one pair of models and fails its controls
for a second. What did not transfer was compact or structural: a
single steering direction, a trigger held in eight neurons, a transplanted block. <mark class="hl">Task ability did not
transfer in any form we tried.</mark> We offer the distinction as a reading of a small number of experiments.

Two results depend on a choice in the setup. A map fitted on the texts under study returns the small
model's own loop direction, so it appears to transfer a direction when it does not. A limit of eight
neurons hides a trigger that a readout over all neurons partly recovers. We report both controls next to
the numbers they qualify.

In its compact form, weight-space programming remains a per-model activity. In these tests, <mark class="hl">an edit small
enough to read and write by hand stayed specific to the model it was found in.</mark>
</div>

## 11. Reproduce

Code and stored results: [github.com/NISH1001/weightmap](https://github.com/NISH1001/weightmap). The
library provides `WeightMap(large, small).fit(texts)`, `transport`, `steer` and `fold`.

| Section | Script |
|---|---|
| §4.1, §5.1 | `scripts/exp1_qwen_0.5b_1.5b/s1_generate.py` to `s4_steer.py`; `q3b_quick.py`, `q3b_nq.py`, `per_token.py` (Qwen-3B); `scripts/asym_control.py` |
| §6.1 | `scripts/exp1_qwen_0.5b_1.5b/s5_fold.py` |
| §4.2 | `scripts/controls_baselines.py`, `scripts/rotation_vs_ridge.py`, `scripts/qwen_ladder.py`, `scripts/robustness.py` |
| §4.3 | `scripts/quick_tests.py`, `scripts/neuron_match.py` |
| §4.4 | `scripts/atlas_recursion.py`, `scripts/atlas_3b.py`, `scripts/chain5.py`, `scripts/robustness.py` |
| §5.2 | `scripts/tiny_venn.py` |
| §5.3 | `scripts/loop_controls.py` (controls); `scripts/loop_diagnostic.py`, `scripts/loop_stats.py` (same-text map) |
| §5.4 | `scripts/fact_swap.py`, `scripts/fact_swap_ladder.py` |
| §5.5 | `scripts/dark_memory.py`, `scripts/fold_unlock.py` |
| §6.2 | `scripts/block_transplant.py` |
| §6.4 | `SWEEP=1 scripts/lp_port.py`; `DENSE=1` and `FOLLOWUP=1` to `3` for the dense fits and controls |
| §6.5 | `FOLLOWUP=3 LP_NTEST=1259 LP_NEXTRA=1 scripts/lp_port.py`; `scripts/subspace_loop.py`; `scripts/direction_transfer.py` |

</div>

## References

1. <a id="ref-conceptgate"></a>Pantha, N. (2026). [ConceptGate: Few-Shot Concept Reading and Steering in Frozen Language Models](/research/conceptgate/). Preprint, Zenodo. doi:10.5281/zenodo.24287378. [link](https://doi.org/10.5281/zenodo.24287378)
2. <a id="ref-sparks"></a>Takehi, R., Teoh, J., Zhang, A., &amp; Khattab, O. (2026). Sparks of Weight-Space Programming: LLMs can natively read &amp; write neural network weights. Blog post, MIT CSAIL, 2 Nov 2026. [link](https://rikiyat.github.io/blog/weight-space-programming/)
3. <a id="ref-barry"></a>Barry, N. (2026). Can a Linear Program Do Weight-Space Programming? Blog post, 9 Nov 2026. [link](https://nathan.rs/posts/weight-space-lp)
4. <a id="ref-actadd"></a>Turner, A. M., et al. (2023). Steering Language Models With Activation Engineering. arXiv:2308.10248. [link](https://arxiv.org/abs/2308.10248)
5. <a id="ref-prh"></a>Huh, M., Cheung, B., Wang, T., &amp; Isola, P. (2024). The Platonic Representation Hypothesis. ICML 2024. arXiv:2405.07987. [link](https://arxiv.org/abs/2405.07987)
6. <a id="ref-oozeer"></a>Oozeer, N., et al. (2025). Activation Space Interventions Can Be Transferred Between Large Language Models. arXiv:2503.04429. [link](https://arxiv.org/abs/2503.04429)
7. <a id="ref-trigger"></a>Lin, J. (2026). Hiding a Rule Inside Another Model's Weights. Blog post, 5 Nov 2026. [link](https://jonneslin.github.io/weight-space-trigger-en.html)
8. <a id="ref-cka"></a>Kornblith, S., Norouzi, M., Lee, H., &amp; Hinton, G. (2019). Similarity of Neural Network Representations Revisited. ICML 2019. arXiv:1905.00414. [link](https://arxiv.org/abs/1905.00414)
9. <a id="ref-stitching"></a>Bansal, Y., Nakkiran, P., &amp; Barak, B. (2021). Revisiting Model Stitching to Compare Neural Representations. NeurIPS 2021. arXiv:2106.07682. [link](https://arxiv.org/abs/2106.07682)
10. <a id="ref-slicegpt"></a>Ashkboos, S., et al. (2024). SliceGPT: Compress Large Language Models by Deleting Rows and Columns. ICLR 2024. arXiv:2401.15024. [link](https://arxiv.org/abs/2401.15024)
11. <a id="ref-platoskey"></a>Cheng, V., Liu, J., Yau, M., &amp; Ré, C. (2026). Plato's Key. Blog post, Hazy Research, Stanford, 25 Nov 2026. [link](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key)
12. <a id="ref-sinks"></a>Xiao, G., et al. (2024). Efficient Streaming Language Models with Attention Sinks. ICLR 2024. arXiv:2309.17453. [link](https://arxiv.org/abs/2309.17453)
13. <a id="ref-massive"></a>Sun, M., et al. (2024). Massive Activations in Large Language Models. COLM 2024. arXiv:2402.17762. [link](https://arxiv.org/abs/2402.17762)
14. <a id="ref-rome"></a>Meng, K., Bau, D., Andonian, A., &amp; Belinkov, Y. (2022). Locating and Editing Factual Associations in GPT. NeurIPS 2022. arXiv:2202.05262. [link](https://arxiv.org/abs/2202.05262)
15. <a id="ref-rebasin"></a>Ainsworth, S. K., Hayase, J., &amp; Srinivasa, S. (2023). Git Re-Basin: Merging Models modulo Permutation Symmetries. ICLR 2023. arXiv:2209.04836. [link](https://arxiv.org/abs/2209.04836)

## Citation

```bibtex
@misc{pantha2026weightmap,
  author       = {Pantha, Nishan},
  title        = {Weightmap: Training-Free Linear Maps Between Small and Large Language Models},
  year         = {2026},
  month        = nov,
  howpublished = {\url{https://nishparadox.com/research/weightmap/}},
  note         = {Technical report}
}
```

[^cw]: Cheng et al. published on 25 November 2026, while this report was being written. Our map, atlas and chain experiments were committed to the project repository on 7–8 November 2026 and the loop-transfer experiment on 11 November. The two projects are independent. Theirs covers larger models and a functional test we did not have; the fact-swap experiment in §5.4 was added afterwards and follows their protocol. The rotation map in §4.2, the solved-problem overlap in §5.2 and the controls in §5.3 and §6.4 were also added after that date.

{% raw %}
<script>
(function(){
"use strict";
var NS="http://www.w3.org/2000/svg";
function E(t,a,p,x){var e=document.createElementNS(NS,t);for(var k in a)e.setAttribute(k,a[k]);if(x!=null)e.textContent=x;if(p)p.appendChild(e);return e;}
function G(id){return document.getElementById(id);}
var tipEl=document.createElement("div");tipEl.className="wm-tip";tipEl.setAttribute("aria-hidden","true");document.body.appendChild(tipEl);
document.addEventListener("keydown",function(e){if(e.key==="Escape")tipEl.style.display="none";});
function S(id,w,h,label){var host=G(id);host.innerHTML="";tipEl.style.display="none";var s=E("svg",{viewBox:"0 0 "+w+" "+h,role:"group","aria-label":label});host.appendChild(s);return s;}
var INK={orange:"var(--wm-orange-ink)",red:"var(--wm-red-ink)",green:"var(--wm-green-ink)",grey:"var(--wm-grey-ink)"};
var C={blue:"var(--wm-blue)",orange:"var(--wm-orange)",red:"var(--wm-red)",green:"var(--wm-green)",grey:"var(--wm-grey)",rule:"var(--border,#ddd)",ink:"var(--title,#222)"};
function tip(el,text){
  el.setAttribute("tabindex","0");el.setAttribute("role","img");el.setAttribute("aria-label",text);
  el.addEventListener("keydown",function(e){if(e.key==="Escape")tipEl.style.display="none";});
  function show(x,y){tipEl.textContent=text;tipEl.style.display="block";var w=tipEl.offsetWidth;
    tipEl.style.left=Math.max(8,Math.min(document.documentElement.clientWidth-w-8,x-w/2))+"px";
    tipEl.style.top=(y+window.scrollY-tipEl.offsetHeight-12)+"px";}
  el.addEventListener("mousemove",function(e){show(e.clientX,e.clientY);});
  el.addEventListener("mouseleave",function(){tipEl.style.display="none";});
  el.addEventListener("focus",function(){var r=el.getBoundingClientRect();show(r.left+r.width/2,r.top);});
  el.addEventListener("blur",function(){tipEl.style.display="none";});
}
function seg(id,opts,cb,start){var host=G(id);host.innerHTML="";start=start||0;
  opts.forEach(function(o,i){var b=document.createElement("button");b.type="button";b.textContent=o;
    b.setAttribute("aria-pressed",i===start?"true":"false");
    b.addEventListener("click",function(){Array.prototype.forEach.call(host.children,function(c,j){c.setAttribute("aria-pressed",j===i?"true":"false");});cb(i);});
    host.appendChild(b);});}
function wilson(p,n){var z=1.96,c=(p+z*z/(2*n))/(1+z*z/n),h=z*Math.sqrt(p*(1-p)/n+z*z/(4*n*n))/(1+z*z/n);return[Math.max(0,c-h),Math.min(1,c+h)];}
function pct(v,d){return (v*100).toFixed(d==null?1:d)+"%";}

/* Horizontal bars with optional intervals. rows: {label,value,lo,hi,color,text,tip}; o: {min,max,ticks,unit,labelW,label,rowH} */
function hbar(id,rows,o){
  var W=680,lw=o.labelW||220,pw=W-lw-96,rh=o.rowH||30,top=8,H=top+rows.length*rh+26,s=S(id,W,H,o.label);
  function x(v){v=Math.max(o.min,Math.min(o.max,v));return lw+(v-o.min)/(o.max-o.min)*pw;}
  o.ticks.forEach(function(t){E("line",{x1:x(t),x2:x(t),y1:top,y2:H-22,stroke:C.rule},s);
    E("text",{x:x(t),y:H-7,"text-anchor":"middle","font-size":11,"class":"wm-mut"},s,t+(o.unit||""));});
  if(o.min<0)E("line",{x1:x(0),x2:x(0),y1:top,y2:H-22,stroke:"currentColor","stroke-width":1.2},s);
  if(o.ref!=null)E("line",{x1:x(o.ref),x2:x(o.ref),y1:top,y2:H-22,stroke:C.ink,"stroke-width":1.2,"stroke-dasharray":"5 4"},s);
  rows.forEach(function(r,i){var y=top+i*rh;
    if(r.gap)E("line",{x1:0,x2:W,y1:y,y2:y,stroke:C.rule},s);
    E("text",{x:lw-10,y:y+rh/2+4,"text-anchor":"end","font-size":12.5,"class":"wm-ink"},s,r.label);
    var x0=x(Math.max(0,o.min)),x1=x(r.value),bx=Math.min(x0,x1),bw=Math.max(1.5,Math.abs(x1-x0));
    var bar=E("rect",{x:bx,y:y+6,width:bw,height:rh-12,rx:2,fill:r.color},s);
    if(r.lo!=null){E("line",{x1:x(r.lo),x2:x(r.hi),y1:y+rh/2,y2:y+rh/2,stroke:C.ink,"stroke-width":1.3},s);
      [r.lo,r.hi].forEach(function(e){E("line",{x1:x(e),x2:x(e),y1:y+rh/2-4,y2:y+rh/2+4,stroke:C.ink,"stroke-width":1.3},s);});}
    var off=r.value<o.min||r.value>o.max, neg=r.value<0;
    var tx=neg?x0+6:Math.max(x1,r.hi!=null?x(r.hi):x1)+6;
    E("text",{x:tx,y:y+rh/2+4,"font-size":12,"font-weight":600,"class":"wm-ink"},s,r.text+(off?" (off scale)":""));
    if(r.tip)tip(bar,r.tip);});
}

/* ---------- Figure 1: the idea in four animated steps (schematic, not data) ---------- */
(function(){try{
  var host=G("wm-anim");if(!host)return;
  var W=680,H=310,STEPS=["Three spaces","Map","Chain","What crosses"];
  var TEXT=["Three models, three spaces. Each model arranges what it knows in its own way, so the three spaces look unrelated.",
    "A fitted map places the small model's space inside a region of the large model's. Whether it belongs there is what the experiments test.",
    "Maps chain. Going through the small model, the tiny model lands close to where a direct map between tiny and large puts it.",
    "What crosses the map: whole states, and some facts. A compact edit, such as one direction or a few neurons, does not. What only the large model has stays behind."];
  /* deterministic points */
  var seed=7;function rnd(){seed=(seed*1664525+1013904223)%4294967296;return seed/4294967296;}
  function inEl(p,c,rx,ry){var a=(p[0]-c[0])/rx,b=(p[1]-c[1])/ry;return a*a+b*b<=1;}
  function gen(n,c,rx,ry,exC,exRx,exRy){var out=[],guard=0;while(out.length<n&&guard++<5000){var p=[c[0]+(rnd()*2-1)*rx,c[1]+(rnd()*2-1)*ry];
      if(!inEl(p,c,rx*0.92,ry*0.92))continue;if(exC&&inEl(p,exC,exRx*1.25,exRy*1.25))continue;
      var ok=true;for(var i=0;i<out.length;i++){if(Math.hypot(out[i][0]-p[0],out[i][1]-p[1])<9){ok=false;break;}}if(ok)out.push(p);}return out;}
  var cS=[-40,20],cT=[-54,26],RL=[104,88],RS=[46,38],RT=[19,15];
  var pT=gen(4,cT,RT[0],RT[1]),pS=gen(9,cS,RS[0],RS[1],cT,RT[0],RT[1]),pL=gen(22,[0,0],RL[0],RL[1],cS,RS[0],RS[1]);
  var Lc=[520,150],homeS={c:[270,166],k:1.3,a:1.15},homeT={c:[92,168],k:2.1,a:-0.9};
  var inS={c:[Lc[0]+cS[0],Lc[1]+cS[1]],k:1,a:0};
  function tf(st,p,o){var x=p[0]-o[0],y=p[1]-o[1],ca=Math.cos(st.a),sa=Math.sin(st.a);return[st.c[0]+st.k*(ca*x-sa*y),st.c[1]+st.k*(sa*x+ca*y)];}
  var midT={c:tf(homeS,cT,cS),k:homeS.k,a:homeS.a},inT={c:[Lc[0]+cT[0],Lc[1]+cT[1]],k:1,a:0};
  var cur={S:homeS,T:homeT},start={S:homeS,T:homeT};
  function mix(A,B,t){return{c:[A.c[0]+(B.c[0]-A.c[0])*t,A.c[1]+(B.c[1]-A.c[1])*t],k:A.k+(B.k-A.k)*t,a:A.a+(B.a-A.a)*t};}
  function ease(t){t=Math.max(0,Math.min(1,t));return 1-Math.pow(1-t,3);}
  /* static scaffold */
  var s=S("wm-anim",W,H,"Animated schematic in four steps: three model spaces, mapping the small space into the large one, chaining maps, and what crosses the map");
  E("defs",{},s).innerHTML='<marker id="wm-an-ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M1,1 L9,5 L1,9" fill="none" stroke="var(--title,#222)" stroke-width="1.8"/></marker>';
  var gOut=E("g",{fill:"none","stroke-width":2.2},s);
  E("ellipse",{cx:Lc[0],cy:Lc[1],rx:RL[0],ry:RL[1],fill:C.blue,"fill-opacity":0.12,stroke:C.blue},gOut);
  var ghostS=E("ellipse",{rx:RS[0],ry:RS[1],fill:"none",stroke:C.orange,"stroke-dasharray":"6 5","stroke-width":1.6},gOut);
  var outS=E("ellipse",{rx:RS[0],ry:RS[1],fill:C.orange,"fill-opacity":0.16,stroke:C.orange},gOut);
  var ghostT=E("ellipse",{rx:RT[0],ry:RT[1],fill:"none",stroke:C.grey,"stroke-dasharray":"5 4","stroke-width":1.6},gOut);
  var directLine=E("line",{stroke:C.grey,"stroke-dasharray":"3 5","stroke-width":1.4},gOut);
  var outT=E("ellipse",{rx:RT[0],ry:RT[1],fill:C.grey,"fill-opacity":0.25,stroke:C.grey},gOut);
  var dL=pL.map(function(p){return E("circle",{cx:Lc[0]+p[0],cy:Lc[1]+p[1],r:4.2,fill:C.blue},s);});
  var dLin=pS.concat(pT).map(function(p){return E("circle",{cx:Lc[0]+p[0],cy:Lc[1]+p[1],r:4.2,fill:C.blue,"fill-opacity":0.45},s);});
  var dS=pS.concat(pT).map(function(){return E("circle",{r:4.4,fill:C.orange,stroke:"var(--bg2,#fff)","stroke-width":1},s);});
  var dT=pT.map(function(){return E("circle",{r:4.4,fill:"var(--title,#222)",stroke:"var(--bg2,#fff)","stroke-width":1},s);});
  function lab(t,col){return E("text",{"text-anchor":"middle","font-size":15,"font-weight":700,fill:col},s,t);}
  var lT=lab("tiny",INK.grey),lS=lab("small",INK.orange),lL=lab("large",C.blue);lL.setAttribute("x",Lc[0]);lL.setAttribute("y",Lc[1]-RL[1]-14);
  var note=E("text",{"text-anchor":"middle","font-size":13,"class":"wm-ink"},s,"");
  var note2=E("text",{"text-anchor":"middle","font-size":12.5,fill:INK.red},s,"");
  var note3=E("text",{"text-anchor":"middle","font-size":12,"class":"wm-mut"},s,"");
  /* step-4 travellers */
  var gArrow=E("g",{},s),arrow=E("line",{stroke:"var(--title,#222)","stroke-width":2.6,"marker-end":"url(#wm-an-ah)"},gArrow),
      arrowT=E("text",{"font-size":12.5,"class":"wm-ink"},gArrow,"a state, a fact"),arrowMark=E("text",{"font-size":18,"font-weight":700,fill:C.green},gArrow,""),blob=E("circle",{r:8,fill:C.blue,stroke:"var(--bg2,#fff)","stroke-width":1.5},gArrow);arrow.style.display="none";
  var gWire=E("g",{},s),NODES=[[0,-14],[-14,2],[14,2],[-7,16],[7,16]],SCR=[[12,10],[-4,-16],[-15,13],[16,-9],[1,3]],EDG=[[0,1],[0,2],[1,3],[2,4]];
  var wEdges=EDG.map(function(){return E("line",{stroke:"var(--title,#222)","stroke-width":1.6},gWire);}),wNodes=NODES.map(function(){return E("circle",{r:4,fill:"var(--bg2,#fff)",stroke:"var(--title,#222)","stroke-width":1.6},gWire);}),
      wireT=E("text",{"font-size":12.5,"class":"wm-ink"},gWire,"a compact edit"),wireMark=E("text",{"font-size":18,"font-weight":700,fill:C.red},gWire,"");
  function setEl(el,st){el.setAttribute("transform","translate("+st.c[0]+" "+st.c[1]+") rotate("+(st.a*180/Math.PI)+") scale("+st.k+")");el.setAttribute("stroke-width",2.2/st.k);}
  function bez(A,B,C2,u){var v=1-u;return[v*v*A[0]+2*v*u*C2[0]+u*u*B[0],v*v*A[1]+2*v*u*C2[1]+u*u*B[1]];}
  function show(el,on){el.style.display=on?"":"none";}
  function render(step,t){
    var e=ease(t),q=ease(t/0.4),sS,sT;
    function settle(h){return{c:h.c,k:h.k*(0.8+0.2*e),a:h.a-0.6*(1-e)};}   /* step 1: each space turns into its own orientation */
    if(step===0){sS=mix(start.S,settle(homeS),q);sT=mix(start.T,settle(homeT),q);}
    else if(step===1){sS=mix(start.S,inS,e);sT=mix(start.T,homeT,q);}
    else if(step===2){sS=mix(start.S,inS,q);sT=t<0.5?mix(start.T,midT,ease(t*2)):mix(midT,inT,ease(t*2-1));}
    else{sS=mix(start.S,homeS,q);sT=mix(start.T,homeT,q);}
    cur={S:sS,T:sT};
    setEl(outS,sS);setEl(outT,sT);
    pS.concat(pT).forEach(function(p,i){var q=tf(sS,p,cS);dS[i].setAttribute("cx",q[0]);dS[i].setAttribute("cy",q[1]);});
    pT.forEach(function(p,i){var q=tf(sT,p,cT);dT[i].setAttribute("cx",q[0]);dT[i].setAttribute("cy",q[1]);});
    lS.setAttribute("x",sS.c[0]);lS.setAttribute("y",sS.c[1]-RS[1]*sS.k-10);
    lT.setAttribute("x",sT.c[0]);lT.setAttribute("y",sT.c[1]-RT[1]*sT.k-10);
    var tinyFaded=step===1||step===3;[outT,lT].concat(dT).forEach(function(el){el.setAttribute("opacity",tinyFaded?0.3:1);});
    /* chain step: ghost of small at home, ghost of tiny going direct */
    show(ghostS,step===2);if(step===2){setEl(ghostS,homeS);ghostS.setAttribute("stroke-width",1.6/homeS.k);}
    show(ghostT,step===2);show(directLine,step===2);
    if(step===2){var g=mix(homeT,inT,e);setEl(ghostT,g);ghostT.setAttribute("stroke-width",1.6/g.k);
      directLine.setAttribute("x1",homeT.c[0]);directLine.setAttribute("y1",homeT.c[1]+RT[1]*homeT.k+8);directLine.setAttribute("x2",inT.c[0]);directLine.setAttribute("y2",inT.c[1]+RT[1]+6);}
    /* notes */
    note.textContent="";note2.textContent="";note3.textContent="";
    if(step===1&&t>0.85){note.textContent="the map places the small space inside the large one";note.setAttribute("x",470);note.setAttribute("y",Lc[1]+RL[1]+26);}
    if(step===2){note.textContent=t>0.9?"both routes end close together":(t<0.5?"tiny → small":"small → large");note.setAttribute("x",t>0.9?Lc[0]:(t<0.5?180:395));note.setAttribute("y",t>0.9?Lc[1]+RL[1]+26:Lc[1]+RL[1]+26);
      note3.textContent="direct route: tiny \u2192 large";note3.setAttribute("x",(homeT.c[0]+inT.c[0])/2-40);note3.setAttribute("y",homeT.c[1]+RT[1]*homeT.k+32);}
    /* what crosses */
    var on=step===3;show(gArrow,on);show(gWire,on);
    dL.forEach(function(d){d.setAttribute("fill",on?C.red:C.blue);});
    if(on){var u=ease(t/0.9),A=[Lc[0]-10,Lc[1]-40],B=[homeS.c[0]+34,homeS.c[1]-58],p=bez(A,B,[(A[0]+B[0])/2,24],u);
            blob.setAttribute("cx",p[0]);blob.setAttribute("cy",p[1]);arrowT.setAttribute("x",p[0]-40);arrowT.setAttribute("y",p[1]-22);arrowMark.textContent=u>=1?"✓":"";arrowMark.setAttribute("x",p[0]+58);arrowMark.setAttribute("y",p[1]-18);
      var A2=[Lc[0]-20,Lc[1]+44],B2=[homeS.c[0]+36,homeS.c[1]+62],q=bez(A2,B2,[(A2[0]+B2[0])/2,292],u);
      var pos=NODES.map(function(n,i){return[q[0]+n[0]+(SCR[i][0]-n[0])*u,q[1]+n[1]+(SCR[i][1]-n[1])*u];});
      wNodes.forEach(function(n,i){n.setAttribute("cx",pos[i][0]);n.setAttribute("cy",pos[i][1]);});
      wEdges.forEach(function(l,i){var a=pos[EDG[i][0]],b=pos[EDG[i][1]];l.setAttribute("x1",a[0]);l.setAttribute("y1",a[1]);l.setAttribute("x2",b[0]);l.setAttribute("y2",b[1]);});
      wireT.setAttribute("x",q[0]-104);wireT.setAttribute("y",q[1]+40);wireMark.textContent=u>=1?"✗":"";wireMark.setAttribute("x",q[0]-52);wireMark.setAttribute("y",q[1]+8);
      if(t>0.5){note2.textContent="only the large model has these: they stay";note2.setAttribute("x",Lc[0]);note2.setAttribute("y",Lc[1]+RL[1]+26);}}
  }
  /* controls and clock */
  var segHost=G("wm-anim-steps"),playBtn=G("wm-anim-play"),read=G("wm-anim-read"),step=0,t0=null,playing=true,visible=false,raf=null;
  var reduce=window.matchMedia&&window.matchMedia("(prefers-reduced-motion: reduce)").matches;if(reduce)playing=false;
  var DUR=[1200,1300,2000,1500],HOLD=2000;   /* motion per step in ms (the chain has two phases), then a pause to read */
  STEPS.forEach(function(name,i){var b=document.createElement("button");b.type="button";b.textContent=(i+1)+"  "+name;b.addEventListener("click",function(){go(i,true);});segHost.appendChild(b);});
  function mark(){Array.prototype.forEach.call(segHost.children,function(c,j){c.setAttribute("aria-pressed",j===step?"true":"false");});read.textContent=TEXT[step];
    playBtn.textContent=playing?"Pause":"Play";}
  function prog(p){Array.prototype.forEach.call(segHost.children,function(c,j){c.style.setProperty("--p",j===step?p:0);});}
  function go(i,manual){start=cur;step=i;t0=null;if(manual)playing=false;if(manual&&reduce){render(step,1);mark();return;}mark();if(!visible)render(step,1);kick();}
  function frame(now){raf=null;if(t0===null)t0=now;var ANIM=DUR[step],el=now-t0,t=Math.min(1,el/ANIM);render(step,t);
    prog(playing?Math.min(1,el/(ANIM+HOLD)):1);
    if(el>=ANIM+HOLD){if(playing){start=cur;step=(step+1)%STEPS.length;t0=null;mark();}else{return;}}
    if(visible&&(playing||t<1))raf=window.requestAnimationFrame(frame);}
  function kick(){if(raf===null&&visible)raf=window.requestAnimationFrame(frame);}
  playBtn.addEventListener("click",function(){playing=!playing;if(playing){start=cur;t0=null;}mark();if(playing)kick();});
  if("IntersectionObserver" in window){new IntersectionObserver(function(en){var was=visible;visible=en[0].isIntersecting;if(visible&&!was)t0=null;if(visible)kick();},{threshold:0.2}).observe(host);}else{visible=true;}
  render(0,reduce?1:0);mark();if(reduce){render(0,1);}else kick();
}catch(e){if(window.console)console.error(e);}})();

/* ---------- Figure 3: token alignment. Three precomputed texts; any text on request via transformers.js ---------- */
(function(){try{
  var D={"texts":["Tom has 3 apples and gives 2 to Maria.","The discriminant is 49, so x = 3.5 or x = -3.5.","Unbelievably, the Eiffel Tower was repainted in 1968."],"tok":{"Qwen2.5":[[[0,3],[3,7],[7,8],[8,9],[9,16],[16,20],[20,26],[26,27],[27,28],[28,31],[31,37],[37,38]],[[0,3],[3,13],[13,16],[16,19],[19,20],[20,21],[21,22],[22,23],[23,26],[26,28],[28,30],[30,31],[31,32],[32,33],[33,34],[34,37],[37,39],[39,41],[41,43],[43,44],[44,45],[45,46],[46,47]],[[0,2],[2,7],[7,12],[12,13],[13,17],[17,19],[19,22],[22,24],[24,30],[30,34],[34,38],[38,44],[44,47],[47,48],[48,49],[49,50],[50,51],[51,52],[52,53]]],"SmolLM2":[[[0,3],[3,7],[7,8],[8,9],[9,16],[16,20],[20,26],[26,27],[27,28],[28,31],[31,37],[37,38]],[[0,3],[3,11],[11,16],[16,19],[19,20],[20,21],[21,22],[22,23],[23,26],[26,28],[28,30],[30,31],[31,32],[32,33],[33,34],[34,37],[37,39],[39,41],[41,43],[43,44],[44,45],[45,46],[46,47]],[[0,2],[2,7],[7,8],[8,12],[12,13],[13,17],[17,19],[19,24],[24,30],[30,34],[34,38],[38,44],[44,47],[47,48],[48,49],[49,50],[50,51],[51,52],[52,53]]],"Gemma-3":[[[0,3],[3,7],[7,8],[8,9],[9,16],[16,20],[20,26],[26,27],[27,28],[28,31],[31,37],[37,38]],[[0,3],[3,16],[16,19],[19,20],[20,21],[21,22],[22,23],[23,26],[26,28],[28,30],[30,31],[31,32],[32,33],[33,34],[34,37],[37,39],[39,41],[41,43],[43,44],[44,45],[45,46],[46,47]],[[0,2],[2,5],[5,8],[8,12],[12,13],[13,17],[17,24],[24,30],[30,34],[34,38],[38,44],[44,47],[47,48],[48,49],[49,50],[50,51],[51,52],[52,53]]]}};
  var REPO={"Qwen2.5":"Qwen/Qwen2.5-0.5B-Instruct","SmolLM2":"HuggingFaceTB/SmolLM2-135M","Gemma-3":"onnx-community/gemma-3-270m-it-ONNX"};
  var PAIRS=[["Qwen2.5","SmolLM2"],["Qwen2.5","Gemma-3"],["SmolLM2","Gemma-3"]],OWN=D.texts.length,ti=1,pi=0;
  var own=G("wm-al-own"),inp=G("wm-al-input"),btn=G("wm-al-run"),read=G("wm-align-read"),prog=G("wm-al-prog"),bar=prog.firstElementChild;
  var lib=null,libP=null,cache={},files={},shown=0;
  function say(t){if(ti===OWN)read.textContent=t;}
  function mb(n){return (n/1048576).toFixed(1)+" MB";}
  function render(text,A,Bn,ta,tb,nA,nB,note){
    var W=680,H=190,L=86,cw=(W-L-8)/Math.max(53,text.length),s=S("wm-align",W,H,"Two tokenizations of the same text with aligned token ends marked");
    function X(c){return L+c*cw;}
    var ea={},eb={};ta.forEach(function(t){ea[t[1]]=1;});tb.forEach(function(t){eb[t[1]]=1;});
    function row(toks,y,name,other,col){E("text",{x:L-10,y:y+19,"text-anchor":"end","font-size":12.5,"font-weight":600,"class":"wm-ink"},s,name);
      toks.forEach(function(t){var str=text.slice(t[0],t[1]).replace(/ /g,"␣");
        var r=E("rect",{x:X(t[0])+1,y:y,width:Math.max(3,(t[1]-t[0])*cw-2),height:28,rx:3,fill:col,"fill-opacity":0.18,stroke:col,"stroke-width":1.2},s);
        tip(r,name+' token "'+str+'" ends at character '+t[1]+(other[t[1]]?": aligned":": not aligned, skipped"));
        if((t[1]-t[0])*cw>str.length*6.4)E("text",{x:(X(t[0])+X(t[1]))/2,y:y+18,"text-anchor":"middle","font-size":11,"font-family":"ui-monospace,Menlo,monospace","class":"wm-ink","pointer-events":"none"},s,str);});}
    row(ta,34,A,eb,C.blue);row(tb,118,Bn,ea,C.orange);
    var n=0,all={};Object.keys(ea).forEach(function(e){all[e]=1;});Object.keys(eb).forEach(function(e){all[e]=1;});
    Object.keys(all).forEach(function(e){var x=X(+e);if(ea[e]&&eb[e]){n++;E("line",{x1:x,x2:x,y1:64,y2:116,stroke:C.green,"stroke-width":2},s);}
      else{var y=ea[e]?64:104;E("line",{x1:x,x2:x,y1:y,y2:y+12,stroke:C.red,"stroke-width":2.5},s);}});
    E("text",{x:L,y:172,"font-size":11,"class":"wm-mut"},s,"character 0");E("text",{x:X(text.length),y:172,"text-anchor":"end","font-size":11,"class":"wm-mut"},s,"character "+text.length);
    read.innerHTML=A+": <b>"+nA+"</b> tokens &nbsp;·&nbsp; "+Bn+": <b>"+nB+"</b> tokens &nbsp;·&nbsp; aligned positions: <b>"+n+"</b>"+(note||"");}
  /* --- live path --- */
  function progress(on){prog.hidden=!on||ti!==OWN;if(on){files={};shown=0;prog.classList.add("wm-ind");bar.style.width="";prog.removeAttribute("aria-valuenow");}}
  function onProgress(name){return function(d){if(!d||!d.file)return;var k=name+"/"+d.file;
    if(d.status==="progress"&&d.total>200000){files[k]=[d.loaded||0,d.total];}   /* vocabulary files only; configs are a few KB */
    else if(d.status==="done"&&files[k]){files[k][0]=files[k][1];}
    var l=0,t=0;for(var f in files){l+=files[f][0];t+=files[f][1];}
    if(t>0){var pc=Math.max(shown,Math.min(100,Math.round(l/t*100)));shown=pc;prog.classList.remove("wm-ind");bar.style.width=pc+"%";prog.setAttribute("aria-valuenow",pc);
      say("Downloading tokenizers: "+mb(l)+" of "+mb(t)+" ("+pc+"%)");}};}
  var pending={};
  async function tok(name){if(cache[name])return cache[name];
    if(!lib){say("Loading transformers.js…");libP=libP||import("https://cdn.jsdelivr.net/npm/@huggingface/transformers@4.3.2");try{lib=await libP;}catch(e){libP=null;throw e;}}
    pending[name]=pending[name]||lib.AutoTokenizer.from_pretrained(REPO[name],{progress_callback:onProgress(name)});
    try{cache[name]=await pending[name];}catch(e){pending[name]=null;throw e;}
    return cache[name];}
  /* character offsets: decode the first i+1 tokens and measure how much of the text they cover */
  function spans(tk,text){var ids=Array.from(tk.encode(text,{add_special_tokens:false})).map(Number),out=[],prev=0;
    for(var i=0;i<ids.length;i++){var p=tk.decode(ids.slice(0,i+1),{skip_special_tokens:true,clean_up_tokenization_spaces:false});
      if(p.length>prev&&text.slice(0,p.length)===p){out.push([prev,p.length]);prev=p.length;}}
    return {spans:out,n:ids.length,ok:prev===text.length};}
  function ready(){return cache[PAIRS[pi][0]]&&cache[PAIRS[pi][1]];}
  function label(){btn.textContent=ready()?"Run":"Load tokenizers and run";}
  async function runOwn(){if(btn.disabled)return;var text=inp.value.slice(0,120);if(!text.trim()){say("Enter some text first.");return;}
    var A=PAIRS[pi][0],Bn=PAIRS[pi][1];btn.disabled=true;if(!ready()){progress(true);say("Loading "+A+" and "+Bn+" tokenizers…");}
    try{var both=await Promise.all([tok(A),tok(Bn)]),ra=spans(both[0],text),rb=spans(both[1],text);
      if(ti===OWN&&PAIRS[pi][0]===A&&PAIRS[pi][1]===Bn)render(text,A,Bn,ra.spans,rb.spans,ra.n,rb.n,(ra.ok&&rb.ok)?"":" &nbsp;·&nbsp; some characters could not be mapped back to the text and are not drawn");}
    catch(e){say("Could not load the tokenizers ("+(e&&e.message?e.message:e)+"). The sample texts use the same tokenizers.");}
    progress(false);btn.disabled=false;label();}
  function draw(){var A=PAIRS[pi][0],Bn=PAIRS[pi][1];own.hidden=ti!==OWN;if(ti!==OWN)prog.hidden=true;
    if(ti!==OWN){var ta=D.tok[A][ti],tb=D.tok[Bn][ti];render(D.texts[ti],A,Bn,ta,tb,ta.length,tb.length);return;}
    label();
    if(ready())runOwn();
    else{G("wm-align").innerHTML="";say("Nothing has been downloaded yet. Press the button to fetch the "+A+" and "+Bn+" tokenizers and tokenize your text.");}}
  btn.addEventListener("click",runOwn);
  inp.addEventListener("keydown",function(e){if(e.key==="Enter"){e.preventDefault();runOwn();}});
  seg("wm-al-text",D.texts.map(function(t,i){return "Text "+(i+1);}).concat(["Your own text"]),function(i){ti=i;draw();},1);
  seg("wm-al-pair",PAIRS.map(function(p){return p[0]+" ↔ "+p[1];}),function(i){pi=i;draw();});
  draw();
}catch(e){if(window.console)console.error(e);}})();

/* ---------- Figure 1: where R² comes from ---------- */
(function(){try{
  var rows=["Qwen-1.5B → Qwen-0.5B · layer 9","Qwen-1.5B → Qwen-0.5B · layer 14","Qwen-1.5B → SmolLM2-135M · layer 12","Qwen-1.5B → SmolLM2-135M · layer 17","Qwen-3B → Qwen-0.5B · layer 9","Qwen-3B → Qwen-0.5B · layer 14","Qwen-3B → SmolLM2-135M · layer 12","Qwen-3B → SmolLM2-135M · layer 17","Qwen-3B → Qwen-1.5B · layer 11","Qwen-3B → Qwen-1.5B · layer 16"];
  var D=[{emb:[0.4192,0.3464,0.5942,0.4888,0.4263,0.3507,0.6034,0.4952,0.393,0.3498],full:[0.6514,0.6405,0.7265,0.6643,0.6485,0.6248,0.7441,0.6918,0.639,0.6248],rnd:[0.3439,0.2782,0.488,0.4008,0.3541,0.2848,0.5005,0.409,0.3236,0.2858]},
         {emb:[0.2534,0.1903,0.3864,0.3029,0.2566,0.1921,0.3894,0.3055,0.2194,0.1831],full:[0.5544,0.5568,0.5621,0.5273,0.5468,0.5225,0.5802,0.5389,0.5305,0.5076],rnd:[0.1638,0.1143,0.2357,0.184,0.1707,0.12,0.2438,0.191,0.1375,0.1072]}];
  function draw(m){var d=D[m],W=680,lw=262,pw=318,rh=30,top=8,H=top+rows.length*rh+26,s=S("wm-map",W,H,"Stacked bars of R squared: token identity and the part added by the trained model");
    function x(v){return lw+v/0.8*pw;}
    [0,0.2,0.4,0.6,0.8].forEach(function(t){E("line",{x1:x(t),x2:x(t),y1:top,y2:H-22,stroke:C.rule},s);E("text",{x:x(t),y:H-7,"text-anchor":"middle","font-size":11,"class":"wm-mut"},s,t.toFixed(1));});
    E("line",{x1:8,x2:W-8,y1:top+4*rh,y2:top+4*rh,stroke:C.rule,"stroke-dasharray":"3 3"},s);
    rows.forEach(function(r,i){var y=top+i*rh,e=d.emb[i],f=d.full[i],rn=d.rnd[i];
      E("text",{x:lw-10,y:y+rh/2+4,"text-anchor":"end","font-size":12.5,"class":"wm-ink"},s,r);
      tip(E("rect",{x:x(0),y:y+8,width:x(e)-x(0),height:rh-16,rx:2,fill:C.grey},s),"Token identity only: R² "+e.toFixed(3)+" ("+Math.round(e/f*100)+"% of the total)");
      tip(E("rect",{x:x(e),y:y+8,width:x(f)-x(e),height:rh-16,rx:2,fill:C.blue},s),"Added by the trained model: +"+(f-e).toFixed(3)+" (total "+f.toFixed(3)+")");
      tip(E("rect",{x:x(rn)-2,y:y+3,width:4,height:rh-6,fill:C.red},s),"Untrained copy of L, best layer: R² "+rn.toFixed(3));
      E("text",{x:x(f)+6,y:y+rh/2+4,"font-size":12,"font-weight":600,"class":"wm-ink"},s,f.toFixed(2)+"  (+"+(f-e).toFixed(2)+")");});}
  seg("wm-map-seg",["Ridge","Rotation + scale"],draw);draw(0);
}catch(e){if(window.console)console.error(e);}})();

/* ---------- Figure 2: variance split simulator ---------- */
(function(){try{
  var presets=[["Qwen-0.5B L9",0.4192,0.6514],["Qwen-0.5B L14",0.3464,0.6405],["SmolLM2 L12",0.5942,0.7265],["SmolLM2 L17",0.4888,0.6643]];
  var tI=G("wm-sim-t"),cI=G("wm-sim-c");
  function draw(){var t=+tI.value,c=Math.min(+cI.value,1-t);cI.value=c;var p=1-t-c;
    G("wm-sim-tv").textContent=t.toFixed(2);G("wm-sim-cv").textContent=c.toFixed(2);
    var W=680,H=74,s=S("wm-sim",W,H,"Variance of a state split into token identity, shared context and private parts"),x0=10,pw=W-20;
    var parts=[[t,C.grey,"token identity"],[c,C.blue,"shared context"],[p,C.rule,"private to this model"]],x=x0;
    parts.forEach(function(q){var w=q[0]*pw;if(w>0.5){E("rect",{x:x,y:10,width:w,height:34,fill:q[1]},s);
      if(w>96)E("text",{x:x+w/2,y:32,"text-anchor":"middle","font-size":12,"font-weight":600,fill:q[2]==="private to this model"?"var(--title,#222)":"#fff"},s,q[2]);}x+=w;});
    E("line",{x1:x0,x2:x0+(t+c)*pw,y1:56,y2:56,stroke:C.ink,"stroke-width":1.5},s);
    E("text",{x:x0,y:70,"font-size":11.5,"class":"wm-mut"},s,"what a perfect linear map explains");
    G("wm-sim-read").innerHTML="headline R² ≈ <b>"+(t+c).toFixed(2)+"</b> &nbsp;·&nbsp; embedding-only R² ≈ <b>"+t.toFixed(2)+"</b> &nbsp;·&nbsp; token identity is <b>"+((t+c)>0?Math.round(t/(t+c)*100):0)+"%</b> of the headline";}
  tI.addEventListener("input",draw);cI.addEventListener("input",draw);
  seg("wm-sim-seg",presets.map(function(p){return p[0];}),function(i){tI.value=presets[i][1];cI.value=presets[i][2]-presets[i][1];draw();});
  draw();
}catch(e){if(window.console)console.error(e);}})();

/* ---------- Figure 3: atlas ---------- */
(function(){try{
  var SETS=[{L:"Qwen-1.5B",pts:[["Qwen2.5-0.5B",0.2216,0.6046],["SmolLM2-360M",0.466,0.5665],["SmolLM2-135M",0.5883,0.5444],["Gemma-3-270M",0.5505,0.51],["Pythia-160M",1.0123,0.4508]]},
            {L:"Qwen-3B",pts:[["Qwen2.5-1.5B",0.171,0.5963],["Qwen2.5-0.5B",0.2216,0.5527],["SmolLM2-360M",0.466,0.5403],["SmolLM2-135M",0.5883,0.5314],["Gemma-3-270M",0.5505,0.4803],["Pythia-160M",1.0123,0.4756]]}];
  function draw(k){var pts=SETS[k].pts;
  var W=680,H=320,L=64,R=30,T=14,B=48,s=S("wm-atlas",W,H,"Scatter: small-model capability against map quality, into "+SETS[k].L);
  function x(v){return L+(v-0.1)/1.0*(W-L-R);}function y(v){return T+(0.65-v)/0.23*(H-T-B);}
  [0.2,0.4,0.6,0.8,1.0].forEach(function(t){E("line",{x1:x(t),x2:x(t),y1:T,y2:H-B,stroke:C.rule},s);E("text",{x:x(t),y:H-B+16,"text-anchor":"middle","font-size":11,"class":"wm-mut"},s,t.toFixed(1));});
  [0.45,0.5,0.55,0.6,0.65].forEach(function(t){E("line",{x1:L,x2:W-R,y1:y(t),y2:y(t),stroke:C.rule},s);E("text",{x:L-8,y:y(t)+4,"text-anchor":"end","font-size":11,"class":"wm-mut"},s,t.toFixed(2));});
  E("text",{x:(L+W-R)/2,y:H-8,"text-anchor":"middle","font-size":12,"class":"wm-mut"},s,"bits per byte on the same text (lower = more capable)");
  E("text",{x:16,y:(T+H-B)/2,"text-anchor":"middle","font-size":12,"class":"wm-mut",transform:"rotate(-90 16 "+(T+H-B)/2+")"},s,"R² predicting "+SETS[k].L);
  pts.forEach(function(p){var c=E("circle",{cx:x(p[1]),cy:y(p[2]),r:7,fill:C.blue,stroke:"var(--bg2,#fff)","stroke-width":1.5},s);
    tip(c,p[0]+": "+p[1].toFixed(3)+" bits/byte, R² "+p[2].toFixed(3));
    var right=p[1]<0.9;E("text",{x:x(p[1])+(right?11:-11),y:y(p[2])+(p[0]==="Gemma-3-270M"?16:-8),"text-anchor":right?"start":"end","font-size":12,"class":"wm-ink"},s,p[0]);});}
  seg("wm-atlas-seg",["Into Qwen-1.5B","Into Qwen-3B"],draw);draw(0);
}catch(e){if(window.console)console.error(e);}})();

/* ---------- Figure 4: chains ---------- */
(function(){try{
  var r2=[["3B → 0.5B  direct",0.6308,C.blue,1],["composed via 1.5B",0.6337,C.orange],["product of steps",0.6346*0.6452,C.grey],
          ["3B → 360M  direct",0.6501,C.blue,1],["composed via 1.5B, 0.5B",0.6233,C.orange],["product of steps",0.6346*0.6452*0.6465,C.grey],
          ["3B → 135M  direct",0.6569,C.blue,1],["composed via 1.5B, 0.5B, 360M",0.6147,C.orange],["product of steps",0.6346*0.6452*0.6465*0.7301,C.grey],
          ["1.5B → 360M  direct",0.6526,C.blue,1],["composed via 0.5B",0.6366,C.orange],["product of steps",0.6452*0.6465,C.grey],
          ["0.5B → 135M  direct",0.6573,C.blue,1],["composed via 360M",0.6491,C.orange],["product of steps",0.6465*0.7301,C.grey],
          ["1.5B → 135M  direct",0.6592,C.blue,1],["composed via 0.5B, 360M",0.6293,C.orange],["product of steps",0.6452*0.6465*0.7301,C.grey]];
  var sw=[["own state (ceiling)",0.3023,C.grey],["ridge, direct",0.2209,C.blue,1],["ridge, composed (3 steps)",0.1163,C.orange],["rotation, direct",0.2093,C.blue,1],["rotation, composed (3 steps)",0.1628,C.orange]];
  function draw(m){
    if(m===0)hbar("wm-chain",r2.map(function(r,i){return{label:r[0],value:r[1],color:r[2],gap:r[3]&&i>0,text:r[1].toFixed(2),tip:r[0].trim()+": R² "+r[1].toFixed(3)};}),
      {min:0,max:0.8,ticks:[0,0.2,0.4,0.6,0.8],labelW:215,rowH:24,label:"Direct versus composed maps, held-out R squared"});
    else hbar("wm-chain",sw.map(function(r,i){var ci=wilson(r[1],86);return{label:r[0],value:r[1]*100,lo:ci[0]*100,hi:ci[1]*100,color:r[2],gap:r[3]&&i>0,text:pct(r[1]),tip:r[0]+": "+pct(r[1])+" of 86 facts, 95% interval "+pct(ci[0])+" to "+pct(ci[1])};}),
      {min:0,max:50,ticks:[0,10,20,30,40,50],unit:"%",labelW:200,label:"Fact swap Qwen-1.5B to SmolLM2-135M, direct versus composed maps"});}
  seg("wm-chain-seg",["Prediction (R²)","Behaviour (fact swap, 1.5B → 135M)"],draw);draw(0);
}catch(e){if(window.console)console.error(e);}})();

/* ---------- Figure 5: who solves what ---------- */
(function(){try{
  var P=[{T:1,S:6,L:35,TS:0,TL:0,SL:24,TSL:4,none:80,n:150},{T:10,S:9,L:18,TS:6,TL:5,SL:12,TSL:13,none:327,n:400},
         {q:1,T:2,S:6,L:16,TS:5,TL:3,SL:26,TSL:21,none:71,n:150},{q:1,T:8,S:14,L:28,TS:2,TL:7,SL:9,TSL:23,none:309,n:400}];
  var NAMES=[{T:"tiny (SmolLM2-135M)",S:"small (Qwen-0.5B)",L:"large (Qwen-1.5B)"},{T:"Qwen-0.5B",S:"Qwen-1.5B",L:"Qwen-3B"}],SHORT=[{T:"tiny",S:"small",L:"large"},{T:"0.5B",S:"1.5B",L:"3B"}];
  var K=11.5,U=Math.PI*K*K,COL={T:C.grey,S:C.orange,L:C.blue},NAME=NAMES[0],SH=SHORT[0];
  function lens(a,b,d){if(d>=a+b)return 0;if(d<=Math.abs(a-b))return Math.PI*Math.min(a,b)*Math.min(a,b);
    var p=a*a*Math.acos((d*d+a*a-b*b)/(2*d*a)),q=b*b*Math.acos((d*d+b*b-a*a)/(2*d*b));
    return p+q-0.5*Math.sqrt((-d+a+b)*(d+a-b)*(d-a+b)*(d+a+b));}
  function dist(a,b,n){var g=U*n,lo=Math.abs(a-b),hi=a+b;for(var i=0;i<60;i++){var m=(lo+hi)/2;if(lens(a,b,m)>g)lo=m;else hi=m;}return(lo+hi)/2;}
  function draw(k){var r=P[k],W=680,H=300,s=S("wm-venn",W,H,"Area-proportional Venn diagram of problems solved by three models of different size");NAME=NAMES[r.q||0];SH=SHORT[r.q||0];
    var n={T:r.T+r.TS+r.TL+r.TSL,S:r.S+r.TS+r.SL+r.TSL,L:r.L+r.TL+r.SL+r.TSL},R={T:K*Math.sqrt(n.T),S:K*Math.sqrt(n.S),L:K*Math.sqrt(n.L)};
    var dSL=dist(R.S,R.L,r.SL+r.TSL),dTS=dist(R.T,R.S,r.TS+r.TSL),dTL=dist(R.T,R.L,r.TL+r.TSL);
    var xT=(dTS*dTS-dTL*dTL+dSL*dSL)/(2*dSL),yT=-Math.sqrt(Math.max(0,dTS*dTS-xT*xT)),c={S:[0,0],L:[dSL,0],T:[xT,yT]},ks=["L","S","T"];
    var minx=Math.min.apply(null,ks.map(function(q){return c[q][0]-R[q];})),maxx=Math.max.apply(null,ks.map(function(q){return c[q][0]+R[q];}));
    var miny=Math.min.apply(null,ks.map(function(q){return c[q][1]-R[q];})),maxy=Math.max.apply(null,ks.map(function(q){return c[q][1]+R[q];}));
    var ox=215-(minx+maxx)/2,oy=150-(miny+maxy)/2;
    ks.forEach(function(q){var el=E("circle",{cx:ox+c[q][0],cy:oy+c[q][1],r:R[q],fill:COL[q],"fill-opacity":q==="T"?0.4:0.2,stroke:COL[q],"stroke-width":2},s);
      tip(el,NAME[q]+": "+n[q]+" of "+r.n+" solved ("+pct(n[q]/r.n)+")");});
    var ANG={L:-40,S:140,T:-130};
    ks.forEach(function(q){var a=ANG[q]*Math.PI/180,vx=Math.cos(a),vy=Math.sin(a);
      E("text",{x:ox+c[q][0]+vx*(R[q]+8),y:oy+c[q][1]+vy*(R[q]+8)+4,"text-anchor":vx<0?"end":"start","font-size":12,"font-weight":600,fill:COL[q]},s,SH[q]);});
    var rows=[[SH.T+" / "+SH.S+" / "+SH.L+" solved",n.T+" / "+n.S+" / "+n.L],["all three",r.TSL],[SH.S+" + "+SH.L+" only",r.SL],[SH.T+" + "+SH.S+" only",r.TS],[SH.T+" + "+SH.L+" only",r.TL],[SH.T+" only",r.T],[SH.S+" only",r.S],[SH.L+" only",r.L],["none",r.none]];
    rows.forEach(function(q,i){var y=44+i*26;E("text",{x:440,y:y,"font-size":12.5,"class":i===0?"wm-ink":"wm-mut"},s,q[0]);
      E("text",{x:670,y:y,"text-anchor":"end","font-size":13,"font-weight":600,"class":"wm-ink"},s,q[1]);
      E("line",{x1:440,x2:670,y1:y+8,y2:y+8,stroke:C.rule},s);});}
  seg("wm-venn-seg",["MATH (150 problems)","Natural Questions (400)","MATH: 0.5B, 1.5B, 3B","Natural Questions: 0.5B, 1.5B, 3B"],draw);draw(0);
}catch(e){if(window.console)console.error(e);}})();

/* ---------- Figure 6: loops ---------- */
try{hbar("wm-loops",[["no edit",0.21,15.9,27.2,C.grey],["S's own direction",0.05,2.7,9.0,C.blue],["L's direction, map fitted on the looping texts",0.11,7.4,16.1,C.orange],["L's direction, independent map",0.185,13.7,24.5,C.green],["L's input embeddings only, independent map",0.265,20.9,33.0,"var(--wm-purple)"],["random direction",0.235,18.2,29.8,C.red]].map(function(r){
  return{label:r[0],value:r[1]*100,lo:r[2],hi:r[3],color:r[4],text:pct(r[1]),tip:r[0]+": "+pct(r[1])+" of 200 problems loop; 95% interval "+r[2]+"% to "+r[3]+"%"};}),
  {min:0,max:50,ticks:[0,10,20,30,40,50],unit:"%",labelW:300,ref:21,label:"Loop rate after steering against each direction; the dashed line marks no edit"});}catch(e){if(window.console)console.error(e);}

/* Line chart over ordered categories. xl: x labels; series: {color,dash,dx,pts:[{y,lo,hi,hollow,tip}]}; o: {min,max,ticks,fmt,ref,xlabel,label,h} */
function lines(id,xl,series,o){
  var W=680,H=o.h||270,l=58,r=W-24,top=12,bot=H-(o.xlabel?44:26),s=S(id,W,H,o.label);
  function X(i){return l+34+i*(r-l-68)/(xl.length-1);}
  function Y(v){return bot-(v-o.min)/(o.max-o.min)*(bot-top);}
  o.ticks.forEach(function(t){E("line",{x1:l,x2:r,y1:Y(t),y2:Y(t),stroke:C.rule},s);E("text",{x:l-8,y:Y(t)+4,"text-anchor":"end","font-size":11,"class":"wm-mut"},s,o.fmt(t));});
  xl.forEach(function(t,i){E("text",{x:X(i),y:bot+17,"text-anchor":"middle","font-size":11.5,"class":"wm-mut"},s,t);});
  if(o.xlabel)E("text",{x:(l+r)/2,y:H-5,"text-anchor":"middle","font-size":11.5,"class":"wm-mut"},s,o.xlabel);
  if(o.ref!=null)E("line",{x1:l,x2:r,y1:Y(o.ref),y2:Y(o.ref),stroke:C.ink,"stroke-width":1.2,"stroke-dasharray":o.refDash||"5 4"},s);
  series.forEach(function(q){var dx=q.dx||0,d="";
    q.pts.forEach(function(p,i){d+=(i?"L":"M")+(X(i)+dx).toFixed(1)+","+Y(p.y).toFixed(1);});
    var a={d:d,fill:"none",stroke:q.color,"stroke-width":2};if(q.dash)a["stroke-dasharray"]=q.dash;E("path",a,s);
    q.pts.forEach(function(p,i){var cx=X(i)+dx;
      if(p.lo!=null){E("line",{x1:cx,x2:cx,y1:Y(p.lo),y2:Y(p.hi),stroke:q.color,"stroke-width":1.3},s);
        [p.lo,p.hi].forEach(function(e){E("line",{x1:cx-4,x2:cx+4,y1:Y(e),y2:Y(e),stroke:q.color,"stroke-width":1.3},s);});}
      var c=E("circle",{cx:cx,cy:Y(p.y),r:4.5,fill:p.hollow?"var(--bg2,#f6f5ef)":q.color,stroke:q.color,"stroke-width":2},s);
      if(p.tip)tip(c,p.tip);});});
}
/* Points with intervals around zero. rows: {label,v,lo,hi,color,text,gap,tip}; o: {min,max,ticks,labelW,label} */
function forest(id,rows,o){
  var W=680,lw=o.labelW||240,tw=150,pw=W-lw-tw,rh=36,top=8,H=top+rows.length*rh+26,s=S(id,W,H,o.label);
  function x(v){return lw+(v-o.min)/(o.max-o.min)*pw;}
  o.ticks.forEach(function(t){E("line",{x1:x(t),x2:x(t),y1:top,y2:H-22,stroke:C.rule},s);
    E("text",{x:x(t),y:H-7,"text-anchor":"middle","font-size":11,"class":"wm-mut"},s,(t>0?"+":"")+t);});
  E("line",{x1:x(0),x2:x(0),y1:top,y2:H-22,stroke:C.ink,"stroke-width":1.3},s);
  rows.forEach(function(r,i){var y=top+i*rh,cy=y+rh/2;
    if(r.gap)E("line",{x1:8,x2:W-8,y1:y,y2:y,stroke:C.rule,"stroke-dasharray":"3 3"},s);
    E("text",{x:lw-12,y:cy+4,"text-anchor":"end","font-size":12.5,"class":"wm-ink"},s,r.label);
    E("line",{x1:x(r.lo),x2:x(r.hi),y1:cy,y2:cy,stroke:C.ink,"stroke-width":1.4},s);
    [r.lo,r.hi].forEach(function(e){E("line",{x1:x(e),x2:x(e),y1:cy-5,y2:cy+5,stroke:C.ink,"stroke-width":1.4},s);});
    var c=E("circle",{cx:x(r.v),cy:cy,r:6,fill:r.color,stroke:"var(--bg2,#f6f5ef)","stroke-width":1.5},s);
    E("text",{x:lw+pw+12,y:cy+4,"font-size":12,"font-weight":600,"class":"wm-ink"},s,r.text);
    if(r.tip)tip(c,r.tip);});
}

/* ---------- Width control: gap between the two map directions ---------- */
(function(){try{
  if(!G("wm-width"))return;
  var ks=["k = 64","k = 256","k = 512","k = 896","full width"];
  var P=[["Qwen-1.5B and Qwen-0.5B, layer 9",C.blue,null,[[0.805,0.802],[0.722,0.721],[0.691,0.679],[0.668,0.635],[0.652,0.597]]],
         ["Qwen-1.5B and Qwen-0.5B, layer 14",C.blue,"6 4",[[0.836,0.836],[0.733,0.739],[0.687,0.687],[0.652,0.639],[0.638,0.603]]],
         ["Qwen-3B and Qwen-0.5B, layer 9",C.orange,null,[[0.786,0.787],[0.703,0.712],[0.676,0.670],[0.658,0.625],[0.649,0.570]]],
         ["Qwen-3B and Qwen-0.5B, layer 14",C.orange,"6 4",[[0.800,0.794],[0.706,0.710],[0.662,0.653],[0.628,0.596],[0.625,0.521]]],
         ["Qwen-3B and Qwen-1.5B, layer 11",C.green,null,[[0.820,0.823],[0.742,0.749],[0.712,0.716],[0.684,0.678],[0.639,0.607]]],
         ["Qwen-3B and Qwen-1.5B, layer 16",C.green,"6 4",[[0.833,0.826],[0.741,0.740],[0.701,0.695],[0.664,0.648],[0.625,0.580]]]];
  lines("wm-width",ks,P.map(function(q){return{color:q[1],dash:q[2],pts:q[3].map(function(v,i){var g=v[0]-v[1];
    return{y:g,tip:q[0]+", "+ks[i]+": L → S "+v[0].toFixed(3)+", S → L "+v[1].toFixed(3)+", gap "+(g>=0?"+":"−")+Math.abs(g).toFixed(3)};})};}),
    {min:-0.02,max:0.12,ticks:[0,0.04,0.08,0.12],fmt:function(t){return t.toFixed(2);},ref:0,refDash:"none",xlabel:"dimensions kept in both models",h:260,
     label:"Gap between the two map directions against the number of dimensions kept"});
}catch(e){if(window.console)console.error(e);}})();

/* ---------- Neurons: best single partner against all units ---------- */
try{if(G("wm-neuron")){var NR=[["Qwen-0.5B, MLP neurons",0.020,0.137,6.8],["Qwen-0.5B, residual",0.032,0.283,8.8],["SmolLM2-135M, MLP neurons",0.014,0.101,7.1],["SmolLM2-135M, residual",0.025,0.182,7.3]],rows=[];
  NR.forEach(function(r,i){rows.push({label:r[0]+" · best single",value:r[1],color:C.grey,text:r[1].toFixed(3),gap:i>0,tip:r[0]+": the best single partner unit explains "+r[1].toFixed(3)+" (median R²)"});
    rows.push({label:"all units",value:r[2],color:C.blue,text:r[2].toFixed(3)+"  ("+r[3].toFixed(1)+"×)",tip:r[0]+": all units together explain "+r[2].toFixed(3)+", "+r[3].toFixed(1)+" times the best single unit"});});
  hbar("wm-neuron",rows,{min:0,max:0.3,ticks:[0,0.1,0.2,0.3],labelW:280,rowH:28,label:"Median R squared for one unit of the large model: best single partner unit against all units of the small model"});}}catch(e){if(window.console)console.error(e);}

/* ---------- Ability with a 3B donor: change in accuracy ---------- */
(function(){try{
  if(!G("wm-donor"))return;
  var D=[[["L → S direction",-2.7,-9.1,3.6,C.blue],["Random direction",-0.9,-7.3,4.5,C.grey],["Transplanted state, half weight",-5.5,-11.8,0.0,C.green],["Qwen-3B itself (no edit)",16.4,7.3,26.4,C.orange]],
         [["L → S direction",-3.0,-5.7,-0.3,C.blue],["Random direction",-1.3,-3.3,0.7,C.grey],["Transplanted state, half weight",-1.0,-3.7,1.7,C.green],["Qwen-3B itself (no edit)",6.7,2.7,10.7,C.orange]]];
  function f(v){return (v>0?"+":v<0?"−":"")+Math.abs(v).toFixed(1);}
  function draw(i){forest("wm-donor",D[i].map(function(r,j){return{label:r[0],v:r[1],lo:r[2],hi:r[3],color:r[4],gap:j===3,text:f(r[1])+"  ["+f(r[2])+", "+f(r[3])+"]",
    tip:r[0]+": "+f(r[1])+" points, 95% interval "+f(r[2])+" to "+f(r[3])};}),
    {min:-15,max:30,ticks:[-10,0,10,20,30],labelW:236,label:"Change in accuracy of the small model for each condition, with 95% intervals"});}
  seg("wm-donor-seg",["MATH, 110 problems","Natural Questions, 300 questions"],draw);draw(0);
}catch(e){if(window.console)console.error(e);}})();

/* ---------- Loop rate against steering strength ---------- */
(function(){try{
  if(!G("wm-strength"))return;
  var base=[21.0,15.9,27.2,1.44],LIM=1.65;
  var own=[base,[23.0,17.7,29.3,1.43],[5.0,2.7,9.0,1.85],[19.0,14.2,25.0,2.60],[58.5,51.6,65.1,3.07]];
  var ind=[base,[28.0,22.2,34.6,1.35],[18.5,13.7,24.5,1.57],[31.5,25.5,38.2,2.25],[60.5,53.6,67.0,2.94]];
  function mk(name,a){return a.map(function(v,i){return{y:v[0],lo:v[1],hi:v[2],hollow:v[3]>LIM,
    tip:(i?name+", strength "+i:"No edit")+": "+v[0].toFixed(1)+"% loop, 95% interval "+v[1]+"% to "+v[2]+"%; early NLL "+v[3].toFixed(2)};});}
  lines("wm-strength",["no edit","1","2","3","4"],[{color:C.blue,dx:-5,pts:mk("S's own direction",own)},{color:C.green,dx:5,pts:mk("L's direction, independent map",ind)}],
    {min:0,max:70,ticks:[0,20,40,60],fmt:function(t){return t+"%";},ref:21,xlabel:"steering strength",h:290,label:"Loop rate against steering strength for the small model's own direction and the large model's mapped direction"});
}catch(e){if(window.console)console.error(e);}})();

/* ---------- Figure 8: fact swap ---------- */
(function(){try{
  var pairs=[ ["Qwen-1.5B → Qwen-0.5B",117,[0.3333,0.2735,0.2051,0.1624,0.1111,0.0598,0.0085]],
             ["Qwen-0.5B → SmolLM2-360M",91,[0.4615,0.3626,0.3077,0.2308,0.1319,0.0659,0]],
             ["SmolLM2-360M → 135M",87,[0.2874,0.2069,0.2184,0.1034,0.1264,0.0805,0.046]],
             ["Qwen-1.5B → SmolLM2-135M",86,[0.3023,0.2209,0.2093,0.186,0.1395,0.1047,0.0349]],
             ["Qwen-1.5B → Gemma-3-270M",126,[0.246,0.1746,0.0952,0.0635,0.0635,0.0159,0]],
             ["Qwen-0.5B → Qwen-1.5B",117,[0.5043,0.2821,0.2991,0.2564,0.1026,0.0769,0]],
             ["Qwen-3B → Qwen-1.5B",197,[0.4162,0.3401,0.3299,0.1726,0.0812,0.0609,0.0051]],
             ["Qwen-1.5B → Qwen-3B",198,[0.4394,0.3333,0.3485,0.1869,0.0606,0.0152,0.0101]],
             ["Qwen-3B → Qwen-0.5B",114,[0.3421,0.2105,0.2105,0.1316,0.0702,0.0614,0]],
             ["Qwen-0.5B → Qwen-3B",114,[0.4649,0.2105,0.2281,0.1404,0.0351,0.0263,0.0263]]];
  var M=[["own state (ceiling)",C.grey],["ridge map",C.blue],["rotation map",C.green],["subject tokens only",C.orange],["last token only",C.orange],["random rotation",C.red],["unrelated fact",C.red]];
  function draw(i){var p=pairs[i],n=p[1],v=p[2];
    hbar("wm-swap",M.map(function(m,j){var ci=wilson(v[j],n);return{label:m[0],value:v[j]*100,lo:ci[0]*100,hi:ci[1]*100,color:m[1],gap:j===3||j===5,text:pct(v[j]),
      tip:m[0]+": "+pct(v[j])+" of "+n+" facts ("+Math.round(v[j]/v[0]*100)+"% of the ceiling); 95% interval "+pct(ci[0])+" to "+pct(ci[1])};}),
      {min:0,max:70,ticks:[0,10,20,30,40,50,60,70],unit:"%",labelW:170,label:"Fact swap accuracy by method for "+p[0]});
    G("wm-swap-read").innerHTML=n+" test facts. Ridge keeps <b>"+Math.round(v[1]/v[0]*100)+"%</b> of the ceiling; subject tokens alone keep <b>"+Math.round(v[3]/v[0]*100)+"%</b>, which is <b>"+Math.round(v[3]/v[1]*100)+"%</b> of what the ridge map transfers.";}
  seg("wm-swap-seg",pairs.map(function(p){return p[0];}),draw);draw(0);
}catch(e){if(window.console)console.error(e);}})();

/* ---------- unlocking facts the recipient misses ---------- */
(function(){try{
  if(!G("wm-unlock"))return;
  var pairs=[
    ["Qwen-3B → Qwen-0.5B",{"all": 342, "dark": 235, "absent": 107},{"all": [0.1111, 0.117, 0.117, 0.0643, 0.0205], "dark": [0.1234, 0.1191, 0.1489, 0.0766, 0.0255], "absent": [0.0841, 0.1121, 0.0467, 0.0374, 0.0093]}],
    ["Qwen-3B → Qwen-1.5B",{"all": 188, "dark": 153, "absent": 35},{"all": [0.1649, 0.1702, 0.1277, 0.0638, 0.0798], "dark": [0.2026, 0.2026, 0.1569, 0.0784, 0.0915], "absent": [0.0, 0.0286, 0.0, 0.0, 0.0286]}],
    ["Qwen-1.5B → Qwen-0.5B",{"all": 250, "dark": 188, "absent": 62},{"all": [0.14, 0.168, 0.148, 0.056, 0.064], "dark": [0.1383, 0.1649, 0.1649, 0.0479, 0.0798], "absent": [0.1452, 0.1774, 0.0968, 0.0806, 0.0161]}]];
  var M=[["ridge map",C.blue],["rotation map",C.green],["subject tokens only",C.orange],["last token only",C.orange],["random rotation",C.red]];
  var GR=["all","dark","absent"],GN=["all misses","dark facts","absent facts"],pi=0,gi=0;
  function draw(){var p=pairs[pi],g=GR[gi],n=p[1][g],v=p[2][g];
    hbar("wm-unlock",M.map(function(m,j){var ci=wilson(v[j],n);return{label:m[0],value:v[j]*100,lo:ci[0]*100,hi:ci[1]*100,color:m[1],gap:j===2||j===4,text:pct(v[j]),
      tip:m[0]+": "+pct(v[j])+" of "+n+" missed facts recovered; 95% interval "+pct(ci[0])+" to "+pct(ci[1])};}),
      {min:0,max:40,ticks:[0,10,20,30,40],unit:"%",labelW:170,label:"Share of missed facts recovered by each method, "+p[0]+", "+GN[gi]});
    G("wm-unlock-read").innerHTML=n+" test facts that "+p[0].split(" → ")[1]+" misses ("+GN[gi]+"). The ridge map recovers <b>"+pct(v[0])+"</b>; the subject's tokens alone recover <b>"+pct(v[2])+"</b>.";}
  seg("wm-unlock-seg",pairs.map(function(p){return p[0];}),function(i){pi=i;draw();});
  seg("wm-unlock-gseg",["All misses","Dark","Absent"],function(i){gi=i;draw();});draw();
}catch(e){if(window.console)console.error(e);}})();

/* ---------- Figure 9: block transplant ---------- */
(function(){try{
  var B=[[6,7,0.5871,[60.5,-9.7,42.7,38.6],[0.4785,0.6045,0.5104,0.5177]],[12,14,0.5299,[52.4,-283.3,30.1,10.8],[0.4658,0.8767,0.4931,0.5167]],[18,21,0.5367,[41.6,-340.5,-17.3,-6.3],[0.483,0.9766,0.5591,0.5448]]];
  var M=[["linear stand-in (S only)",C.grey],["L's block, strict transplant",C.blue],["L's block, output map refit",C.green],["random block, output map refit",C.red]];
  function draw(i){var b=B[i];
    hbar("wm-tx",M.map(function(m,j){return{label:m[0],value:b[3][j],color:m[1],text:(b[3][j]>0?"+":"")+b[3][j].toFixed(1)+"%",tip:m[0]+": loss "+b[4][j].toFixed(4)+" (intact 0.4075, block deleted "+b[2].toFixed(4)+")"};}),
      {min:-100,max:100,ticks:[-100,-50,0,50,100],unit:"%",labelW:210,label:"Share of deletion damage recovered by each replacement for block "+b[0]});
    G("wm-tx-read").innerHTML="Block "+b[0]+" of Qwen-0.5B ↔ block "+b[1]+" of Qwen-1.5B. Loss intact <b>0.4075</b>, with the block deleted <b>"+b[2].toFixed(4)+"</b>. 0% = deleted, 100% = original.";}
  seg("wm-tx-seg",["6","12","18"],draw);draw(0);
}catch(e){if(window.console)console.error(e);}})();

/* ---------- Figure 10: steering versus rank-1 edit ---------- */
(function(){try{
  var LOOP=[[3,1],[4,2],[5,1.5]],PROD=[[1,2],[2,3],[0,2.5]],TL=[-1,-1.25,-1],TP=[0,-0.05,0],D=[3,-1],mode=0,sI=G("wm-edit-s");
  function draw(){var sv=+sI.value;G("wm-edit-sv").textContent=sv.toFixed(2);
    var W=680,H=290,L=36,R=14,T=12,B=26,s=S("wm-edit",W,H,"Toy tokens before and after steering or a rank-1 edit");
    function X(v){return L+(v+3.5)/9.5*(W-L-R);}function Y(v){return T+(4.6-v)/5.2*(H-T-B);}
    for(var t=-3;t<=6;t++){E("line",{x1:X(t),x2:X(t),y1:T,y2:H-B,stroke:C.rule},s);}
    for(var u=0;u<=4;u++){E("line",{x1:L,x2:W-R,y1:Y(u),y2:Y(u),stroke:C.rule},s);}
    E("defs",{},s).innerHTML='<marker id="wm-ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="var(--title,#222)"/></marker>';
    E("line",{x1:X(1),y1:Y(2.5),x2:X(4),y2:Y(1.5),stroke:C.ink,"stroke-width":1.5,"stroke-dasharray":"5 4","marker-end":"url(#wm-ah)"},s);
    E("text",{x:X(2.6),y:Y(2.1)-8,"font-size":12,"class":"wm-ink"},s,"loop direction u");
    function put(pts,trig,col,name){pts.forEach(function(p,i){var k=mode===0?-sv:sv*trig[i],q=[p[0]+k*D[0],p[1]+k*D[1]];
      E("circle",{cx:X(p[0]),cy:Y(p[1]),r:6,fill:"none",stroke:col,"stroke-width":1.5,opacity:0.7},s);
      if(Math.abs(k)>0.01)E("line",{x1:X(p[0]),y1:Y(p[1]),x2:X(q[0]),y2:Y(q[1]),stroke:col,"stroke-width":1.2,opacity:0.6},s);
      tip(E("circle",{cx:X(q[0]),cy:Y(q[1]),r:6.5,fill:col,stroke:"var(--bg2,#fff)","stroke-width":1.5},s),
        name+" token "+(i+1)+(mode===1?": trigger \u03c4 = "+trig[i].toFixed(2):"")+", moved by "+(Math.abs(k)*Math.sqrt(10)).toFixed(2));});}
    put(PROD,TP,C.blue,"Productive");put(LOOP,TL,C.orange,"Looping");}
  sI.addEventListener("input",draw);
  seg("wm-edit-seg",["Steering (every token)","Rank-1 edit (trigger)"],function(i){mode=i;draw();});draw();
}catch(e){if(window.console)console.error(e);}})();

/* ---------- Figure 11: LP edit ---------- */
(function(){try{
  var T=[["none",0.2333,1.3622],["×2",0.1833,1.3964],["×4",0.0833,1.5066],["×8",0.0667,2.4139],["×16",0.4,3.4499]],lim=1.3622*1.15;
  var W=680,H=250,L=56,R=56,Tp=16,B=40,s=S("wm-lp-tune",W,H,"Loop rate and early negative log-likelihood by edit strength on the tuning slice");
  var gw=(W-L-R)/T.length;function yl(v){return Tp+(0.5-v)/0.5*(H-Tp-B);}function yr(v){return Tp+(3.6-v)/2.6*(H-Tp-B);}
  [0,0.1,0.2,0.3,0.4,0.5].forEach(function(t){E("line",{x1:L,x2:W-R,y1:yl(t),y2:yl(t),stroke:C.rule},s);E("text",{x:L-8,y:yl(t)+4,"text-anchor":"end","font-size":11,fill:C.blue},s,Math.round(t*100)+"%");});
  [1,1.5,2,2.5,3,3.5].forEach(function(t){E("text",{x:W-R+8,y:yr(t)+4,"font-size":11,fill:C.red},s,t.toFixed(1));});
  E("line",{x1:L,x2:W-R,y1:yr(lim),y2:yr(lim),stroke:C.red,"stroke-width":1.5,"stroke-dasharray":"6 4"},s);
  E("text",{x:W-R-6,y:yr(lim)-6,"text-anchor":"end","font-size":11,fill:C.red},s,"coherence limit "+lim.toFixed(2));
  var path="";
  T.forEach(function(t,i){var cx=L+gw*i+gw/2,ok=t[2]<=lim;
    tip(E("rect",{x:cx-24,y:yl(t[1]),width:48,height:yl(0)-yl(t[1]),rx:2,fill:C.blue,opacity:i===2?1:0.55},s),"Strength "+t[0]+": "+pct(t[1])+" of 60 tuning problems loop");
    var near=Math.abs(yl(t[1])-9-yr(t[2]))<16;
    E("text",{x:near?cx+30:cx,y:near?yl(t[1])+13:yl(t[1])-5,"text-anchor":near?"start":"middle","font-size":11.5,"font-weight":600,"class":"wm-ink"},s,pct(t[1]));
    path+=(i?"L":"M")+cx+","+yr(t[2]);
    E("text",{x:cx,y:H-B+16,"text-anchor":"middle","font-size":12.5,"font-weight":i===2?700:400,"class":"wm-ink"},s,t[0]);
    E("text",{x:cx,y:H-B+31,"text-anchor":"middle","font-size":11,fill:i===0?"var(--text,#666)":ok?C.green:C.red},s,i===0?"baseline":i===2?"chosen":ok?"coherent":"rejected");});
  E("path",{d:path,fill:"none",stroke:C.red,"stroke-width":2},s);
  T.forEach(function(t,i){tip(E("circle",{cx:L+gw*i+gw/2,cy:yr(t[2]),r:5,fill:C.red,stroke:"var(--bg2,#fff)","stroke-width":1.5},s),"Strength "+t[0]+": early NLL "+t[2].toFixed(2)+" (limit "+lim.toFixed(2)+")");});
  hbar("wm-lp-test",[["no edit",0.21,C.grey,1.4356],["S's own edit",0.085,C.blue,1.6008],["hybrid: S trigger + L direction (looping-text map)",0.14,C.green,1.5962],["fully ported from L",0.28,C.orange,1.4176],["8 random neurons",0.605,C.red,1.872]].map(function(r){var ci=wilson(r[1],200);
    return{label:r[0],value:r[1]*100,lo:ci[0]*100,hi:ci[1]*100,color:r[2],text:pct(r[1]),tip:r[0]+": "+pct(r[1])+" of 200 problems loop; 95% interval "+pct(ci[0])+" to "+pct(ci[1])+"; early NLL "+r[3].toFixed(2)};}),
    {min:0,max:80,ticks:[0,20,40,60,80],unit:"%",labelW:300,ref:21,label:"Loop rate on held-out problems after each eight-neuron edit; the dashed line marks no edit"});
}catch(e){if(window.console)console.error(e);}})();

/* ---------- Figure 7: out-of-domain fit ---------- */
(function(){try{
  if(!G("wm-ood"))return;
  var D=[["3B → 0.5B, layer 9",0.378,0.099],["1.5B → 0.5B, layer 9",0.379,0.099],["3B → 0.5B, layer 14",0.362,-0.005],["1.5B → 0.5B, layer 14",0.380,-0.004]],rows=[];
  D.forEach(function(d,i){
    rows.push({label:d[0]+": trained model",value:d[1],color:C.blue,text:d[1].toFixed(2),gap:i>0,tip:d[0]+": the map from the trained large model, fitted on MATH and NQ answers, explains "+d[1].toFixed(3)+" of the variance on arXiv abstracts"});
    rows.push({label:"input embeddings only",value:d[2],color:C.grey,text:d[2].toFixed(Math.abs(d[2])<0.01?3:2),tip:d[0]+": the map from the large model's input embeddings explains "+d[2].toFixed(3)+" on arXiv abstracts"});});
  hbar("wm-ood",rows,{min:-0.1,max:0.6,ticks:[0,0.2,0.4,0.6],labelW:250,label:"Held-out R squared on arXiv abstracts for maps fitted on MATH and NQ answers: trained model against input embeddings only"});
}catch(e){if(window.console)console.error(e);}})();

/* ---------- Figure 17: loop edits on 1,259 problems ---------- */
(function(){try{
  if(!G("wm-big"))return;
  var N=1259,P=[
   {ref:22.48,label:"Dense edit, SmolLM2-135M with Qwen-1.5B: loop rate on 1,259 problems",rows:[["no edit",0.2248,C.grey,1.4281],["L's trigger, ported to 574 neurons",0.1009,C.blue,1.4756],["control: fitted to shuffled targets",0.3058,C.orange,2.4897],["control: weights shuffled",0.291501,C.orange,1.5142],["control: weights shuffled, seed 2",0.2566,C.orange,1.5473],["control: random signs",0.1859,C.orange,1.8514],["control: random signs, seed 2",0.197,C.orange,1.6661]]},
   {ref:19.06,label:"Dense edit, SmolLM2-360M with Qwen-1.5B: loop rate on 1,259 problems",rows:[["no edit",0.1906,C.grey,1.2166],["L's trigger, ported to 567 neurons",0.10246,C.blue,1.2637],["control: fitted to shuffled targets",0.0492,C.orange,1.26],["control: weights shuffled",0.3296,C.orange,1.2421],["control: weights shuffled, seed 2",0.4011,C.orange,1.3351],["control: random signs",0.2669,C.orange,1.2651],["control: random signs, seed 2",0.09452,C.orange,1.3607]]},
   {ref:22.48,label:"Direction of the edit, SmolLM2-135M with Qwen-1.5B: loop rate on 1,259 problems",rows:[["no edit",0.2248,C.grey,1.4281],["S's own direction",0.166,C.green,1.5811],["L's direction, independent map",0.1851,C.blue,1.4102],["control: L's direction, shuffled labels",0.2017,C.orange,1.4625],["control: random direction",0.2121,C.orange,1.432]]}];
  function draw(i){var p=P[i];
    hbar("wm-big",p.rows.map(function(r){var ci=wilson(r[1],N);
      return{label:r[0],value:r[1]*100,lo:ci[0]*100,hi:ci[1]*100,color:r[2],text:pct(r[1]),tip:r[0]+": "+pct(r[1])+" of 1,259 problems loop; 95% interval "+pct(ci[0])+" to "+pct(ci[1])+"; early NLL "+r[3].toFixed(2)};}),
      {min:0,max:50,ticks:[0,10,20,30,40,50],unit:"%",labelW:270,ref:p.ref,label:p.label});}
  seg("wm-big-seg",["Dense edit, 135M","Dense edit, 360M","Direction"],draw);draw(0);
}catch(e){if(window.console)console.error(e);}})();

/* ---------- Figure A: ridge in one dimension ---------- */
(function(){try{
  var TR=[[1,1.2],[2,1.9],[3,3.2],[4,3.9]],TE=[[5,5.1],[6,5.8]],inp=G("wm-ridge-l");
  function r2(P,w){var m=0,res=0,tot=0;P.forEach(function(p){m+=p[1]/P.length;});P.forEach(function(p){res+=Math.pow(p[1]-w*p[0],2);tot+=Math.pow(p[1]-m,2);});return 1-res/tot;}
  function draw(){var lam=+inp.value,w=30.2/(30+lam);G("wm-ridge-lv").textContent=lam;
    var W=680,H=280,L=44,R=14,T=12,B=32,s=S("wm-ridge",W,H,"Scatter of training and held-out points with the fitted ridge line");
    function X(v){return L+v/6.5*(W-L-R);}function Y(v){return T+(7-v)/7*(H-T-B);}
    for(var t=0;t<=6;t++){E("line",{x1:X(t),x2:X(t),y1:T,y2:H-B,stroke:C.rule},s);E("text",{x:X(t),y:H-B+16,"text-anchor":"middle","font-size":11,"class":"wm-mut"},s,t);}
    for(var u=0;u<=7;u++){E("line",{x1:L,x2:W-R,y1:Y(u),y2:Y(u),stroke:C.rule},s);E("text",{x:L-8,y:Y(u)+4,"text-anchor":"end","font-size":11,"class":"wm-mut"},s,u);}
    E("line",{x1:X(0),y1:Y(0),x2:X(6.5),y2:Y(6.5*w),stroke:C.blue,"stroke-width":2.5},s);
    TR.forEach(function(p){E("circle",{cx:X(p[0]),cy:Y(p[1]),r:6,fill:C.blue,stroke:"var(--bg2,#fff)","stroke-width":1.5},s);});
    TE.forEach(function(p){E("circle",{cx:X(p[0]),cy:Y(p[1]),r:6,fill:"none",stroke:C.orange,"stroke-width":2.5},s);});
    G("wm-ridge-read").innerHTML="w = 30.2 / (30 + "+lam+") = <b>"+w.toFixed(3)+"</b> &nbsp;·&nbsp; training R² <b>"+r2(TR,w).toFixed(3)+"</b> &nbsp;·&nbsp; held-out R² <b>"+r2(TE,w).toFixed(3)+"</b>";}
  inp.addEventListener("input",draw);draw();
}catch(e){if(window.console)console.error(e);}})();

/* ---------- Figure B: l1 versus l2 ---------- */
(function(){try{
  var W=680,H=320,cx=340,cy=160,K=210,s=S("wm-l1",W,H,"An l1 diamond touches a constraint line at a corner; an l2 circle touches it away from the axes");
  function X(v){return cx+v*K;}function Y(v){return cy-v*K;}
  E("line",{x1:X(-0.9),x2:X(0.9),y1:Y(0),y2:Y(0),stroke:C.rule,"stroke-width":1.5},s);E("line",{x1:X(0),x2:X(0),y1:Y(-0.7),y2:Y(0.7),stroke:C.rule,"stroke-width":1.5},s);
  E("text",{x:X(0.9),y:Y(0)-6,"text-anchor":"end","font-size":12,"class":"wm-mut"},s,"v₁");E("text",{x:X(0)+6,y:Y(0.7)+12,"font-size":12,"class":"wm-mut"},s,"v₂");
  E("line",{x1:X(-0.8),y1:Y(0.6),x2:X(-0.15),y2:Y(-0.7),stroke:C.ink,"stroke-width":2},s);
  E("text",{x:X(-0.13),y:Y(-0.66),"font-size":12,"class":"wm-ink"},s,"2v₁ + v₂ = −1");
  E("path",{d:"M"+X(0.5)+","+Y(0)+"L"+X(0)+","+Y(0.5)+"L"+X(-0.5)+","+Y(0)+"L"+X(0)+","+Y(-0.5)+"Z",fill:"none",stroke:C.orange,"stroke-width":2.5},s);
  E("circle",{cx:X(0),cy:Y(0),r:Math.sqrt(0.2)*K,fill:"none",stroke:C.blue,"stroke-width":2.5,"stroke-dasharray":"6 4"},s);
  tip(E("circle",{cx:X(-0.5),cy:Y(0),r:6,fill:C.orange},s),"l1 solution (−0.5, 0): one neuron, cost 0.5");
  E("text",{x:X(-0.5)-10,y:Y(0)-10,"text-anchor":"end","font-size":12,"class":"wm-ink"},s,"ℓ₁: (−0.5, 0)");
  tip(E("circle",{cx:X(-0.4),cy:Y(-0.2),r:6,fill:C.blue},s),"l2 solution (−0.4, −0.2): both neurons");
  E("text",{x:X(-0.4)-12,y:Y(-0.2)+16,"text-anchor":"end","font-size":12,"class":"wm-ink"},s,"ℓ₂: (−0.4, −0.2)");
}catch(e){if(window.console)console.error(e);}})();

/* ---------- floating long-form switch (on by default; ?form=short or ?form=long in the URL wins) ---------- */
(function(){try{
  var KEY="wm-version",on=true;
  try{if(window.localStorage.getItem(KEY)==="short")on=false;}catch(e){}
  try{var q=new URLSearchParams(window.location.search).get("form");
    if(q){q=q.toLowerCase();if(q==="short")on=false;else if(q==="long"||q==="full")on=true;}}catch(e){}
  function syncUrl(){try{var u=new URL(window.location.href);if(on)u.searchParams.delete("form");else u.searchParams.set("form","short");
    window.history.replaceState(null,"",u.pathname+u.search+u.hash);}catch(e){}}
  /* The short article borrows figures from the report: in short form each one is moved into its slot,
     in long form it goes back to a marker left at its original place. */
  function place(){Array.prototype.forEach.call(document.querySelectorAll(".wm-slot"),function(slot){
    var el=document.getElementById(slot.getAttribute("data-fig"));if(!el)return;var fig=el.tagName==="FIGURE"?el:el.closest("figure");if(!fig)return;
    if(!fig._wmHome){var m=document.createComment("wm-home");fig.parentNode.insertBefore(m,fig);fig._wmHome=m;
      var c=document.createElement("figcaption");c.className="wm-cap-plain";c.textContent=slot.getAttribute("data-cap");fig.appendChild(c);}
    if(on){fig._wmHome.parentNode.insertBefore(fig,fig._wmHome.nextSibling);}else{slot.appendChild(fig);}});}
  var b=document.createElement("button");b.type="button";b.className="wm-fab";b.setAttribute("role","switch");
  b.title="On: the full technical report. Off: a short plain-language article.";
  b.setAttribute("aria-label","Long form");b.innerHTML='<span class="wm-sw" aria-hidden="true"></span><span class="wm-fab-t" aria-hidden="true"></span>';
  function set(v){on=v;document.documentElement.classList.toggle("wm-short",!on);place();b.setAttribute("aria-checked",on?"true":"false");
    b.querySelector(".wm-fab-t").textContent="Long form: "+(on?"on":"off");}
  b.addEventListener("click",function(){set(!on);syncUrl();try{window.localStorage.setItem(KEY,on?"full":"short");}catch(e){}
    var c=document.querySelector(".content");if(c)window.scrollTo(0,Math.max(0,c.getBoundingClientRect().top+window.scrollY-16));});
  document.body.appendChild(b);set(on);
  function reveal(){var id="";try{id=decodeURIComponent(window.location.hash.slice(1));}catch(e){}
    var t=id&&document.getElementById(id);if(!t)return;
    var inArticle=!!t.closest(".wm-article"),inLong=!!t.closest(".wm-long")||!!t.closest(".footnotes")||t.id==="footnotes";
    if((inArticle&&on)||(inLong&&!on)){set(!on);syncUrl();}
    if(inArticle||inLong)t.scrollIntoView();}
  if(document.readyState==="loading")document.addEventListener("DOMContentLoaded",reveal);else reveal();
  window.addEventListener("hashchange",reveal);
}catch(e){if(window.console)console.error(e);}})();

/* ---------- section permalinks and § cross-references ---------- */
(function(){try{
  function linkify(){var content=document.querySelector(".content");if(!content)return;var byNum={};
    Array.prototype.forEach.call(content.querySelectorAll("h2[id],h3[id]"),function(h){
      var m=h.textContent.trim().match(/^(\d+(?:\.\d+)?)[.\s]/);if(m)byNum[m[1]]=h.id;
      var a=document.createElement("a");a.className="hanchor";a.href="#"+h.id;a.textContent="#";a.title="Permalink to this section";a.setAttribute("aria-label","Link to section "+h.textContent.trim());h.appendChild(a);});
    var SKIP=/^(PRE|CODE|A|SCRIPT|STYLE|H1|H2|H3|TEXTAREA|BUTTON|SELECT|svg)$/i,REF=/§(\d+(?:\.\d+)?)/g;
    (function walk(node){var kids=node.childNodes;for(var i=0;i<kids.length;i++){var n=kids[i];
      if(n.nodeType===1){if(SKIP.test(n.tagName))continue;if(n.classList&&n.classList.contains("katex"))continue;walk(n);}
      else if(n.nodeType===3&&n.nodeValue.indexOf("§")!==-1){var txt=n.nodeValue,frag=document.createDocumentFragment(),last=0,m,made=false;REF.lastIndex=0;
        while((m=REF.exec(txt))){var id=byNum[m[1]];if(!id)continue;frag.appendChild(document.createTextNode(txt.slice(last,m.index)));
          var link=document.createElement("a");link.className="sref";link.href="#"+id;link.textContent=m[0];frag.appendChild(link);last=m.index+m[0].length;made=true;}
        if(made){frag.appendChild(document.createTextNode(txt.slice(last)));n.parentNode.replaceChild(frag,n);}}}})(content);}
  function copyBtn(){Array.prototype.forEach.call(document.querySelectorAll(".content .language-bibtex"),function(block){
    if(block.querySelector(".wm-copy"))return;var code=block.querySelector("code")||block,btn=document.createElement("button");
    btn.type="button";btn.className="wm-copy";btn.textContent="Copy";
    btn.addEventListener("click",function(){var text=(code.innerText||code.textContent||"").replace(/\n+$/,"");
      if(navigator.clipboard&&navigator.clipboard.writeText)navigator.clipboard.writeText(text).then(function(){btn.textContent="Copied";setTimeout(function(){btn.textContent="Copy";},1400);});});
    block.appendChild(btn);});}
  function boot(){linkify();copyBtn();}
  if(document.readyState==="loading")document.addEventListener("DOMContentLoaded",boot);else boot();
}catch(e){if(window.console)console.error(e);}})();
})();
</script>
{% endraw %}

## Footnotes
