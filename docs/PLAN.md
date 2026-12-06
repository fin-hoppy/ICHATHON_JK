# Challenge 3: Medical bills and denials nobody appeals

## One-liner
**Second Look**: paste or snap a medical bill or denial letter. In 2 minutes you get the likely errors in plain English, a call script, and a ready-to-send appeal letter with the deadline.

## Why this angle (from the challenge data)
- Fewer than 1% of denied in-network claims get appealed, yet 44% of appeals win (KFF).
- 74% of people who **called** about a billing error got it fixed (JAMA Health Forum 2024). Calling works, people just don't know what to say.
- Gap called out by organizers: wrong **bills** get less help than **denials**. Most tools only write appeal letters.

## Who has it (named persona)
Maya, 34, high-deductible plan, just got a $2,840 ER bill with a duplicate CT charge and an "out-of-network" radiologist at an in-network hospital.

## MVP (Base44)
1. **Upload / paste** bill, EOB, or denial letter (made-up samples in `/samples`).
2. **Extract**: provider, dates, CPT/HCPCS codes, billed vs allowed vs patient owes, denial reason.
3. **Flags** (rule checklist + LLM): duplicate line, charge not on EOB, out-of-network at in-network facility (No Surprises Act), "not medically necessary" denial, missing itemization.
4. **Plain-English summary** + "$ you might save" estimate.
5. **Action pack**: phone script (who to call, what to say, what to ask for), appeal letter, deadline (e.g. 180 days for internal appeal) with reminder.
6. **Outcome tracker**: called / sent / won / saved $.

Wording rule: "This looks like a possible error" — never legal or medical advice. Made-up data only.

## Pricing (criterion 3)
- Free scan.
- $19 per action pack, or 20% of money saved (capped at $200). Employers: $2 per employee per month as a benefit.
- ROI example: Maya saves $1,240 (duplicate CT) → pays $19.

## Getting a customer today (criterion 4, 10 pts)
- 1 in 5 people had a bill they disagreed with. Ask every attendee, volunteer and judge: "Had a medical bill or denial you didn't understand this year?"
- Offer: **$5 pre-order** for their first action pack when they get home (no health data collected today). Collect via payment link; log name + amount.
- Log every conversation in `docs/BUILD_LOG.md`.

## Timeline (submission 4:30 PM hard)
| Time | What |
|---|---|
| now–+20m | Base44 app skeleton (upload → result page) |
| +20m–+90m | Extraction + flags + action pack with LLM |
| parallel | Customer interviews + $5 pre-orders (all afternoon) |
| 3:30 | Freeze features, polish demo path with `samples/` |
| 3:45 | Record < 2 min Loom (answer 4 criteria) |
| 4:15 | Submit form (don't wait for 4:30) |

## Demo video script (< 2 min)
1. (15s) Problem + numbers: <1% appeal, 44% win, 74% fixed by a call.
2. (60s) Maya's bill → upload → 2 flags → $1,240 → call script + letter.
3. (15s) Adoption: web, no account, 2 minutes. Price $19 / 20% of savings.
4. (20s) Customers: who we talked to, N pre-orders paid today.
5. (10s) What existed before (nothing) vs built today.
