---
title: Modified Alexa
description: Flashed custom firmware to Amazon Echo Dot 2nd Gen 
pubDate: 2026-11-18
heroImage: ../../assets/alexa.JPG
updatedDate: 2026-11-18
---

Home assistant has a major drawback in that it's difficult to use with previously established voice assistants. However, I caught the news of a repository, [EchoMuse](https://github.com/wilbowes/EchoMuse), that included custom firmware for an amazon echo dot 2nd generation. I had two laying around so I tried it on both. In a few hours I was able to get both working with a custom wake word running a Home Assistant hosted voice assistant.

The first step was to unlock the device with [FireBreak](https://github.com/bboe/firebreak). Then it was possible to flash the client side of EchoMuse to the dot. Then you need the server side of echomuse to talk to the "satellite" device we just created. I ran this on my docker stack that already hosts Home Assistant and from there you just configure EchoMuse to run with their built in voice assistant which can be configured to run with many voice-to-text, text-to-voice, and conversation agents. EchoMuse client also allows you to change the color of the ring on the echo dot when you say the wake word.