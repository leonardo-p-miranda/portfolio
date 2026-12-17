---
title: Convention over configuration is an accessibility feature (for my brain)
slug: convention-over-configuration-adhd
date: 2026-12-17T12:00:00
summary: On Rails, Omarchy, Vue, ADHD, and liking the tools of a man I strongly disagree with.
readingTime: 9 min
---

It's 1:40 a.m. I've spent three hours comparing terminal fonts. I've read two Reddit threads about whether ligatures are "a crutch." I have seventeen tabs open, and one of them is a dotfiles repo from a stranger in Finland whose setup I now want more than I've wanted most things in my life.

I haven't written a line of code.

By tomorrow I'll have given up on the whole setup. Nothing broke. My brain just ran out of reasons to keep going before the fun part started.

This post is about that moment, the point where I give up. It took me a framework, an operating system and a fair amount of discomfort about one particular person to figure out what was going on.

## Chapter 1: I was forced to use Rails, and that was lucky

Two years ago I joined a company that used Ruby on Rails, so I had to use it too. I knew nothing about it.

So I did what you do. I bothered my colleagues, read the guides and went through a few other materials. The surprising part was that **it all made sense.** It didn't feel like magic. It felt *reasonable*.

The [Rails Doctrine](https://rubyonrails.org/doctrine) puts it in writing. "Optimize for programmer happiness." "Convention over configuration." And my favorite: **"The menu is omakase."** At an omakase restaurant you don't order. You sit down and the chef decides. You trust that someone with taste has already made a hundred small decisions so you don't have to.

A model called `Patient` lives in `patients`. The controller goes where you'd guess. Tests go where you'd guess. Every Rails app you open, you already roughly know your way around.

What surprised me even more was the culture this produced. The framework has strong opinions, so its community did too. My colleagues argued about conventions, architecture, where logic *belongs*. They were opinionated and principled, and sometimes annoyingly certain. After years of "it depends," it was **refreshing**. Those conversations had a direction to them. You could disagree with a convention, but at least there *was* one to disagree with.

## Chapter 2: about the chef

You can't spend time in the Rails community without meeting David Heinemeier Hansson, its creator.

DHH's software ideas are sharp, coherent and well argued. His political ideas are something else. There was the 2021 ["no societal and political discussions" policy at Basecamp](https://world.hey.com/jason/changes-at-basecamp-7f32afc5), after which about a third of the company left. And there have been more recent posts on immigration and culture that many people, me included, find genuinely ugly.

To be clear: **I strongly disagree with him.** This isn't one of those posts that says "he has some points." On those topics, I don't think he does.

And it isn't abstract for me. I lived in Denmark, his own country, as an immigrant with Middle Eastern features. I was exactly the kind of person those posts are about. So when he writes about who belongs in Copenhagen, I don't read it as a policy debate. I read it about myself.

But when he writes about software (monoliths, convention, getting rid of needless complexity, programmer happiness), I keep nodding. That's uncomfortable. It's supposed to be.

Then the community started pulling apart. A conference moment, threads and talks all asking the same thing: *should we all just leave Rails?*

I didn't leave. Not because I didn't care, but because the thing I loved about Rails was never about him. Or so I told myself. (More on that later.)

## Chapter 3: then came Omarchy

In 2025 DHH released [Omarchy](https://omarchy.org), an opinionated Linux setup built on Arch and Hyprland. The name, of course, is a pun on *omakase*.

I had every reason to stay away. The author was the guy from Chapter 2. There were real security concerns about installing a whole OS configuration from one person's scripts. And it was all happening in a year when I was thinking hard about where the tech industry, and the world, is heading with AI.

I installed it anyway.

**It felt exactly like Rails did.** I booted it and it was simply *ready*. The keybindings were already there, the theme was already nice, and the tools were already picked. I was being productive before I'd made a single decision. I'd tried tiling window managers before and always quit somewhere between "edit this config file" and "now learn what a compositor is." This time I skipped all of that.

So I had to ask myself honestly: **why do I keep falling for this person's tools when I can't stand his opinions?**

## Chapter 4: the answer was in my diagnosis

I have severe ADHD.

ADHD is not "being distracted by squirrels." The research describes it mostly as a problem with **self-regulation and executive function**, the machinery that keeps you going toward a goal when the reward isn't here yet ([Barkley](https://www.russellbarkley.org/)). There's also solid evidence that the brain's **dopamine reward pathway** works differently in people with ADHD ([Volkow et al., 2009, *JAMA*](https://jamanetwork.com/journals/jama/fullarticle/184513)). And a well-known model describes **delay aversion**: a strong dislike of waiting for rewards, which leads people to avoid or drop out of situations where the payoff is far away ([Sonuga-Barke, 2002](https://doi.org/10.1016/S0166-4328(01)00432-6)).

Now think about what configuration actually is:

> Explore → compare → read → try → break → research → decide → repeat ×200 → *finally* get to use the thing.

That's a long tunnel of decisions with the reward at the very end. For a typical brain, the tunnel is boring. For mine, **the tunnel is where I give up.** My reward system checks out halfway through, and I'm left with seventeen tabs and nothing working.

Convention over configuration takes the tunnel away:

> Install → it works → small win → small win → *now* I'm hooked → now I'll happily customize the edges.

A good default gives you **the reward first**. By the time you hit something you want to change, you're already invested, and an invested ADHD brain can hyperfocus on anything.

So that's my thesis. **For me, convention over configuration isn't a style preference. It's an accessibility feature.**

## Chapter 5: I'd been doing this for years without noticing

When I started in frontend, the big choice was React or Vue. Everyone said React. I picked Vue, and couldn't have told you why.

Now I can. React calls itself ["a library"](https://react.dev) and leaves the router, state and structure to you. Vue calls itself ["the progressive framework"](https://vuejs.org/guide/introduction.html) and ships the obvious path. Same pattern, years before I had words for it.

## Chapter 6: now let me argue with myself

A post that only praises the idea isn't worth much, so here are the problems with mine.

**1. "Choice overload" is weaker science than it sounds.** [*The Paradox of Choice*](https://en.wikipedia.org/wiki/The_Paradox_of_Choice) (Schwartz, 2004) made "too many options makes us miserable" famous. But a [meta-analysis by Scheibehenne et al. (2010)](https://doi.org/10.1086/651235) found that, averaged across studies, the effect was close to zero. It depends heavily on context. So my claim isn't "choice is bad for everyone." It's narrower: **a long gap before the payoff is bad for me.** That's a claim about one brain, and I'm keeping it that small.

**2. ADHD doesn't come in one shape.** The Linux "ricing" scene, people who spend weeks perfecting their desktop, is *full* of ADHD folks. For some brains, configuring *is* the dopamine. Hyperfocus can land on the tunnel itself. My experience isn't universal, and I'd be wary of anyone (me included) who makes it sound universal.

**3. Omakase means trusting the chef's taste, and his values come along with it.** Conventions aren't neutral. They're one person's or one community's preferences, frozen in place. Most of the time that's fine. But "the menu is omakase" also means *you don't get to change the menu*. When your needs don't match the chef's, you hit the "off the Rails" cliff, where leaving the conventions costs far more than following them ever saved.

**4. "I only take the software" is a choice, and it costs something.** Every install, every talk and every enthusiastic blog post (hi 👋) adds to someone's platform. I don't think the answer is to drop every tool made by someone whose politics I hate. If we audited everything, we'd have no tools left. But I don't get to pretend the separation is free, either. The honest version: *I use these tools, I'm aware of the cost, and I'm loudly not on board with the rest.*

**5. Security doesn't disappear because something is convenient.** Running an install script for a full OS configuration means trusting a lot of code. Omarchy is basically someone's very nice dotfiles. Read what you run, and know what you'd lose if it went wrong. Convenience is exactly when your guard is down.

**6. Am I just outsourcing my taste?** Maybe a little. But I don't think taste is lost by starting from someone else's defaults. You build taste by *using* things and then noticing what bugs you. I never developed taste in window managers because I never got far enough to have opinions. Starting from defaults is how I finally got there.

## Chapter 7: what I'm taking from this

This isn't really about Rails, Omarchy or Vue. It's about a rule I didn't know I'd been following:

> **Pick tools that let you win before you get bored.**

And then:

- **Customize the edges, not the foundation.** Change the theme, not the architecture, at least until you're hooked.
- **Defaults are a kindness.** When you build things (APIs, design systems, onboarding flows), remember that somebody with a brain like mine will try them at 1:40 a.m. Ship good defaults.
- **Know why you like what you like.** For years I thought I just "had preferences." It turns out I had a coping strategy. Naming it made me better at picking tools, and kinder to myself about the ones I gave up on.
- **You can like the menu and still criticize the chef.** That doesn't make you a hypocrite. You just have to be honest about both.

That old terminal-font rabbit hole doesn't scare me anymore. I don't need to win that fight. I just need someone to have already picked a decent font, so I can get to the part where my brain wakes up.

The menu is omakase, and some of us need that more than others.

---

### References

- Rails Doctrine: https://rubyonrails.org/doctrine
- Omarchy: https://omarchy.org
- Jason Fried, "Changes at Basecamp" (2021): https://world.hey.com/jason/changes-at-basecamp-7f32afc5
- Barkley, R. A. *Taking Charge of Adult ADHD* (2010)
- Volkow, N. D. et al. "Evaluating Dopamine Reward Pathway in ADHD." *JAMA* 302(10), 2009
- Sonuga-Barke, E. J. S. "Psychological heterogeneity in AD/HD — a dual pathway model." *Behavioural Brain Research* 130, 2002
- Schwartz, B. *The Paradox of Choice* (2004)
- Scheibehenne, Greifeneder & Todd. "Can There Ever Be Too Many Options? A Meta-Analytic Review of Choice Overload." *Journal of Consumer Research* 37(3), 2010
- Vue introduction: https://vuejs.org/guide/introduction.html · React: https://react.dev
