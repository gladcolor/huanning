---
title: "When AI Writes Software on Demand, What Should We Teach?"
date: '2026-12-28T21:30:00-05:00'
summary: "What is left for us to teach when a tool can be made the moment it is needed? A map made from 1,262 drone photos gave me a hint."
image: media/teaching/software-on-demand/map.webp
---

AI brings education a new challenge. AI agents no longer just run software. They create it on the fly, for the need at hand. If a tool can be written the moment it is needed, how much class time should we still spend on teaching one program? And what should students learn instead?

One of my own projects gave me a hint.

![Part of a map of a town made from drone photos: streets, houses with coloured roofs, and trees](media/teaching/software-on-demand/map.webp)

*Part of one map made from 1,262 drone photos.*

An AI agent processed the photos and produced this map entirely with open-source tools. When those tools lacked a function, however small, the agent wrote it on the spot. No commercial mapping software was used.

My part was mostly to look at the pictures and say what was wrong. Here are four of my remarks from this project, and what came of them.

### "This house is warped."

![The same roof twice: with a warped edge, and with a straight edge](media/teaching/software-on-demand/house.webp)

*The edge of this roof is straight in the real world. It must be straight on the map.*

### "The seam lines don't avoid the houses."

![The same houses twice: with seam lines that run across the roofs, and with seam lines that go around them](media/teaching/software-on-demand/seams.webp)

*Two photos see a roof from two sides. Join them on the ground, not across the roof.*

### "The raised water tank is deformed."

![The same raised water tank twice: deformed, and whole](media/teaching/software-on-demand/tank.webp)

*A tall object leans differently in every photo. Take it whole, from one photo.*

### "Tone curves are usually adjusted in segments."

![The same white roof three times: in the photo, turned grey, and white again](media/teaching/software-on-demand/tone.webp)

*Left: the photo. Middle: one correction for all tones made the white roof grey. Right: the bright tones have their own correction.*

The agent looked for the cause each time and wrote new code to fix it, often after several tries. None of my remarks named a button or a menu. Three came from knowing what a good map looks like. One came from knowing how the method works.

## Do we still need to teach ArcGIS?

I have no firm answer. One project is not proof, and many employers still ask for it.

But a program comes with the functions that its maker chose to build. An agent can write a missing one when it is needed. Someone must still know what to ask for, and whether the result is right. So knowing the principle now seems to matter more than knowing the operation.

Class time is limited. Should it go to principles, to standards, or to operation? This is one possible balance:

| Less time | More time |
|---|---|
| Which button to press | Why the method works |
| The steps of one program | What a good result looks like |
| Repeating a tutorial | Finding a fault and naming it |

## Your turn

![A yard beside a pink roof with a fault in the map](media/teaching/software-on-demand/quiz.webp)

*What is wrong here?*

## Not too early, not too late

Is this example ahead of its time? Perhaps. If we drop the software too early, students may lack skills they still need. If we wait too long, we train them for work that agents already do.

How can teaching keep pace with AI agents? I am still asking:

- Can students learn to judge without first doing the work by hand?
- A second AI agent found the fault above, not me. Will people stay the better judges?
- How do we test judgment? Perhaps with a page of pictures: which one would you accept, and why?

Perhaps a small step is possible now: keep the software course, but in every class show one good result and one bad result, and ask students to explain the difference.

In [an earlier post](../2026-11-24-ai-for-education/) I wrote that the work has moved from making to judging. This map is my example. To know why, and to know right from wrong: perhaps that is what we should teach first.
