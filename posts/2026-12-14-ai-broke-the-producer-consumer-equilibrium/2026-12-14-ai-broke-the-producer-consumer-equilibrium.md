---
layout: post
title: "AI broke the producer-consumer equilibrium"
categories: blog
description: My thoughts on how AI broke the balance between the people who produce work and the people who review it, and how we can restore it.
tags:
- blog
- ai
- engineering
---
A collaborative environment involves people producing ideas, proposals and other bodies of work that their peers are tasked with reviewing and validating.

If you value other people's time as much as your own, a healthy interaction needs some form of proportionality between the time and effort that each party — the producers and the consumers — invest in the process. It's a basic principle of mutual respect.

While there is no magic ratio that defines what exactly is expected of each party, it's common sense that intellectual work takes more time to produce than it takes to consume.

This is the producer-consumer equilibrium.<!--more-->

## In the old world

Software engineering teams rely on people producing technical proposals and submitting code changes in pull requests, which other people must then consume and review.

That process is taxing for both parties. The job of the producer is obvious, as they must do all the research, decide the direction and actually put pen to paper (or code to screen).

But it's also a big deal for consumers, who are asked to stop what they're doing, often switch to a completely different context, understand the nuances of the problem space, and sign off on the direction chosen, becoming responsible and accountable for the outcomes.

People have always been able to produce large quantities of small artefacts, like an RFC with a couple of paragraphs or a PR touching a dozen lines, in a relatively short period of time. Getting them reviewed was feasible because the onus put on the reviewers was proportionally small.

> This precious equilibrium was never really designed. It was a side effect of how long things took.

Larger bodies of work were few and far between. Producing a 3,000-line pull request or a 20,000-word technical document required a huge time commitment, which acted as a natural filter for what was worth focusing on and what earned the author the legitimacy of asking other people to invest their time in reviewing it.

But this precious equilibrium was never really designed. It was a side effect of how long things took.

## The equilibrium is gone

AI has completely upended this. The barrier to generating vast bodies of work has vanished, and people suddenly gained the superpower to produce in minutes what used to require days or weeks of deep thinking.

Used incorrectly, this superpower can lead to people producing large quantities of work they don't truly understand, with the reviewer being the first human in the chain to actually study and digest the material.

But brain cycles are finite, so past a certain point, reviewers start offloading their job to agents too, and you're left with AI reviewing AI with no human really in the loop, and people demoted to burned-out, clueless meat proxies that are just rubber-stamping each other's agents.

Bryan Cantrill describes these dangers much better than I can in [Oxide's guidelines for using LLMs](https://rfd.shared.oxide.computer/rfd/0576#_llms_as_writers), which I highly recommend reading.

LLMs have broken the producer-consumer equilibrium, and I think humans must put in the work to restore it. For a lot of teams, doing it successfully may be the difference between thriving in the AI age and getting eaten by the slop.

So how do you do that?

## Be honest

To be perfectly clear, I believe that AI is the most powerful and transformative tool we've seen in generations, and of course you should use it as part of your work. But you should always be clear about the part you played.

Are you presenting something that comes from you, that you shaped with the help of AI to pressure-test, validate and iterate? Or are you relaying what your agent gave you, without taking the time to really comprehend and challenge the result?

I'm generally not interested in what your Claude has to say — I have one too, and so does everyone else. So if I'm reading what your agent wrote, and my feedback goes straight back into it, I might as well cut out the middleman and talk to mine directly.

Being upfront about your involvement lets the people reviewing your work decide what role they want to play, and how to prioritise it against everything else on their plate.

## Be sceptical

It's easy to start trusting your agent's judgement more than your own. Don't. You should work from a position of scepticism and assume your agent might be wrong until it proves it's right. Don't mistake its ability to converse about anything for it being right about everything.

> Don't mistake its ability to converse about anything for it being right about everything.

The good news is that agents themselves can help you sharpen that judgement. I believe that aiding human learning is one of the areas where AI can have the most profound impact. You can use it to go as deep or as broad as you want, on any topic imaginable, at the pace that's right for you, with absolutely no judgement from anyone about the questions you're asking or your prior knowledge.

Use that. Work with AI to exercise your critical thinking rather than offloading it.

## Be human

The big promise of AI is that it takes care of the boring, mechanical parts of your job, letting you focus on what really matters. That's great.

The trap is losing sight of what it is that matters, and handing everything over to your agent in pursuit of the false goal of doing more.

Say you're writing a proposal for a new feature, or implementing a big architectural change to a codebase. Those aren't the mechanical parts of the job — that is the job. Those are the times when your team needs _you_, with your unique perspective, historical context, organisational awareness, and everything else human about you. Don't lose that.

Take the time to really tell the story in your own voice. Forcing yourself to do it also tells you whether you understand the problem and the solution well enough to explain them yourself, which is what you're asking your reviewers to do.

If you can't, you're not ready to share it.

## Be accountable

Whether you've hand-crafted every single word or used a swarm of agents to do it, the output is yours and you're the one responsible and accountable for it.

This is why I don't think of my agents as a team of interns or juniors. I don't anthropomorphise them by giving them names, roles and avatars, as I find it creates the illusion that the accountability is shared. It isn't.

Agents are tools. Incredibly powerful ones, but tools all the same. They're closer to a hammer or a wrench than to a colleague. They help you produce your work, but it's still your work.

The only other people who share that accountability are the ones who review and sign off on your work. When you throw it over the wall without really understanding the tradeoffs, you're handing your share of the risk to them without asking.

## Be curious

Restoring the equilibrium does not mean going back to the industry practices we had a couple of years ago, because that world doesn't exist anymore. On the contrary, it's about looking ahead and acknowledging that we're all laying down the tracks while the train is moving.

Be open-minded and question how your team works. Try new ways of creating and reviewing until you land on something that feels right.

To me, what feels right is a combination of tools and processes that make AI part of the entire software development lifecycle (including reviews), while keeping people in the loop and at the centre.

The equilibrium existed by accident. Now we have to create it on purpose, in the way we work and in the tools we build. But mostly, in how we show up for each other.<!--tomb-->
