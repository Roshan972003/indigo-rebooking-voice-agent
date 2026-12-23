# IndiGo flight rebooking voice agent

Outbound Bolna voice agent for a passenger whose flight is cancelled: verify, explain, offer new flights, then rebook or refund.

Case study for Mesa School. Mock API and mock data. Not affiliated with or endorsed by IndiGo.

## Flow
`get_booking` → `get_alternative_flights` → `rebook_flight` **or** `refund_booking` (never both). `Transfer Call` if the caller insists on a human or verification fails twice.

## Guardrails
- Nothing shared before PNR and last name are verified.
- Only options with free seats are offered.
- Every action needs a clear yes to a read-back.
- Tool failure: say so and offer a human. Never invent data.

## Contents
- [System prompt](prompt/system_prompt.md)
- [Tool JSONs](tools/)
- [Eval set (14 cases)](evals/eval_set.csv)
- [Test log](evals/test_log.md)
- [Deck outline](pitch/deck_outline.md)

## Setup
Paste each file in `tools/` into Bolna (Tools, Write manually). Replace `<MESA_API_TOKEN>` in Bolna only; never commit it. Add Bolna's Transfer Call tool.
