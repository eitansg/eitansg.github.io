---
title: "Language Models Following Expert Codebooks Annotate Complex Legal Text at Least as Well as Human Coders"
coauthors: '[Jonathan Kastellec](https://jkastellec.scholar.princeton.edu/)'
collection: research
category: working
permalink: /research/2026_appealing
excerpt: 'We show that a language model following the codebooks written for human coders can label every published U.S. federal appeals court opinion (over 450,000 decisions spanning more than a century) at least as accurately as human coders.'
date: 2026-12-02
venue: 'Submitted, 2026.'
paperurl: 'https://eitansg.github.io/files/papers/llm_appeals.pdf'
---

*This paper supersedes our earlier working paper, "Appealing to Large-Language-Model-as-Judge: Annotating and Analyzing the Universe of U.S. Appellate Opinions." Its September 2026 version is [here](https://eitansg.github.io/files/papers/llm_appeals_09-2026.pdf).*

Abstract: Social science has long relied on human coders to annotate text data. Large language models (LLMs) now handle many simple annotation tasks, but matching human performance on complex documents like court opinions remains challenging. We develop, validate, and release a replicable approach in which an open-weight (freely downloadable) LLM follows the same codebooks written for human coders. Applied to every published U.S. federal appeals court opinion---over 450,000 decisions spanning more than a century---our approach covers twenty times more decisions than existing human-coded databases in 90 hours for about $2,200. Our labels match the Songer database, the field's human-coded standard, 84--93% of the time on major variables like whether an appeal is affirmed and whether the decision is liberal or conservative. Two other leading LLMs, refereeing the disagreements blind, attribute over half to errors in the human coding but under a quarter to our errors. The federal courts' own administrative records, which cover outcomes, issues, and litigants (but not ideological direction), corroborate this finding: our labels match those records about as often as the human coders' do. Performance depends on giving the model the codebook's rules and letting it reason, not on worked examples or prompt structure, likely making the approach portable to other fields with expert-written codebooks. As an application, we show that partisan voting on three-judge panels has grown since the 1980s, while judges outvoted by the other party's appointees increasingly dissent, a trend the human-coded sample is too thin to measure.

Download the latest version [here](https://eitansg.github.io/files/papers/llm_appeals.pdf).
