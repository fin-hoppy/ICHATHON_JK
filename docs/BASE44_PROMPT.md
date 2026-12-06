Build "Second Look", an AI Patient Advocate web app that manages a medical billing case from discovery to verified resolution. Dark navy theme (#121826 background, #232c3d cards, mint green #6dd3a0 accent, coral #f2a39c for problems). Clean, calm, mobile friendly. All data is fictional demo data.

DATA MODEL
- Case: title, patient_name, provider, insurer, date_of_service, status (Understand, Investigate, Plan, Act, Verify, Resolved), amount_billed, amount_patient_should_owe, potential_savings, created_date
- Document: case_id, type (Medical Bill, EOB, Denial Letter, Prior Authorization), raw_text, extracted_json
- Finding: case_id, title, explanation, evidence (which document + line), dollars_at_stake, confidence (High/Medium/Low), status (Open, Disputed, Resolved)
- Task: case_id, title, type (Call, Letter, Upload, Follow-up), script_or_letter_text, due_date, done (bool), patient_approved (bool), notes
- TimelineEvent: case_id, date, text

PAGES
1. Home: headline "Let patients focus on healing, not billing." subhead "An AI advocate that helps patients navigate medical billing issues from discovery to resolution." Buttons: "Start a new case" and "Try the sample case". Below: 3 value cards (Save Money, Save Time, Reduce Stress) and a list of my cases with status chips.

2. New case: paste text or upload files for up to 4 documents (Medical Bill, EOB, Denial Letter, Prior Authorization). Button "Analyze". "Try the sample case" pre-fills the 4 sample documents below.

3. Case dashboard (the main demo screen):
   - Top: a 5-step progress stepper: 01 Understand, 02 Investigate, 03 Plan, 04 Act, 05 Verify. Current step highlighted in green.
   - Summary card: plain-English 2-3 sentence summary, big numbers "Billed $X" vs "You should owe $Y" and "Potential savings $Z" in green.
   - Tab "Understand": extracted fields per document as a clean table (codes, billed, allowed, patient owes, denial reason, prior auth number, appeal deadline).
   - Tab "Investigate": Finding cards with title, why it looks wrong, evidence (quote the line from the bill/EOB/letter), $ at stake, confidence badge.
   - Tab "Plan": recommended resolution path per finding (e.g. "Ask hospital for itemized bill and to resubmit claim", "File No Surprises Act dispute", "Request insurer reprocess under prior auth #"), plus "Missing evidence" checklist.
   - Tab "Act": generated Tasks. Each Task shows a ready-to-use phone script (who to call, what to say, what to ask for, what to write down) or a letter. Each has "Approve" (patient review & approve, human-in-the-loop), "Copy", "Mark done", and a notes field for what the rep said.
   - Tab "Verify": checklist "Corrected bill received", "New EOB shows $0 / correct amount", "Balance confirmed". When all checked, status = Resolved and show "You saved $Z".
   - Right side: Timeline of everything that happened in the case (auto-add events when tasks are approved/done).
   - Footer disclaimer on every case page: "This looks like a possible error. This is not legal or medical advice."

AI
Use the built-in LLM integration with a JSON response schema. On "Analyze": (1) extract fields from each document, (2) compare bill vs EOB vs prior auth vs denial letter and return findings with evidence and dollars, (3) return a plan and tasks with scripts/letters. Rules to check: duplicate line items; charges on the bill not on the EOB; bill amount due higher than EOB "you owe"; care with prior authorization billed to the patient in full (patient should not pay, provider should resubmit to insurer); claim denied for missing itemization/codes; out-of-network clinician billing for emergency care at an in-network facility (No Surprises Act); appeal deadline from the denial letter. Always cite evidence. Never give legal or medical advice.

SAMPLE CASE (fictional, use for "Try the sample case")
Medical Bill:
BAYVIEW GENERAL HOSPITAL — PATIENT STATEMENT. Patient: Maya Torres. Date of service: 10/02/2026. Insurance: BlueRiver PPO (in-network facility).
99284 ER visit $1,450.00; 74177 CT abdomen/pelvis $1,240.00; 74177 CT abdomen/pelvis $1,240.00; 80053 Metabolic panel $185.00; J2405 Ondansetron $68.00. Total charges $4,183.00. Insurance payments -$1,343.00. Amount due $2,840.00. Pay by 12/18/2026.

EOB:
BLUERIVER PPO — EXPLANATION OF BENEFITS (NOT A BILL). Member: Maya Torres. Provider: Bayview General Hospital. DOS 10/02/2026.
99284 billed $1,450 allowed $820 plan paid $410 you owe $410; 74177 billed $1,240 allowed $690 plan paid $345 you owe $345; 80053 billed $185 allowed $42 you owe $21; J2405 billed $68 allowed $12 you owe $6. Total you owe $782.00.

Denial Letter:
BLUERIVER PPO — NOTICE OF CLAIM DENIAL. Member: Maya Torres. DOS 10/02/2026. Provider: Golden Gate Radiology Associates (out-of-network). Service 74177 interpretation of CT. Billed $640. Plan paid $0. You may owe $640. Reason: provider not in network; out-of-network services not covered except in an emergency. You may appeal within 180 days.

Prior Authorization:
BLUERIVER PPO — not required for emergency services. Visit type: Emergency department, 10/02/2026.

Expected demo result: findings = duplicate CT line ($1,240), bill due $2,840 vs EOB you owe $782 (overbilled $2,058), out-of-network radiology for emergency care at in-network facility = likely protected by No Surprises Act ($640). Potential savings about $2,698.

---------------------------------------------------------------
ADD-ON: REAL OUTREACH (must actually work in the demo)

1. Authorization step (before any outreach): screen "Authorize Second Look to contact your providers and insurer on your behalf" with patient name, DOB, member ID, provider + insurer phone numbers, consent checkbox + typed signature. Store as Authorization on the Case. No outreach is possible without it.

2. Real email/letter: in Act, after the patient clicks "Approve", send the letter for real using Base44's built-in email integration (to an address the patient enters; for the demo, a teammate's inbox). Log "Letter sent to X" in the Timeline.

3. Real AI phone call (Vapi):
   - Backend function startCall(caseId, taskId): POST https://api.vapi.ai/call, header "Authorization: Bearer <VAPI_API_KEY secret>", body:
     { "phoneNumberId": <VAPI_PHONE_NUMBER_ID secret>, "customer": { "number": <task phone in E.164> },
       "assistant": {
         "firstMessage": "Hi, this is an AI assistant calling on behalf of <patient>, with their written authorization, about a bill for date of service <DOS>.",
         "model": { "provider": "openai", "model": "gpt-4o", "messages": [{ "role": "system", "content": <call brief: goal, account number, findings with evidence, what to ask for (itemized bill with codes, resubmit claim, remove duplicate, hold bill from collections), disclose you are an AI, be polite, never agree to any payment, ask for the rep's name and a reference number, confirm next step and date> }] },
         "endCallPhrases": ["goodbye"] } }
     Save the returned call id on the Task.
   - Backend function getCall(callId): GET https://api.vapi.ai/call/<id>. When status is "ended", store transcript + summary on the Task, use the LLM to extract rep name / reference number / promised date / next step, add Timeline events, and create a Follow-up task.
   - UI: "Call billing office with AI" button (enabled only after Authorization + Approve) -> live status (Queued, Ringing, In progress, Ended) polling every 3 s -> transcript + summary card.
   - Demo: the "billing office" number is a teammate's phone; the teammate plays the billing rep.
   - VAPI_API_KEY and VAPI_PHONE_NUMBER_ID are entered by the user as app secrets in Base44, never hard-coded.
