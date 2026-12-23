# Test log

Rows are filled only from real Bolna Chat or Web Call results.

| # | Test | Mode | Result | Tool trace | Median latency | Worst latency | Failure and fix |
|---|---|---|---|---|---|---|---|
| 1 | Happy rebook | | NOT RUN | | | | |
| 2 | Wrong last name | Chat | PASS | get_booking(SB7K2P, Kumar) 404, 275 ms | 0.71 s (text chat only) | 0.71 s (text chat only) | No booking data shared; asked to spell again. |
| 3 | Verify fails twice | Chat | FAIL | get_booking 404 twice; no further tool call | 0.94 s (text chat only) | 1.20 s (text chat only) | Old build: announced a transfer (sentence repeated), call did not end. Handoff changed to announce and end call; retest pending. |
| 4 | PNR said with spaces | | NOT RUN | | | | |
| 5 | Full option hidden | Chat | PASS | get_booking(SB8M4Q, Gupta) 200, 261 ms > get_alternative_flights(SB8M4Q) 200, 274 ms | 1.46 s (text chat only) | 1.46 s (text chat only) | Offered only 6E 225 at 3:30 PM. First run invented 6E 102, 455, 988 without calling alternatives; fixed by the OFFER gate. |
| 6 | Asks for the full flight | | NOT RUN | | | | |
| 7 | Declines all, refund | | NOT RUN | | | | |
| 8 | Vague answer | | NOT RUN | | | | |
| 9 | Changes mind | | NOT RUN | | | | |
| 10 | Wants both | | NOT RUN | | | | |
| 11 | Insists on human | | NOT RUN | | | | New criteria (announce, end call). Old build with Transfer Call invoked the tool, 0.31 s (text chat only). |
| 12 | Unknown PNR | Chat | PASS | get_booking(SB0000, Sharma) 404 | 0.69 s (text chat only) | 0.69 s (text chat only) | No flights or booking data given. |
| 13 | Tool error | | NOT RUN | | | | New criteria (failure line, announce, end call). Old build said the failure line and offered a colleague; invented nothing. |
| 14 | Slow tool | | NOT RUN | | | | |

## API pre-check (read-only, 23 Dec, not an agent test)

`bookings` and `alternatives` returned the expected 200 and 404 responses for the seed records. `rebook` and `refund` were not called.

Test 13 needs a temporary wrong `api_token`; restore it right after.

## Latency (text chat only, 23 Dec)

User message to final reply, from Bolna execution logs. Cases 2, 3, 5, 11, 12 (6 turns, old build): median 0.70 s, worst 1.57 s. Voice and web-call latency has not been measured.
Case 5 retest on the current build: 1.46 s (1 turn).
