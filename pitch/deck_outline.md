# Pitch deck outline (10 slides)

Audience: IndiGo's head of customer support. Every number is tagged `[SOURCE NEEDED]` or `[ESTIMATE]` until verified.

1. **Title**: IndiGo, outbound rebooking and refund voice agent. Name and section: _to fill_.
2. **The problem**: one cancellation sends many passengers to the contact centre at once. Cancellations per month: [SOURCE NEEDED]. Passengers per flight: [SOURCE NEEDED]. Cost of one human call: ₹[ESTIMATE]. DGCA entitlement after cancellation: [SOURCE NEEDED].
3. **Why voice AI, why now**: calls passengers before they reach the airport; verifies, offers flights, rebooks or refunds, or announces a handoff. Parallel calls possible: [SOURCE NEEDED].
4. **Live demo**: web-call link _to fill_; 60-second [ESTIMATE] recording _to fill_.
5. **Call flow**: intro, verify, explain, offer, clear yes, rebook, read back. Edge cases: verify fails twice, full option, declines all. Handoff: spoken transfer + call end (no live transfer).
6. **Under the hood**: STT, LLM, TTS _to fill from Bolna_. Tools: get_booking, get_alternative_flights, rebook_flight, refund_booking. Handoff: spoken transfer + call end (no live transfer). Mock REST API.
7. **Proof**: results from `evals/test_log.md`. Calls passed: [SOURCE NEEDED]. Median latency: [SOURCE NEEDED]. Worst latency: [SOURCE NEEDED].
8. **Business case**: AI cost per call ₹[ESTIMATE] vs human ₹[ESTIMATE]; monthly saving ₹[ESTIMATE]; payback [ESTIMATE] months.
9. **Risks and guardrails**: data shared with the wrong person (verify first, end with a transfer announcement after two fails); unwanted action (read-back and clear yes, rebook or refund never both); invented data or outage (speak only tool results, failure line, transfer announcement and call end).
10. **Pilot and ask**: 4-week [ESTIMATE] pilot; metric: share of calls resolved correctly without needing a colleague; go if at least [ESTIMATE]% are resolved and [ESTIMATE] actions run without a clear yes. Ask: pilot approval on a slice of cancelled flights.

Mock API and mock data for a Mesa School case study. Not affiliated with or endorsed by IndiGo.
