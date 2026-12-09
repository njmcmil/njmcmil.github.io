---
title: Ambient Health Feedback Device & App
author: Nathan McMillan
period: February – April 2026
pubDatetime: 2026-04-30T00:00:00-04:00
featured: false
draft: false
previewImage: /images/ambient-health/feedback-lamp.webp
previewAlt: The ambient feedback lamp glowing orange beside a laptop running the iOS app.
tags:
  - project
  - SwiftUI
  - Python
  - FastAPI
  - Raspberry Pi
  - Apple HealthKit
description: >-
  I built a desk lamp and iOS app that turn Apple HealthKit readings into ambient light cues. The lamp shows a wellness update at a glance, and the app explains what prompted it.
timezone: America/New_York
---

I wanted people to be able to notice a wellness update without having to stop and check a phone notification. I built a native SwiftUI app that reads biometric and wellness data from Apple HealthKit. An asynchronous Python backend built with FastAPI connects the app to a Raspberry Pi that drives the lamp.

![The working lamp beside the laptop during development.](/images/ambient-health/feedback-lamp.webp)

## Understanding a light cue

The lamp makes a change visible from across a desk. When someone wants more context, the app’s explanation screen shows the readings behind the current state. I evaluated the prototype with users to understand whether the cues were clear and how much they interrupted the task at hand.

![The app’s explanation screen showing the current state, contributing readings, and what the state means.](/images/ambient-health/app-explanation.webp)
