---
title: "Quarry: Multiplayer Game with Perception-Based AI"
previewImage: /images/quarry/gameplay.png
previewAlt: First-person Quarry prototype with a handheld stats monitor and a nearby creature
author: Nathan McMillan
period: Summer 2026
pubDatetime: 2026-11-26T00:00:00-05:00
featured: true
draft: false
tags:
  - project
  - Unreal Engine 5
  - AI Perception
  - StateTree
  - PCG
  - Blender
description: >-
  In Quarry, enemies hunt players by sight and sound in procedurally generated caves. Inspired by Alien: Isolation, I built a dual-AI system in Unreal Engine 5 that controls the pace of the threat and how the hunter searches for players.
timezone: America/New_York
---

![Unreal Engine’s StateTree debugger showing a Quarry enemy waiting during a search.](/images/quarry/statetree-debug.png)

## How the hunt works

I took inspiration from *Alien: Isolation* when designing two parts of the enemy AI. One controls how much pressure the player is under during an encounter. The other handles the hunt itself. Unreal Engine 5's AI Perception supplies sight and sound cues, and StateTree controls how the hunter responds. As the search escalates, the hunter uses those cues to infer where a player might be.

## Multiplayer and cave generation

I built the multiplayer inventory system and used Unreal's replication system to keep gameplay and animations in sync across players' screens. I generated the cave environments with Unreal's Procedural Content Generation (PCG) framework and created models in Blender.

![Generated cave tunnels in the Unreal Engine editor, with white spline paths tracing the tunnel layout.](/images/quarry/pcg-cave.png)
