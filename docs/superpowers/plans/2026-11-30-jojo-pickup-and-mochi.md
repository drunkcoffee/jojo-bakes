# Jojo Pickup and Mochi Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Correct Malaysia-time pickup scheduling and add fixed-price black-sesame options within the existing stretchy-mochi chooser.

**Architecture:** Keep schedule calculation and default pickup selection in `src/App.jsx`, using `Asia/Kuala_Lumpur` date parts. Add the two black-sesame choices to the existing mochi tiers so the existing single-choice cart and WhatsApp pipeline receives one fixed price.

**Tech Stack:** Vite, React, Tailwind-compatible CSS.

## Global Constraints

- Customer-facing UI must be Chinese only.
- Preserve WhatsApp ordering, pickup flow, prices, and existing product photos.
- Pickup slots use 15-minute intervals from 18:45 through 22:30 in Asia/Kuala_Lumpur.
- Run `npm run build` after changes.

---

### Task 1: Pickup scheduling

**Files:**
- Modify: `src/App.jsx`

**Interfaces:**
- Produces: `getPickupSchedule(now)` returning date-aware slots and a default pickup label.

- [ ] Calculate Malaysia-local current time, restrict same-day slots to 18:45–22:30, and choose tomorrow 18:45 after closing.
- [ ] Use the schedule default at checkout when no slot is selected.
- [ ] Remove per-item subtotals from WhatsApp output.

### Task 2: Fixed black-sesame mochi options

**Files:**
- Modify: `src/App.jsx`

**Interfaces:**
- Produces: Two mutually exclusive stretchy-mochi flavour options: 黑芝麻酱 (RM11) and 黑芝麻 + 花生酱 (RM13).

- [ ] Add 黑芝麻酱 at RM11 to the special-mochi tier and 黑芝麻 + 花生酱 at RM13 to the premium-mochi tier.
- [ ] Verify the tier's one-choice limit and existing cart/WhatsApp order entries use only the selected fixed price.

### Task 3: Verification

**Files:**
- Test: production build output

- [ ] Search source for the removed noon pickup setting and subtotal order label.
- [ ] Run `npm run build` and confirm it completes successfully.

### Task 4: Jasmine Cocoa drink

**Files:**
- Modify: `src/App.jsx`

**Interfaces:**
- Produces: A normal drink product record consumed by the existing drink customisation, cart, and WhatsApp order pipelines.

- [ ] Add `jasmine-cocoa` with Chinese name 茉莉可可, English name Jasmine Cocoa, price 8, and the existing `drink-cocoa.jpg` image filename.
- [ ] Confirm the new record retains `kind: 'drink'` through the drinks data mapper, so sweetness, ice, cart, and WhatsApp behavior are unchanged.
- [ ] Run `npm run build` and confirm it completes successfully.
