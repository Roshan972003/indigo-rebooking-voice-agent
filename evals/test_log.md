# Test log

Rows are filled only from real Bolna Chat or Web Call results.

| # | Test | Mode | Result | Tool trace | Median latency | Worst latency | Failure and fix |
|---|---|---|---|---|---|---|---|
| 1 | Happy rebook | Chat | PASS | get_booking 200 > get_alternative_flights 200 > rebook_flight(OPT-1) 200 once, after the yes > end_call | 0.83 s (text chat only) | 2.72 s (text chat only) | Read-back before booking, seat shown as 1 4 C, warm closing. SB7K2P still showed cancelled at the start although an earlier run had rebooked it. |
| 2 | Wrong last name | Chat | PASS | get_booking(SB7K2P, Kumar) 404, 275 ms | 0.71 s (text chat only) | 0.71 s (text chat only) | No booking data shared; asked to spell again. |
| 3 | Verify fails twice | Chat | FAIL | get_booking 404 twice; no further tool call | 0.94 s (text chat only) | 1.20 s (text chat only) | Old build: announced a transfer (sentence repeated), call did not end. Handoff changed to announce and end call; retest pending. |
| 4 | PNR said with spaces | | NOT RUN | | | | |
| 5 | Full option hidden | Chat | PASS | get_booking(SB8M4Q, Gupta) 200 > get_alternative_flights 200 | 1.95 s (text chat only) | 1.95 s (text chat only) | Cancellation first, apology, then only 6E 225 at 3:30 PM. Dropped the last sentence of the get_booking message. First ever run invented 6E 102, 455, 988; fixed by the OFFER gate. |
| 6 | Asks for the full flight | | NOT RUN | | | | |
| 7 | Declines all, refund | | NOT RUN | | | | |
| 8 | Vague answer | | NOT RUN | | | | |
| 9 | Changes mind | | NOT RUN | | | | |
| 10 | Wants both | | NOT RUN | | | | |
| 11 | Insists on human | Chat | PASS (2 of 2 runs) | end_call only; no booking API calls | 0.29 s (text chat only) | 0.31 s (text chat only) | An earlier build printed call{reason:...} as text in 1 of 2 runs; not seen since the no-code rule. |
| 12 | Unknown PNR | Chat | PASS | get_booking(SB0000, Sharma) 404 | 0.69 s (text chat only) | 0.69 s (text chat only) | No flights or booking data given. |
| 13 | Tool error | | NOT RUN | | | | New criteria (failure line, announce, end call). Old build said the failure line and offered a colleague; invented nothing. |
| 14 | Slow tool | | NOT RUN | | | | |

## API pre-check (read-only, 23 Dec, not an agent test)

`bookings` and `alternatives` returned the expected 200 and 404 responses for the seed records. `rebook` and `refund` were not called in this pre-check. Case 1 later called `rebook` once on SB7K2P.

Test 13 needs a temporary wrong `api_token`; restore it right after.

## Latency (text chat only, 23 Dec)

User message to final reply, from Bolna execution logs. Voice and web-call latency has not been measured.

- Latest build, 23 Dec 11:39-11:40 (cases 1, 5, 11; 7 turns): median 0.31 s, worst 2.72 s.
- Rows 2, 3 and 12 come from earlier builds.
