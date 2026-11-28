---
title: 'Hello, world'
description: 'Why I am starting this blog, and what I plan to write about.'
pubDate: '2026-11-28'
---

I build an AI product that real people talk to every day. Getting it to work in a demo took a few weeks. Getting it to work for actual users is the job I still have.

Demos are kind. The model answers well, nobody waits long, and nobody types anything strange. Production is less kind. A prompt change that looked better in testing makes replies worse for a group of users I never thought about. The judge model that scores replies disagrees with what users actually do. A slow database call hides inside a latency spike for a week, and nobody notices.

I learned most of what I know about AI engineering from moments like that. I keep notes on them anyway, so I am going to start publishing the notes.

## What I will write about

Mostly AI engineering: prompts, agents, evals, and what LLMs cost once the traffic is real. Some backend posts too. In my experience the model is rarely the part that breaks. And postmortems, for the failures that are worth explaining.

I will try to show the actual code and numbers. If a post is only opinion, I will say so.

## The name

DirectToProd is half a joke. I do not skip tests, and I do not recommend it. But one day of production logs taught me more than a month of staging. I want this blog to stay close to that.
