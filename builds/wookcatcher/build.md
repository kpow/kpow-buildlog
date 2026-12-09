---
slug: wookcatcher
title: wookcatcher
status: active
kind: hybrid
summary: A kaleidoscope you wear to shows. Turn it. Swipe it. Get lost.
stack: [ESP32-S3, ESP-IDF, PlatformIO, FreeRTOS, SolidCraft]
tags: [wearable, display, firmware]
repo: kpow/wook-catcher
facts:
  fps: 25
  palettes: 13
  case: 55 mm
hero: media/hero.jpg
heroVideo: media/hero.mp4
started: 2026-12-05
---
A round-screen art medallion to wear at shows: layered mandalas, sacred
geometry and liquid colour that keep moving and never sit still long enough
to burn in. Every unit is an ESP32-S3 on a round touch screen, and they all
build from one codebase.

## The units

- **1.28 pendant:** a Waveshare ESP32-S3-Touch-LCD-1.28 (GC9A01, 240×240) with
  a 500 mAh LiPo, in a printed case. It started as the dev stand-in and turned
  out good enough to wear, so it's a full member of the lineup now.
- **1.75C medallions:** three Waveshare ESP32-S3-Touch-AMOLED-1.75C boards
  (466×466 AMOLED). Due mid-December.

## Two engines

The **wook engine** is the audio-reactive one: a 16-byte look genome drives
stacked generators (CYMA, TUNNEL, PULSE, PLATE, GOO, KALEIDO), a beat clock
and a song arc that builds, peaks, breaks down and reseeds. It runs on the
desktop simulator and the chip from the same C++.

The **Kaleido port** is what the pendant wears today. It started as my
ESP-Mosaico Kaleido app and now runs on both round boards:

> **Note:** the port was inspired by the work of [@trashgirl_art](https://www.instagram.com/trashgirl_art/) and [@strangedreamupstream](https://www.instagram.com/strangedreamupstream/) on Instagram, which is also where I found the word wookcatcher.

- **Sources:** three generated patterns (Lava Cells, Flora, Marbling) painted
  into a 256×256 texture.
- **Symmetry:** Radial, Triangle, Square, Snowflake and Tunnel mirrors, plus
  two drum looks, Cathedral and Acid Bloom.
- **Line plates:** Flower, Rosette, Metatron, Web and Spiral glow in the dark
  gaps behind the picture.
- **Colour:** 13 designed palettes that morph slowly from one to the next.

## Hands on

The BOOT key makes a new random mix on every tap: symmetry, mirrors, zoom,
spin, speed, palette and plate all reroll, and the change glides in over a
second instead of cutting. Hold it 2 s to switch off. Swipe to slide the
picture, twirl to turn the lines, pinch to zoom, and triple-tap for the
controls. A phone page at `wookcatcher.local` comes up only when you ask for
it in Settings, since Wi-Fi costs battery.

## The case

Ø55 mm and 23.3 mm deep, modelled in SolidCraft and printed in five parts. The
back is a jar lid: a threaded M50 ring holds a lid keyed to the carrier, so its
flex tab always sits over BOOT and a loose push-pin presses the button through
it. The battery rides diagonally in a fence on the lid, and a fin loop takes a
cord.
