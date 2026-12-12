---
title: "I Stopped Writing Code. I Started Gardening."
excerpt: "After 14 years of writing code by hand, my job is now to define, guide and verify the work of AI agents. What changed, what I use, and what I miss."
---

I didn't notice the exact day I stopped writing code by hand. It happened when I moved to smaller projects: monorepos in TypeScript, with Angular frontends. Clean integrations, real modularization, Single Responsibility applied the way the books describe it. I gave an agent a task in that code and it worked. Nothing special: a new feature that touched a few modules, the backend logic, the Angular component and the tests. I opened the diff expecting to rewrite half of it. I didn't need to. That convinced me right away.

Today I describe my job with a word I keep hearing: I'm a gardener. I don't plant every line anymore. I prepare the soil, I decide what should grow and I prune what grows wrong. The agents do the growing.

## Before

For 14 years, writing code was my job and also the part I enjoyed most. I worked on backend, full-stack and platform, mostly in Java with IntelliJ. What I loved most was the focus: hours inside a problem, trying, failing, until it finally clicked and the code did what I had in my head.

I never thought this part of the job would be the first one to go.

## The shift

It started small. The first thing I gave to AI was unit tests, the part of the job nobody fights for. It was useful, it saved time and I still wrote all the real code myself.

The jump from there to where I am today was huge and it didn't take long.

The models got good and that is only half of the story. The other half is the codebase. In a messy, coupled codebase an agent misses hidden dependencies and breaks code it never read. In small modules with clear boundaries, it does the job well. Good architecture was always a good idea. Now it is also the thing that makes agents useful.

Once I saw that, writing code by hand stopped making sense for most of my work.

## My toolbox today

My setup is simpler than people expect:

- **Claude Code**, in the terminal. This is my main agent.
- **OpenCode**, also in the terminal. I use it sometimes to compare which one works better for certain kinds of tasks.
- **herdr**, a terminal multiplexer. Nothing fancy: several terminals and sessions that survive if I close one by mistake.
- **VS Code**. I don't write code there anymore. I use it to navigate the repo, check the structure, validate changes and review code by hand.

I used IntelliJ for years and it was the right tool when I worked mostly with Java. Now I work mostly with TypeScript and its frameworks and I don't need such a heavy IDE.

The tools are not where the value is, though. The value is in the context I give them: a set of custom skills I built for my work, called pantera-skills. I also keep a lot of `.md` files with the context of what I'm working on. How I structure these skills deserves its own post, so I'll leave the details for later.

## What a gardener does

This is the flow I use, the one my skills encode:

```
╭─────────────╮    ┌─────────────┐    ╭─────────────╮  approve  ┌─────────────┐    ╭─────────────╮
│  You define │ ─▶ │   Grounded  │ ─▶ │ You approve │ ────────▶ │ Tested build│ ─▶ │  You verify │
│  the intent │    │ spec, design│    │ Review: Plan│           │  and review │    │ the outcome │
╰─────────────╯    └──────▲──────┘    ╰──────┬──────╯           └─────────────┘    ╰─────────────╯
                          └───── change ─────┘
```

The rounded boxes are me. The square boxes are the agent.

I define what I want. The agent reads the code as it is today and writes the spec, the design and the tasks. I approve all of it in one review, before any code exists. Then the agent builds it test first and reviews the result. At the end I check the decisions it made for me.

I approve the plan and I verify the outcome. The agent does everything in between.

## What I miss

If you are a coder, you will miss it. I do.

But we need to be realistic. Agents produce code faster than me and most of the time better. There is still sloppiness and I see it every week. But the models get better every few months and missing the old way doesn't change that.

## Trust without reading every line

This is the part that took me longer to accept. A single change can produce so many edits that reviewing everything line by line is not possible for a human. It is not hard. It is impossible.

I still read some parts line by line: the risky logic and the decisions the agent made for me. What I can't do anymore is read all of it.

So the question changes. It is not "did I read every line?" anymore. It is "what makes this output trustworthy without reading every line?"

My answer, for now:

- **Architecture.** Small modules and the Single Responsibility Principle keep each change small and local. The structure limits how far a mistake can spread.
- **Rules that keep the output small.** One of the tools I use is [Ponytail](https://ponytail.dev), a ruleset that pushes agents to write the least code that works. The agent reuses what exists before it writes anything new. Less code means less to review.
- **My own instructions.** Skills and `.md` files with how I want the work done, written once and applied every time.
- **Gates.** I approve the plan before any code and I verify the outcome at the end.

There are tests, of course. The agent writes them before the code, and I use them. But my trust doesn't come from the tests alone. It comes from the gates and the structure around the agent.

I'm still adapting. Most of what I use came from reading papers, the documentation of the agent tools and posts from people working on this every day.

## What "senior" means now

For me, being senior is no longer about the code I produce. It's about judgment: knowing what should be built, giving the agent the right context, designing the structure that keeps its changes small and knowing when the output is wrong.

I miss writing code. I don't miss it enough to go back.

Next time: how I built the skills that make this work.
