# Sahaj Clinic: Meena's digital register

Tcūles Product Design Residency, selection day (Sat 5 Dec), code B1.

One self-contained page (`index.html`, no build step) with three views:

- **Prototype** (`#build`): the desk register with live state and a guided four-task walkthrough
  1. Add a walk-in while on a call (try phone `98765 43210`, a returning patient)
  2. Finish a visit, send in the next (Dr. Rao: Visit done → Mark paid → Send in)
  3. Place a late booked patient (orange alert → option → Confirm place)
  4. Collect a pending fee (Payment pending card → Collect fee → Mark paid)
- **Neha's phone** (`#neha`): the patient's live queue page and WhatsApp thread, driven by the same data
- **Handoff spec** (`#spec`): problem, flows, screen states, tokens, components, data model, business rules, messages, acceptance criteria, accessibility, assumptions, next steps

Screens covered: today's register, add patient drawer, late booked patient dialog, visit done / collect fee, patient live queue.

Run locally by opening `index.html` in a browser. Deployed as a static site on Vercel (`vercel.json`).

All names, times and fees are sample data.
