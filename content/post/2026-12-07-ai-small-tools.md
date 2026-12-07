---
title: "A Tale of Two GPU Tools: Writing Software for Yourself Got Easy, and Old Tools Got a Second Spring"
date: '2026-12-07T14:00:00-05:00'
summary: "One is a 195 KB program for watching GPU usage on my work PC. The other is a set of fan and test tools for an RTX 3090 that keeps crashing. Building them with AI changed how I think about writing software for myself and about old development tools."
image: media/post/ai-small-tools/gpu-s-monitor.webp
tags:
- AI Developer Tools
- GPU Monitoring
- NVIDIA
- Windows
---

Over the past month, I built two small GPU tools with Claude Code, an AI coding assistant. Both started with simple problems: Windows Task Manager couldn't show my GPU usage, and my RTX 3090 kept restarting. The tools themselves are not complicated, but building them taught me a few things.

`nvidia-smi` shows the real usage, but it is a command-line tool with no live graphs. GPU-Z, HWiNFO and similar tools need admin rights, which I don't have on my university computer.

So I built **[GPU-S](https://github.com/gladcolor/GPU-S)**. The S stands for simple:

- It is a single exe of about 195 KB. You double-click it, with no installation and no admin rights.
- The graphs look like Task Manager's, but the GPU is the main subject. They show utilization (including CUDA), memory and temperature, next to CPU, RAM and network, so problems are easy to analyze.
- Its readings match `nvidia-smi`, and the interface is available in 8 languages.

![GPU-S](media/post/ai-small-tools/gpu-s-monitor.webp)

I also have an RTX 3090 at home. It runs an 8-billion-parameter speech synthesis model that generates read-aloud audio for middle school lessons. Since the summer, the card has been unstable. It often crashed even when it was only driving one 4K monitor. I suspected the backplate was overheating, so I needed to record the card's sensors, such as its temperatures and fan speeds.

![The RTX 3090 fan control window](media/post/ai-small-tools/fan-window-en.webp)

## Lesson 1: Small tools for yourself are now easy

In the past, when I ran into a problem like this, I looked online for existing software. If I couldn't find a good fit, I lived with the problem. Writing my own monitoring window with graphs meant reading documentation, trying layouts and working around pitfalls. That often took several days, which was not worth it for a tool only I would use.

That has changed. Small tools like these GPU monitors were ready within minutes of describing what I needed to the AI assistant, and the quality was high. I adjust them as I use them: I notice a problem, take a screenshot, and a few minutes later a new working version is running. Writing a tool for one faulty graphics card and one specific need now takes about as long as drinking half a glass of water.

## Lesson 2: Old development tools get a second spring

Both tools are built with "old" technology:

- **GPU-S** uses C# and Windows Forms, a user interface framework from 2002. It is compiled with the C# compiler that ships with Windows and runs on .NET Framework 4.8, which is preinstalled on every Windows 10 and 11 PC. You don't need Visual Studio or any runtime to install. The result is a single 195 KB file.
- **The fan program** uses tkinter, which is built on Tk from the 1990s. Tkinter is well known, but it has a bad reputation: it looks dated, its layouts are hard to adjust, it has many pitfalls and its documentation is scattered. I had never used it. Apart from the Python documentation and a few textbooks, I had never seen anyone use tkinter to write a practical program.

These old tools fell out of favor mainly because they are unfriendly to people. You have to write a lot of tedious code and remember many pitfalls. Now AI carries that burden, and the tools' original strengths remain:

- **Stability.** The way you write code for them hasn't changed in decades, so what AI learned about them doesn't go out of date. New frameworks change every year, and AI is more likely to write code for the wrong version.
- **No dependencies.** They come with the operating system or the language. There are no packages to install and no conflicts between packages.
- **Plenty of examples.** Decades of examples have built up, and that is exactly the material AI learns best.

So the criteria for choosing a development tool have changed. We used to choose what was easy to write. Now we can lean toward what is easy to run, deploy and maintain, because AI has taken care of the "easy to write" part.

AI also brings an ability we didn't have before: it can take a screenshot and look at the interface itself. The most tedious part of writing a tkinter program is adjusting the layout again and again. Now AI can run the whole loop on its own: change the code, launch the program, take a screenshot, look at it, and change the code again.

Overall, AI has made things far easier for me and for developers like me. Useful little tools can now be made whenever they are needed. Many needs that went unmet before will finally be met.

If you also train models on Windows, give [GPU-S](https://github.com/gladcolor/GPU-S/releases/latest/download/GPU-S.exe) a try. I'd also love to hear about the small tools you have written for yourself.
