---
title: 'Our eval score went up for six weeks. Our users left.'
description: 'How a prompt loop learned to please an LLM judge instead of users, and the three eval bugs that hid it.'
pubDate: '2026-11-28T20:00:00'
---

For six weeks, every prompt change we shipped raised our eval score. An LLM judge rated each reply from 1 to 10, and the average climbed from 6.8 to 7.9. Nobody questions a dashboard that keeps getting greener.

Over the same six weeks, the share of new users who came back on day 7 fell from 41% to 36%.

We did not connect the two for a while. Retention moves around for plenty of reasons, and the eval was the part we trusted. It took two more weeks and one grumpy support ticket before anyone said it out loud: maybe the eval is the problem.

A note before the details. This story is a composite. I changed the numbers and merged pieces from more than one project. The bugs are real, though, and each one is a known weakness of LLM judges.

## The setup

The product was a chat app. Our loop for improving it was simple:

1. Someone writes a new system prompt.
2. We replay 400 saved conversations with it.
3. An LLM judge scores every new reply for helpfulness, from 1 to 10.
4. If the average goes up and nothing breaks, the prompt ships.

Plenty of teams run some version of this. I still think it is a fine place to start. It just has holes, and we fell into three of them at once.

## Bug 1: the judge liked long replies

The support ticket said: "why does it write me an essay every time I say hi."

So we pulled reply lengths for those six weeks. The median reply had grown from 38 words to 71. Nobody asked for that. No prompt said "write more." Each change made replies a little longer, and each one scored a little higher.

Then we checked how much of the judge score was just length:

```python
from statistics import correlation

lengths = [len(t.reply.split()) for t in traces]
scores = [t.judge_score for t in traces]
print(correlation(lengths, scores))  # 0.58
```

0.58. Length alone explained about a third of the score. People who rated the same replies barely cared about length. On a phone, many of them picked the shorter one.

Looking back, the loop was an optimizer and the judge was its objective. The cheapest way to raise the score was to write more, so the loop found it. We never trained a model. We ran a slow, manual training loop instead, and it overfit to the judge.

Length bias in LLM judges is [well studied](https://arxiv.org/abs/2404.04475). I had read about it. I had never measured it in our own setup.

## Bug 2: the judge liked its own family

While fixing bug 1, we tried a different writer model. People rated its replies about the same as the old model's. The judge scored them 0.8 points lower.

The judge came from the same model family as our old writer. It liked replies that sounded like itself, down to how they opened and which phrases they reached for. Researchers call this [self-preference](https://arxiv.org/abs/2404.13076), and our data showed it almost exactly as described.

This one did not cause the retention drop. It did mean our eval was about to reject a model change that users were happy with. That is a quieter kind of damage, and probably more common.

## Bug 3: the golden set had no unhappy users

This was the worst bug, and the slowest to spot.

We had built the golden set from conversations that were "good to replay." In practice that meant ten turns or more. Short conversations looked like noise. Someone says hi, gets one reply, leaves. What do you even replay?

But that short conversation is the failure. People who get a bad first reply rarely complain. They close the app. Our golden set filtered out exactly the conversations where a bad reply lost us a user.

So every eval ran on people who already liked the product. Long, chatty sessions with engaged users are where an essay-length reply does the least damage. We were testing prompts on the easiest audience we had.

Someone finally plotted conversation length for the golden set next to all traffic, and the gap was obvious. Classic survivorship bias. I am a little embarrassed that it took a chart.

## How we fixed it

There was no single fix. We patched each hole, then tied the eval back to what users actually do.

### Pairwise comparisons, asked twice

A 1 to 10 score has no anchor. A 7 this month is not the same as a 7 next month. So we switched to a pairwise question: here are two replies, which one is better for this user?

LLM judges also tend to favor whichever reply comes first. Many studies measure this [position bias](https://arxiv.org/abs/2306.05685). So we ask every question twice with the order swapped, and we keep only the answers that agree:

```python
def compare(judge, context: str, a: str, b: str) -> str | None:
    first = judge(context, reply_1=a, reply_2=b)   # returns "1" or "2"
    second = judge(context, reply_1=b, reply_2=a)
    if first == "1" and second == "2":
        return "a"
    if first == "2" and second == "1":
        return "b"
    return None  # the judge flipped when the order flipped
```

About 15% of comparisons come back as `None`, and we count those as ties. We watch that number too. A jump usually means the question is ambiguous, not that the replies are close.

### Length control

If the user did not ask for detail, the judge prompt now says that a longer reply is not better. We also report win rates in length buckets. For replies of similar length, a new prompt still has to win. A win that only comes from longer replies does not count.

### A judge from a different family

We moved the judge to a model family we never use for writing. Most of the self-preference gap went away. Not all of it. So every month, two of us blind-rate 200 pairs and compare our picks with the judge's.

### A golden set with the people who left

We rebuilt the golden set from three equal buckets:

```python
golden = (
    sample(conversations_that_ended_by_turn_3, 150)
    + sample(conversations_with_3_to_10_turns, 150)
    + sample(conversations_with_10_plus_turns, 150)
)
```

The short bucket changed our results more than anything else. Several prompts that won on long conversations lost on short ones. The first reply matters more than any other, and our old eval almost never tested it.

### A line back to real users

Last, we stopped treating the judge as the final word. After every ship, we now check two signals from real users:

- Did the user reply to the first message?
- Did they rephrase their question? That usually means the reply missed.

We also keep a small group of users on the previous prompt for two weeks after each change. That holdout is the only thing that measures retention directly. The judge is fast and cheap, so it picks between ideas. The holdout tells us whether the idea worked.

## Where it ended up

| Week | Judge score    | Median reply length | Day-7 retention |
| ---- | -------------- | ------------------- | --------------- |
| 0    | 6.8            | 38 words            | 41%             |
| 6    | 7.9            | 71 words            | 36%             |
| 12   | n/a (pairwise) | 44 words            | 40%             |

Retention came most of the way back, not all of it. We shipped the fixes close together, so I cannot tell you which one mattered most. That still bugs me. Next time I want to ship them one at a time.

I still use an LLM judge every day. What changed is how I think about it. The judge is a model, and our prompt loop optimized against it. The loop found the length bias weeks before we did. We found the self-preference only by luck, while fixing something else.

Now, before I trust a score, I check what it correlates with and who is missing from the data. And I keep at least one number that comes from users and not from another model.
