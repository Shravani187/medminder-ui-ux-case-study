# MedMinder — Medication Reminder App (UI/UX Case Study)

**Type:** Personal, self-initiated, AI-assisted concept · **Platform:** iOS/Android mobile (390 × 844) · **Tool:** Figma · **Year:** 2026
**Research:** Simulated (desk research, heuristic review of existing reminder apps, assumption-based proto-personas). No interviews, clients, users or metrics are claimed.
**Disclaimer:** A design concept, not a medical device and not medical advice. All names, medicines and numbers on screen are sample data.

## Overview
MedMinder helps people who take several medicines a day keep track of doses and refills, with an optional, consent-based heads-up for a family member if a dose is missed.

## Problem (assumed)
People managing 3+ daily medicines juggle different times, food rules and refill dates. Reminders in generic alarm apps are easy to dismiss and give no context ("Which pill? Before or after food?"). Family members who help often only find out about missed doses days later.

## Who it's for (assumption-based proto-personas)
- **Asha, 62** — manages blood-pressure, diabetes and vitamin tablets; comfortable with WhatsApp, finds small text and crowded screens tiring.
- **Rahul, 34** — Asha's son, lives in another city; wants to know if something is off without checking in every day.

## Goals
1. Make "what do I take now?" answerable in one glance.
2. Make taking, snoozing or skipping a dose a single, forgiving tap.
3. Warn early about refills.
4. Let family help without taking over (opt-in, limited sharing).

## Research (simulated)
- Desk research into general guidance on readable interfaces for older adults (larger type, high contrast, clear labels).
- Heuristic review of typical reminder and alarm apps: dismiss-only notifications, icons without labels, status shown by colour alone.
- Assumption-based personas and a simple journey: reminder → take → confirm → refill → family alert.
Next step would be real usability testing; nothing here is validated with users.

## Key design decisions
- **Today screen as a plan, not a list:** progress card ("2 of 5 doses taken") + "Due now" first, then "Later today".
- **Full-screen dose reminder** with the medicine, strength and food rule, and three clear actions: *Mark as taken*, *Snooze 10 min*, *Skip this dose*.
- **Status = colour + text + shape** (Taken / Due now / Missed / Upcoming chips), never colour alone.
- **Refill warning** on the Medicines tab when stock drops below about a week.
- **Family sharing with consent:** missed-dose alerts and weekly summary on, full medicine list off by default; only the user can add or remove people.
- **Safety copy** when adding medicines: check doses with a doctor or pharmacist.

## Accessibility
18 px minimum body text · 56 px primary buttons, 48 px chips · teal #0F766E on white (AA contrast for text) · labelled icons in the tab bar · status never conveyed by colour alone.

## Design system (Figma)
- 19 variables (13 colour + 6 spacing/radius/size) and 7 text styles (Inter)
- Components: Button (primary, secondary), Status Chip (4 variants), Dose Card, Medicine Row, Input, Tab Bar, plus 13 icons
- Auto Layout throughout

## Screens
Welcome · Today · Dose reminder · Today (dose taken) · Add medicine · Medicines & refills · History · Family

## Prototype
One clickable flow: Welcome → Today → Dose reminder → Mark as taken → updated Today, plus Add medicine, and tab navigation between Today, History, Medicines and Family.

## What I'd do next
Test with 5 older adults and 2–3 family members, validate snooze/skip wording, explore larger-text and dark modes, and review the alert rules with a pharmacist.

## Credits
Designed by Shravani Kadam. AI assistants helped with research synthesis, copy drafts and parts of the Figma build; product decisions and final review are mine.

**Figma file:** https://www.figma.com/design/43AnIshpFMa4jVpyd8VawD
**Prototype:** https://www.figma.com/proto/43AnIshpFMa4jVpyd8VawD?node-id=4-193&starting-point-node-id=4%3A193
