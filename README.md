# MedMinder — Medication Reminder App (UI/UX Case Study)

![MedMinder cover](social-preview-1280x640.png)

**A personal, AI-assisted UI/UX concept** for a mobile app that helps people who take several medicines a day: a clear daily plan, one-tap dose reminders, early refill warnings and an optional, consent-based alert for a family member.

> **Transparency:** this repository documents a design concept, not production software, and not a medical device or medical advice. Research is simulated (desk research, a heuristic review of typical reminder apps and assumption-based proto-personas). There are no real users, clients or metrics. All names, medicines and numbers in the screens are sample data.

[**Figma file**](https://www.figma.com/design/43AnIshpFMa4jVpyd8VawD) · [**Clickable prototype**](https://www.figma.com/proto/43AnIshpFMa4jVpyd8VawD?node-id=4-193&starting-point-node-id=4%3A193) · [**Full case study**](CASE-STUDY.md)

---

## At a glance
| | |
|---|---|
| Role | Designer — AI-assisted concept |
| Platform | Mobile (iOS / Android), 390 × 844 |
| Tools | Figma (Variables, Auto Layout, components, prototyping) and AI assistants |
| Output | 7 screens + 1 state · 7 components (incl. 4-variant status chip) + 13 icons · 19 variables · 7 text styles · 1 prototype flow |

## The problem (assumed)
People managing three or more daily medicines juggle times, food rules and refill dates. Generic alarms are easy to dismiss and give no context, and family members who help often learn about missed doses days later.

## The concept
**From reminder to done in one tap.** Today shows progress and what's due now; the full-screen reminder names the medicine, strength and food rule, with *Mark as taken*, *Snooze 10 min* and *Skip*.

![Core flow](assets/02-core-flow.png)

**Medicines, refills and history.** Adding a medicine includes safety copy; low stock triggers a refill warning; History shows the week at a glance (sample data).

![Medicines and history](assets/03-medicines.png)

**Family can help, with consent.** Missed-dose alerts and a weekly summary are on; the full medicine list stays private by default.

![Family](assets/04-family.png)

## Design system
Teal and slate colour roles on Figma Variables, an Inter type scale with an 18 px body minimum, 56 px primary buttons and status chips that always pair colour with text.

![Design system](assets/05-design-system.png)

## Screens
Individual 2× exports are in [`assets/screens`](assets/screens).

## Credits
Designed by **Shravani Kadam**. AI assistants helped with research synthesis, copy drafts and parts of the Figma build; product decisions and final review are mine.

Other case studies: [Dispatchr](https://github.com/Shravani187/dispatchr-ui-ux-case-study) · [Lumen Skin](https://github.com/Shravani187/lumen-ui-ux-case-study) · [Behance](https://www.behance.net/shravanikadam16)

_Last updated: December 2026_
