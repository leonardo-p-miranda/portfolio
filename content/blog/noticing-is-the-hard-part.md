---
title: Noticing Is the Hard Part
slug: noticing-is-the-hard-part
date: 2026-12-15T12:00:00
summary: AI made building software fast. It didn't make anyone care. On obsession with the problem, obsession with the solution, and the small things nobody asks for.
readingTime: 4 min
cover: /assets/img/blog/noticing-is-the-hard-part.svg
---

I wish I were better at writing, or at video. Ira Glass calls this [the gap](https://www.brainpickings.org/2014/01/29/ira-glass-success-daniel-sax/): your taste is ahead of your skill, and for a while your own work disappoints you. So this is me building in public anyway.

In software, AI is closing that gap from the skill side. Starting a SaaS has never been easier. One person can ship in a weekend what used to take a team a quarter, and Sam Altman [expects a one-person billion-dollar company](https://fortune.com/2024/02/04/sam-altman-one-person-unicorn-silicon-valley-founder-myth/) soon. When anyone can build, building stops being the advantage.

Good software used to come from teams of specialists. A researcher sat with users. A designer drew the flows. A UX writer chose the words on every button. A front-end engineer fought for the spacing, and QA clicked through the edge cases nobody else would. Now, with AI, one person can cover all of it. That isn't only a loss. In *The Mythical Man-Month*, Fred Brooks argued that [conceptual integrity](https://martinfowler.com/bliki/MythicalManMonth.html), a system that feels designed by one mind, matters more than anything else in design. A single builder can get there, but only by paying the attention a whole team used to pay.

I think that takes obsession, of two kinds.

## With the problem

Richard Hamming, in [*You and Your Research*](https://gwern.net/doc/science/1986-hamming), noticed that people who did great work kept their problem in mind day after day, until their subconscious worked on it too.

At [Mevi](https://mevi.pro), the problem is the front desk of a small clinic. Spend enough time there and you see that the receptionist lives in WhatsApp, confirming, rescheduling and answering. So we put WhatsApp inside Mevi. MeviZap saves her a tab switch dozens of times a day. Nobody asked for it, and you only see the need if you keep watching the problem.

![MeviZap: the clinic's WhatsApp inbox inside Mevi, each conversation next to the patient's next appointment](/assets/img/blog/noticing-is-the-hard-part/mevizap.png)

*MeviZap. The clinic's WhatsApp, inside the agenda, next to the patient's next appointment.*

Most of what's good in Mevi came this way: from real people with real needs, and a lot of back and forth with them. A request is rarely the answer as asked. Each one is a small design problem. What does this person actually need, and where does it fit so that everything else still makes sense? Answer that well, again and again, in [short feedback loops](/blog/why-xp-still-matters), and the product starts to lean toward how clinics really work, not how I imagined they did. Nothing I could plan alone beats that.

## With the solution

Dieter Rams wrote that [good design is thorough down to the last detail](https://www.vitsoe.com/us/about/good-design), and that this care is a form of respect for the user. I'll notice a small button, in a flow almost nobody uses, sitting 3px off, and stop to fix it. On a roadmap it makes no sense.

What changed is that the fix now takes a minute. AI made the doing almost free. It didn't make noticing any cheaper, and noticing comes from caring about the problem and the work long after it's "good enough".

![The Mevi patient record in June 2026, above, and in December 2026, below](/assets/img/blog/noticing-is-the-hard-part/patient-june-vs-december.png)

*The same patient record in Mevi, June (top) and December 2026. Almost none of the difference came from one big redesign. Most of it was small things, noticed one at a time.*

A lot of software works now. Only some of it is good, and the difference is people who notice small things and fix them.
