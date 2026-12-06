# Submission draft (ITCHATHON, due 4:30 PM, target 4:15)

## Team
- Sungwuk Choi
- (teammates)

## Challenge
Challenge 3: Medical bills and denials nobody appeals

## Explain your MVP (short)
Second Look is an AI patient advocate that manages a medical billing case from discovery to verified resolution. Patients upload their bill, EOB, denial letter and prior authorization. The AI cross-checks the documents and flags likely errors with evidence and dollars at stake: duplicate charges, a bill higher than the EOB, preapproved care billed in full, out-of-network emergency charges. With the patient's authorization and approval, it then contacts the hospital billing office for real: an AI voice call and a dispute letter. It logs the rep's name, reference number and next step, and tracks the case until a corrected bill or EOB confirms the final balance.

## What existed before today / what we built today
- Before today: nothing. Empty repo, no code, no designs.
- Today: problem research (US data), customer journey and pitch deck, Base44 app (document analysis, findings, plan, approval flow, real email + AI phone call via Vapi, case timeline), fictional sample case.

## The four judging criteria (say these in the video)
1. **Customer pain**: Patients with a bill that looks wrong. 1 in 5 Americans got a bill they disagreed with. Fewer than 1% of denied claims get appealed, yet 73.7% of people who contacted billing got the error fixed. Real case: Caitlyn Mai, preapproved surgery, four $139,362 bills, 12+ hours on the phone, 90+ days to reach $0.
2. **Easy to adopt**: Web app, no install. Upload or snap the documents, get findings in about 2 minutes. One-click authorization; the AI makes the calls.
3. **Cost and return**: Free scan. $19 per case, or 20% of money saved (capped at $200). Sample case: about $2,700 of likely errors found, so the patient pays $19 to $200 to save $2,700 plus hours of phone time.
4. **Getting a customer**: (fill in) Talked to N people today; M had a billing problem this year; K pre-ordered at $5. Names/roles in BUILD_LOG.md.

## Links
- Base44 app: (fill in)
- Repo: https://github.com/fin-hoppy/ICHATHON_JK
- Demo video (Loom, < 2 min): (fill in)

---

# Loom script (under 2:00)

**0:00–0:20 | Problem (deck slides 1, 5)**
"We can't overturn every denial, but we can help patients fix errors that should never have cost them money. Caitlyn had insurance and preapproval, and still got four bills for $139,000. It took her 90 days and 12 hours on the phone to get to zero."

**0:20–0:30 | Why (deck slides 4, 7)**
"73.7% of people who call billing get the error fixed, but 38.5% never call. This isn't a one-shot AI answer. It's case management that runs for weeks."

**0:30–1:20 | Live demo (Base44 app)**
1. Open the sample case. Show Understand → Investigate: three findings with evidence, "Potential savings $2,698."
2. Plan → Act: authorization signed, patient approves.
3. Click "Call billing office with AI". **A live AI voice call starts (Vapi, in the browser); you play the billing rep.** The AI says it's an AI calling with the patient's authorization, asks for an itemized bill and removal of the duplicate CT, and gets a reference number. (Say: "In production the same agent dials the hospital through our Twilio number.")
4. Call ends. Transcript and summary land in the timeline; a follow-up task is created. Letter sent by email.

**1:20–1:40 | Adoption and price**
"No install, two minutes to findings. Free scan, $19 per case or 20% of savings."

**1:40–1:55 | Customers**
"Today we talked to N people. M had a billing problem this year. K pre-ordered."

**1:55–2:00 | Built today**
"Everything you saw was built today on Base44."

---

# Demo narration (live app part, ~70s)

1. Landing (5s): "This is Second Look. Patients get here from a QR code or a link. No install."
2. Sample case, Understand (10s): "Maya went to the ER. She uploads her hospital bill, her insurer's EOB, and a denial letter. We extract every line: codes, billed, allowed, what she owes."
3. Investigate (15s): "Then we cross-check the documents. Three likely errors, each with evidence: the CT scan is billed twice, $1,240. The bill says $2,840, but her EOB says she owes $782. And an out-of-network radiologist at an in-network ER, which the No Surprises Act likely protects. Potential savings: about $2,700."
4. Plan and Act (10s): "For each error we pick a resolution path. Maya signs one authorization and approves. Nothing goes out without her OK."
5. Call (20s): "Now the AI calls the billing office. My teammate plays the rep." [let the call run; cut to the key lines] "It says it's an AI acting with her authorization, asks for an itemized bill and removal of the duplicate, and never agrees to pay."
6. Timeline (10s): "When the call ends, the case updates itself: rep name, reference number BG-4417, a 30-day collections hold, and a follow-up task. This runs for weeks until a corrected bill confirms the final balance."
7. Close (5s): "In production the same agent dials hospitals and insurers through our phone number. Everything you saw was built today on Base44."
