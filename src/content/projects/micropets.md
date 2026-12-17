---
title: MicroPets Runner
client: MicroPets (CUBIX)
year: '2022'
role: Assistant Project Manager & GDD Author
category: ['Game', 'Mobile App']
excerpt: Eight-month Waterfall game delivery launching 99.8% crash-free at 4.6 stars
description: Authored the Game Design Document and executed an end-to-end Waterfall build to 100% of predefined scope on schedule and budget.
image:
  src: /images/micropets.webp
  alt: MicroPets endless runner mobile game character and map
  width: 900
  height: 675
services: ['Waterfall delivery', 'Game design (GDD)', 'QA & release control']
technologies: ['Unity', 'C#', 'Node.js', 'JavaScript', 'MongoDB']
results:
  - value: '99.8%'
    label: Crash-free rate at launch across target devices
  - value: '4.6★'
    label: Average App Store rating in first three months
  - value: '+25%'
    label: Increase in measured client satisfaction
featured: false
order: 11
draft: false
---

## Overview & system context

MicroPets Runner is a hyper-casual endless runner built for mobile players using Unity and C# on the client, backed by Node.js, JavaScript, and MongoDB. Unlike open-ended live-ops games, this engagement was scoped as a fixed-timeline, fixed-budget build with a defined launch target and strict performance expectations across mobile devices.

Everything depended on getting the core feel right—responsive controls, readable environments, balanced power-ups, and a difficulty curve that kept players coming back without feeling unfair.

## The problem & constraints

Hyper-casual mobile games live or die in the first 30 seconds of play, and fixed-scope game builds rarely absorb late design changes gracefully. Three constraints guided execution:

- **Zero tolerance for schedule or budget drift.** The entire build had to hit its exact 8-month delivery window with 100% of the predefined feature scope intact.
- **Mathematical gameplay tuning.** Speed progression, obstacle spacing, and power-up timing had to scale smoothly as runs got faster.
- **Device stability at launch.** A crash-heavy release quickly sinks App Store ratings, so QA verification had to cover target devices thoroughly before submission.

## My role & ownership

I authored the Game Design Document (GDD) and governed the full Waterfall lifecycle across art, engineering, and QA:

- **Authored the Game Design Document.** Documented core gameplay loops, power-up mechanics, asset specs, and the mathematical speed-progression curve so developers and artists worked from one clear blueprint.
- **Managed phase-gated Waterfall delivery.** Led the project sequentially through Requirements, Design, Implementation, Verification, and Maintenance, making sure each gate cleared cleanly before moving on.
- **Owned stakeholder reporting and QA sign-off.** Ran regular milestone demos and tracked defects tightly heading into store submission.

## Key decisions & trade-offs

- **Chose Waterfall over Agile for a fixed-scope build.** While Scrum works well for evolving products, MicroPets had locked requirements, fixed budget boundaries, and sequential art-to-engine dependencies. Phase-gated Waterfall gave both the team and client total predictability on scope, cost, and dates.
- **Locked difficulty math inside the GDD before implementation.** Defining the speed-progression curve upfront prevented weeks of subjective back-and-forth during development, letting QA focus on tuning feel and eliminating launch-blocking crashes.

## What shipped

A complete, launch-ready endless runner mobile game delivered on the exact 8-month schedule, meeting 100% of predefined scope on budget across Unity, Node.js, and MongoDB.

## Measured impact & takeaways

- **100% of predefined scope delivered** on time and on budget over the 8-month schedule.
- **99.8% crash-free rate at launch** across target mobile devices.
- **4.6★ average App Store rating** across the first three months post-launch.
- **+25% increase in measured client satisfaction** driven by transparent milestone reporting.

**Key takeaway:** Methodology should fit the contract and constraints, not the other way around. When scope and launch dates are locked, disciplined Waterfall planning plus a tight GDD beats forcing Scrum ceremonies onto sequential work.
