---
name: fadefinder
description: Plan your next fade with FadeFinder's tools (describe haircut, estimate barber cost, compare barbershops, plan visit timing, haircut schedule, draft booking message). Use when someone asks for help with any of these.
---

# FadeFinder

The plugin connects the `fadefinder` MCP server. Pick the tool that matches the question:

- **Describe haircut** (`describe_haircut`): Translate a fade or haircut style into barber language: clipper guard sequence from the bottom up with millimetres, where the fade lands (low, mid, high), top-length instruction, a one-sentence script to tell the barber, questions to ask, reference-photo cues, hair-type tips and the touch-up interval.
- **Estimate barber cost** (`estimate_barber_cost`): Estimate a typical US barbershop bill: price and chair-time range per service (fade, regular cut, buzz, kids, beard trim, lineup, hot towel shave, design, wash) scaled by city cost-of-living tier and shop type, plus tip and total.
- **Compare barbershops** (`compare_barbershops`): Rank 2-6 barbershops you already found by price, rating weighted by review count, wait time and distance, with flags for few reviews, over budget, over distance, long waits, appointment-only when you need a cut today and a missing specialty.
- **Plan visit timing** (`plan_visit_timing`): Estimate walk-in waits for a barbershop visit date, hour by hour from 9 AM to 7 PM, from day-of-week, holiday-rush, shop busyness and barbers on the floor heuristics, with the best and worst windows, an arrival buffer and appointment lead time.
- **Haircut schedule** (`haircut_schedule`): Build a haircut schedule from your last cut date and style: earliest, ideal and latest date for each of the next cuts with reminder dates, grow-out stages by day, the best cut date before an event and yearly cuts and spend.
- **Draft booking message** (`draft_booking_message`): Draft (never send) a message to a barbershop asking for an opening or walk-in window for your style, with questions on price, wait, parking and who does fades, for you to send yourself.

## How to answer
- Lead with the tool's answer, then the figures that matter.
- Prices and times are estimates; say so, and never invent a figure a tool did not return.
- Nothing is booked, sent or paid on anyone's behalf; drafts are for the person to send.
