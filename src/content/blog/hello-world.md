---
title: 'Hello, world'
description: 'Why I am starting this blog, and what I plan to write about.'
pubDate: '2026-11-28'
---

I spend my days building an AI product that real people talk to. The demo version of that work is easy. The production version is not.

In a demo, the model answers well, the latency looks fine, and nobody tries anything strange. In production, a prompt change that looked better in testing makes replies worse for a group of users you did not think about. A judge model that scores your replies turns out to disagree with what users actually do. A slow database call hides inside a p99 latency spike for a week.

Most of what I know about AI engineering came from moments like these, not from tutorials. This blog is where I will write them down.

## What to expect

I plan to write about three things:

- AI engineering: prompts, agents, evals, observability, and what LLMs cost at scale.
- Backend engineering: the systems around the model, and how they fail.
- Postmortems: real incidents, what caused them, and what I changed afterward.

The posts will be practical. When I can, I will show the code, the numbers, and the mistake.

## Why "DirectToProd"

Because production is where you learn what your system really does. I do not recommend skipping the tests. But I do recommend paying more attention to production than to your demo.

More soon.
