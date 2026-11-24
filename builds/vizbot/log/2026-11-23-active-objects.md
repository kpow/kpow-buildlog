---
date: 2026-11-23
title: "StackChan rebuilt as Active Objects, v3.12.1"
tags: [stackchan, firmware, release]
media:
  - { src: media/active-objects-diagram.jpg, kind: diagram }
---
StackChan's firmware was example code stitched together, and every piece assumed it owned the chip. Phantom head taps, freezes and dropped voice turns came from those pieces colliding, so patching one symptom at a time never held.

Rebuilt it on the Active Object pattern, moving one subsystem per stage:

- **TouchAO:** hears about every servo move, LED flash, amp and mic switch, and takes its reference only when the head is still. A cold boot used to set off about 17 phantom contacts a minute.
- **MotionAO:** every head move goes through one queue, so a nod no longer freezes the loop.
- **AudioAO:** one owner for the mic and speaker.
- **BusAO:** every I2C user takes the lock or skips. The base LEDs dropped from about 420 bus writes a second to 30.

The bar stopped being a 24 hour soak. Now it's an interaction suite that fires every feature once, then all at once, with guided head taps and three minutes hands off. The first full run failed a hold because an idle drift move started under my hand and touch threw the contact away. The drift now waits while a finger is on the head, and the suite passed 17 of 17 from a cold boot.

Every board also got a dead-WiFi check. If the router stops answering while WiFi still says connected, the bot rejoins on its own.

> **Note:** docs/firmware-rules.md has five rules that keep new features going through an owner instead of around one.
