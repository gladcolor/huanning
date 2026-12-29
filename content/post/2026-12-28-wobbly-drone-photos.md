---
title: "AI Straightened My Wobbly Drone Photos"
date: '2026-12-28T23:30:00-05:00'
summary: "A shaking drone gave us photos in which walls sway and roofs ripple. A first try with AI this year made them just about usable. A second try, a few days in December, brought back about 90 percent."
image: media/post/wobbly-drone-photos/tiles.webp
tags:
- Drones
- Computer Vision
- AI Agents
- Human-AI Teaming
---

This floor is a plain checkerboard. On the left you see it as the drone photographed it. On the right is the same photo after I repaired it with the help of AI.

![A checkerboard floor twice: with wavy, bent tiles, and with straight, square tiles](media/post/wobbly-drone-photos/tiles.webp)

The drone was shaking when it took this photo. Its camera records a photo row by row, so each row caught a slightly different view. The result looks as if the camera had walked home drunk: walls sway, and roofs ripple.

## The first try

Earlier this year I asked AI to repair these photos. Time was short, and our approach was rather clumsy. It brought back perhaps 60 to 70 percent of the picture. The photos were just about fit to look at, and the processing that followed only just worked. I wrote about [that first try](../../project/jello-correction/) at the time.

## The second try

At the end of the year I wanted to close the project, so I spent a few more days on it with AI. To my surprise, we got back about 90 percent, judged by my own eye.

![Houses and yards seen from above, twice: with wavy roofs and walls, and with straight ones](media/post/wobbly-drone-photos/yard.webp)

*Left: the photo from the drone. Right: the same photo after the second try.*

![A house with a dark roof beside a lane, twice: with wavy edges, and with straight edges](media/post/wobbly-drone-photos/house.webp)

*The roof, the walls and the yard have straight edges again.*

![A white pickup truck seen from above, twice: bent out of shape, and in its true shape](media/post/wobbly-drone-photos/car.webp)

*Even a parked pickup has its shape back.*

It is not perfect. Some plants still look smeared. But apart from them, most of the geometry is back.

## What changed

The photos are the same as half a year ago. What changed is how far I could take them with AI.

Just thinking about the mathematics behind this repair gives me a headache. AI did the heavy calculation. My part was to look at the pictures, say what was still wrong, and ask for more. How it works is a story for another day.

In the age of AI, we really can do more than before.
