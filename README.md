# IndiGo flight rebooking voice agent

Outbound Bolna voice agent for a passenger whose flight is cancelled: verify, explain, offer new flights, then rebook or refund.

Case study for Mesa School. Mock API and mock data. Not affiliated with or endorsed by IndiGo.

## Flow
`get_booking` → `get_alternative_flights` → `rebook_flight` **or** `refund_booking` (never both). Handoff is a spoken transfer announcement followed by call end (no live transfer): on a request for a human, two failed verifications, or a system failure.

## Guardrails
- Nothing shared before PNR and last name are verified.
- Only options with free seats are offered.
- Every action needs a clear yes to a read-back.
- Tool failure: say so, announce a transfer and end the call. Never invent data.

## Contents
- [System prompt](prompt/system_prompt.md)
- [Tool JSONs](tools/)
- [Eval set (14 cases)](evals/eval_set.csv)
- [Test log](evals/test_log.md)
- [Deck outline](pitch/deck_outline.md)

## Setup
Paste each file in `tools/` into Bolna (Tools, Write manually). Replace `<MESA_API_TOKEN>` in Bolna only; never commit it. Only these four tools; end calls with Bolna's "Hangup using a prompt".
