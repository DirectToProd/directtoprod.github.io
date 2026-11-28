---
title: 'Our eval score went up for six weeks. Our users left.'
description: 'How a prompt loop learned to please an LLM judge instead of users, and the three eval bugs that hid it.'
pubDate: '2026-11-28T20:00:00'
---

For six weeks, every prompt change we shipped made our eval score better. Our LLM judge rated replies from 1 to 10, and the average went from 6.8 to 7.9. The team was happy. The dashboard was green.

Over the same six weeks, the share of new users who came back on day 7 fell from 41% to 36%.

Nobody connected the two at first. Retention moves for many reasons: a holiday, a new marketing channel, an app store change. The eval was the thing we trusted. It took us two weeks to accept that the eval was the problem.

This post is a composite. I changed the numbers and merged details from more than one project. But each bug below is real, and together they show how an eval can lie to you without any single part of it looking broken.

## The setup

The product was a chat app. The loop that improved it looked like this:

1. Someone wrote a new version of the system prompt.
2. We replayed a golden set of 400 saved conversations with the new prompt.
3. An LLM judge scored every new reply for helpfulness, from 1 to 10.
4. If the average score went up and nothing broke, we shipped the prompt.

This is a normal setup. Many teams run something like it. It has three weak points, and we found all of them the hard way.

## Bug 1: the judge liked long replies

The first clue came from a support ticket. A user wrote: "why does it write me an essay every time I say hi."

We pulled reply lengths from the same six weeks. The median reply went from 38 words to 71 words. No one asked for longer replies. No prompt said "write more." Each prompt change made replies a little longer, and each one scored a little higher.

So we checked how much the judge score depended on length alone:

```python
from statistics import correlation

lengths = [len(t.reply.split()) for t in traces]
scores = [t.judge_score for t in traces]
print(correlation(lengths, scores))  # 0.58
```

A correlation of 0.58 is large. Length alone explained about a third of the score. Human raters, on the same replies, showed almost no length preference. On a phone, many of them preferred the short reply.

Our prompt loop was an optimizer, and the judge was its target. The loop found the easiest way to raise the score, and the easiest way was to write more. We did not train a model. But we ran a slow, manual training loop, and it overfit to the judge.

## Bug 2: the judge liked its own family

When we tried to fix bug 1, we tested a different writer model. Human raters liked its replies as much as the old model's replies. The judge scored it 0.8 points lower.

The judge and the old writer model came from the same model family. The judge preferred replies that sounded like itself: the same phrases, the same structure, the same way of opening a reply. This bias is called self-preference, and it is well documented. We knew about it in theory. We did not check for it in our own setup.

This bug did not cause the retention drop. But it meant that our eval was not a fair way to compare models. It also meant that a model swap that was good for users was about to fail our eval.

## Bug 3: the golden set had no unhappy users

This was the worst one, and it took the longest to see.

We built the golden set from conversations that were "good to replay." In practice, that meant conversations with at least 10 turns. Short conversations felt like noise. A user says hi, gets one reply, and leaves. What do you replay?

But that short conversation is the failure. A user who gets a bad first reply often does not complain. They leave. Our golden set removed exactly the conversations where a bad reply cost us a user.

So every eval ran on users who already liked the product. Long, chatty conversations with engaged users are where long replies do the least harm. We tested our prompts on the audience that was easiest to please.

This is survivorship bias. The data you keep is shaped by the outcome you want to measure.

## How we fixed it

We did not find one fix. We fixed each weak point, and then we tied the eval back to user behavior.

### Pairwise comparisons, with the order swapped

A score from 1 to 10 has no anchor. A 7 this week is not the same as a 7 next month, and small prompt changes can shift the whole scale. We replaced the score with a pairwise question: here are reply A and reply B, which one is better for this user?

LLM judges also prefer the reply in a fixed position, often the first one. So we asked every question twice, with the order swapped, and we kept only answers that agreed:

```python
def compare(judge, context: str, a: str, b: str) -> str | None:
    first = judge(context, reply_1=a, reply_2=b)   # returns "1" or "2"
    second = judge(context, reply_1=b, reply_2=a)
    if first == "1" and second == "2":
        return "a"
    if first == "2" and second == "1":
        return "b"
    return None  # the judge changed its answer with the order
```

About 15% of comparisons came back as `None`. We counted those as ties. That number is also a useful health check. If it goes up, the judge has trouble with the question.

### Length control

We added two things for length. The judge prompt now says that a longer reply is not better unless the user asked for detail. And we report the win rate in length buckets. For replies of similar length, a new prompt must still win. A win that comes only from longer replies does not count.

### A judge from a different family

We moved the judge to a model family that we never use as a writer. This removed most of the self-preference gap. We still check it. Every month, people blind-rate 200 pairs, and we compare their choices with the judge's choices.

### A golden set that includes the people who left

We rebuilt the golden set from three buckets of equal size:

```python
golden = (
    sample(conversations_that_ended_by_turn_3, 150)
    + sample(conversations_with_3_to_10_turns, 150)
    + sample(conversations_with_10_plus_turns, 150)
)
```

The first bucket changed our results the most. Many prompts that won on long conversations lost on short ones. The first reply matters more than any other reply, and our old eval almost never tested it.

### A link to real behavior

Last, we stopped treating the judge as the final answer. We added two signals from real users and checked them after every ship:

- Did the user reply to the first message?
- Did the user rephrase their question, which often means the reply missed?

We also kept a small group of users on the previous prompt for two weeks after each change. That holdout group is the only thing that measures retention directly. The judge is fast and cheap, so we use it to choose between ideas. The holdout tells us whether the idea worked.

## What I took from this

| Week | Judge score | Median reply length | Day-7 retention |
| ---- | ----------- | ------------------- | --------------- |
| 0    | 6.8         | 38 words            | 41%             |
| 6    | 7.9         | 71 words            | 36%             |
| 12   | n/a (pairwise) | 44 words          | 42%             |

The lesson is not "LLM judges are bad." We still use one every day. The lesson is that a judge is a model, and you optimize against it. Anything you optimize against, you will learn to exploit. The judge has its own biases: length, position, its own style. Your loop will find them faster than you do.

So treat your eval like code that can have bugs. Check what the score correlates with. Check who is missing from your data. And keep at least one number that comes from users and not from a model.
