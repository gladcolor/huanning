---
title: "When AI Writes Software on Demand, What Should We Teach?"
date: '2026-12-28T21:30:00-05:00'
summary: "What is left for us to teach when a tool can be made the moment it is needed? A map made from 1,262 drone photos gave me a hint."
image: media/teaching/software-on-demand/map.webp
---

AI brings education a new challenge. AI agents no longer just run software. They write it on the fly, for the need at hand, even when it is complex. If a tool can be made at any moment, how much class time should we still spend on teaching one program? And what should students learn instead?

A recent project gave me a hint. Its goal was a true orthophoto: a map made from drone photos that shows every place from straight above.

![Part of a map of a town made from drone photos: streets, houses with coloured roofs, and trees](media/teaching/software-on-demand/map.webp)

*Part of one map made from 1,262 drone photos.*

An AI agent did everything with open-source tools, from processing the photos to drawing the map. It used no commercial aerial mapping software. (Perhaps a moment of silence for the vendors.) Whatever function I needed, large or small, the AI could write it within minutes. Of course, it also built on many open-source libraries and improved some of them.

My part was mostly to look at the pictures and say what was wrong. Here are four of my remarks.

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

## It did not stop at the place I pointed to

The agent looked for the cause each time and wrote new code to fix it, often after several tries.

It also went further. However small the fault, the agent searched the whole map for others like it and wrote code to fix them. For example, I pointed out a thin white line along a seam beside a house. The agent found the cause, changed the program, and then checked more than 12,000 seams across the map. Doing that by eye, one seam at a time, would be very hard.

![The same seam beside a house twice: with a thin white line, and without it](media/teaching/software-on-demand/line.webp)

*The same place before and after the fix. The arrow points to the line.*

Apart from the AI subscription, the whole project used no software that costs money. My four remarks came mainly from two things: knowing what a good image map looks like, and knowing the methods and principles that produce one.

## Do we still need to teach Metashape, Pix4D or ArcGIS?

I have no firm answer. One project proves little, and many employers still ask for certain commercial programs.

But commercial software comes with the functions that its vendor provides. If one is missing, you can ask the vendor to develop it. The vendor may say no. Even if the answer is yes, the soup will be cold by the time the process is over. With AI, the function would be ready before I finished my email to the vendor.

Of course, you must know what you want, what the standard is, and whether the result is right. So understanding the principles now seems to matter more than knowing the operation.

Class time is limited. This is one possible balance:

| Less time | More time |
|---|---|
| Which button to press | Why the method works |
| The steps of one program | What a good result looks like |
| Repeating a tutorial | Finding a fault and naming it |

## Not too early, not too late

Is this example ahead of its time? Perhaps. I say this after more than ten years of technical and management work in aerial surveying. If we drop the software too early, students may lack skills they still need. If we wait too long, we train them for work that AI already does.

How can teaching keep pace with AI agents? I am still asking:

- Can students learn to judge without first doing the work by hand?
- Some of the faults were found by another AI agent, not by me. Will people always judge better than AI?
- How do we test judgment?

Perhaps a small step is possible now: keep the software course, but in every class show one good result and one bad result, and ask students to explain the difference.

Know the principles, and know what makes a result good or bad: perhaps that is what students need to learn first.
