---
title: PartyShark Marketplace
client: PartyShark (CUBIX)
year: '2022'
role: Assistant Project Manager & Scrum Master
category: ['Mobile App', 'SaaS']
excerpt: Three-sided mobile & web event marketplace with Stripe payouts
description: Delivered a dual-interface marketplace connecting hosts, guests, and event vendors with Stripe flows and club leaderboards.
image:
  src: /images/partyshark.webp
  alt: PartyShark peer-to-peer event discovery and host management platform
  width: 900
  height: 675
services: ['Mobile & web delivery', 'Marketplace architecture', 'Agile & Scrum']
technologies: ['React Native', 'Next.js', 'Node.js', 'DocumentDB', 'Stripe']
results:
  - value: '6 mos'
    label: From scoping to scalable mobile and web launch
  - value: '3-sided'
    label: Unified marketplace for hosts, guests, and vendors
  - value: 'Stripe'
    label: End-to-end ticketing and vendor payout flows
externalUrl: https://www.cubix.co/work/party-shark/
featured: false
order: 7
draft: false
---

## Overview & system context

PartyShark is a peer-to-peer event discovery and host management platform built on React Native, Next.js, Node.js, DocumentDB, and Stripe. Instead of serving a single user type, the platform operates as a three-sided marketplace connecting event hosts, guests, and local vendors inside one shared ecosystem.

Guests use a fast, map-based mobile app to discover events, RSVP, and buy tickets, while hosts and vendors rely on a structured control dashboard to manage event details, bookings, and payouts.

## The problem & constraints

Three-sided marketplaces are tricky because every side expects a different product experience—yet all three depend on the same backend data and payment state:

- **Competing UX priorities.** Hosts needed deep operational controls and payout tracking, while guests needed zero-friction event discovery and checkout.
- **Multi-party payment complexity.** Cover charges, host earnings, and vendor bookings all had to flow accurately through Stripe without reconciliation errors.
- **Tight 6-month launch window.** Scoping, building, and testing both the mobile app and web dashboard simultaneously required careful prioritization to avoid shipping half-finished flows.

## My role & ownership

I managed Agile delivery and Scrum execution across mobile, web, backend, and QA teams from initial scoping through launch:

- **Phased the cross-platform roadmap.** Sequenced core marketplace flows so guest discovery, host controls, and vendor booking all reached launch readiness together.
- **Coordinated Stripe payment integration.** Tracked dependencies across backend and frontend teams for cover charges, ticketing, host earnings, and vendor payout flows.
- **Managed sprint execution and community features.** Kept delivery focused on the core marketplace while ensuring retention features like club and organization leaderboards landed inside the 6-month timeline.

## Key decisions & trade-offs

- **Separated host depth from guest speed.** Rather than squeezing every management control into the mobile guest flow, we kept the mobile discovery experience lightweight and map-first, shifting detailed event and vendor operations into the dedicated dashboard layer.
- **Anchored the MVP around real transaction loops.** We prioritized end-to-end ticketing, RSVP, and Stripe payout reliability before layering in secondary engagement mechanics like club and organization leaderboards.

## What shipped

A scalable, dual-interface mobile and web marketplace connecting hosts, guests, and event vendors with integrated Stripe payments, vendor booking, and community leaderboards—delivered within six months from scoping to launch.

## Measured impact & takeaways

- **6-month end-to-end delivery** from initial scoping to production launch across React Native and Next.js.
- **3-sided marketplace unified** into one backend ecosystem for hosts, guests, and local vendors.
- **End-to-end Stripe payment flows** supporting cover charges, host earnings, and vendor payouts alongside retention leaderboards.

**Key takeaway:** In multi-sided marketplaces, shipping too much polish on one side while the payment loop is fragile stalls everything. Protecting the core transaction path first keeps both launch dates and user trust intact.
