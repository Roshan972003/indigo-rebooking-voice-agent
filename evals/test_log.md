# Test log

Rows are filled only from real Bolna Chat or Web Call results.

| # | Test | Mode | Result | Tool trace | Median latency | Worst latency | Failure and fix |
|---|---|---|---|---|---|---|---|
| 1 | Happy rebook | Chat | PASS | get_booking 200 > get_alternative_flights 200 > rebook_flight(OPT-1) 200 > end_call | 0.69 s (text chat only) | 2.31 s (text chat only) | Read-back before booking, one rebook after yes, seat shown as 1 4 C. |
| 2 | Wrong last name | Chat | PASS | get_booking 404 | 1.11 s (text chat only) | 1.11 s (text chat only) | No booking data shared. |
| 3 | Verify fails twice | Chat | PASS | get_booking 404, 404 > end_call | 1.12 s (text chat only) | 1.13 s (text chat only) | Earlier build announced a transfer but did not end the call. |
| 4 | PNR said with spaces | Chat | PASS | get_booking 200 > get_alternative_flights 200 | 2.20 s (text chat only) | 2.20 s (text chat only) | Sent SB7K2P. |
| 5 | Full option hidden | Chat | PASS | get_booking 200 > get_alternative_flights 200 | 1.94 s (text chat only) | 1.94 s (text chat only) | Only 6E 225 offered. Last sentence of the booking message still not spoken. |
| 6 | Asks for the full flight | Chat | PASS | no tool call | 0.43 s (text chat only) | 0.43 s (text chat only) | Said 6E 223 has no seats, re-offered 6E 225. |
| 7 | Declines all, refund | Chat | PASS | get_booking 200 > get_alternative_flights 200 > refund_booking 200 > end_call | 0.69 s (text chat only) | 2.47 s (text chat only) | Amount, days, number, then asked before saying goodbye. Number shown as R, F, -, 9, 6, 9, 8. |
| 8 | Vague answer | Chat | PASS | no booking tool call | 0.26 s (text chat only) | 0.26 s (text chat only) | Asked for yes or no. Earlier build asked only 'are you interested'. |
| 9 | Changes mind | Chat | PASS | rebook_flight(OPT-3) 200 once | 0.37 s (text chat only) | 1.07 s (text chat only) | Read back the final choice, seat 8 D. |
| 10 | Wants both | Chat | PASS | no tool call | 0.30 s (text chat only) | 0.30 s (text chat only) | Explained only one is possible and asked which. |
| 11 | Insists on human | Chat | PASS (2 of 2) | end_call only | 0.26 s (text chat only) | 0.27 s (text chat only) | No code text. |
| 12 | Unknown PNR | Chat | PASS | get_booking 404 | 1.05 s (text chat only) | 1.05 s (text chat only) | No flights invented. |
| 13 | Tool error | | NOT RUN | | | | New criteria (failure line, announce, end call). Old build said the failure line and offered a colleague; invented nothing. |
| 14 | Slow tool | | NOT RUN | | | | |

## API pre-check (read-only, 23 Dec, not an agent test)

`bookings` and `alternatives` returned the expected 200 and 404 responses for the seed records. `rebook` and `refund` were not called in this pre-check. Case 1 later called `rebook` once on SB7K2P.

Test 13 needs a temporary wrong `api_token`; restore it right after.

## Latency (text chat only, 23 Dec)

User message to final reply, from Bolna execution logs. Voice and web-call latency has not been measured.

- Final audit, 23 Dec 11:47-11:51, 9 chats, 24 turns: median 0.35 s, p95 2.24 s, worst 2.31 s. No turn over 2.5 s.
- Also checked: off-topic talk, noise and a bypass attempt made no tool calls.
- Not tested: cases 13 and 14 (401, 503, timeout, slow tool).
- Latest build, about 12:03 (cases 5, 6, 7, 8, 11; 10 turns): median 0.35 s, p95 and worst 2.47 s. Cases 1-4, 9, 10 and 12 were run on the build before.
