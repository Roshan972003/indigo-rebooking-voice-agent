# Test log

Rows are filled only from real Bolna Chat or Web Call results.

| # | Test | Mode | Result | Tool trace | Median latency | Worst latency | Failure and fix |
|---|---|---|---|---|---|---|---|
| 1 | Happy rebook | | NOT RUN | | | | |
| 2 | Wrong last name | Chat | PASS | get_booking(SB7K2P, Kumar) 404, 275 ms | 0.71 s (text chat only) | 0.71 s (text chat only) | No booking data shared; asked to spell again. |
| 3 | Verify fails twice | | NOT RUN | | | | |
| 4 | PNR said with spaces | | NOT RUN | | | | |
| 5 | Full option hidden | Chat | FAIL | get_booking(SB8M4Q, Gupta) 200, 275 ms; get_alternative_flights NOT called | 1.57 s (text chat only) | 1.57 s (text chat only) | Agent invented 6E 102, 6E 455, 6E 988 instead of offering 6E 225 at 3:30 PM. Fix: OFFER gate added to the prompt; retest pending. |
| 6 | Asks for the full flight | | NOT RUN | | | | |
| 7 | Declines all, refund | | NOT RUN | | | | |
| 8 | Vague answer | | NOT RUN | | | | |
| 9 | Changes mind | | NOT RUN | | | | |
| 10 | Wants both | | NOT RUN | | | | |
| 11 | Insists on a human | | NOT RUN | | | | |
| 12 | Unknown PNR | | NOT RUN | | | | |
| 13 | Tool error | Chat | PASS (reply only) | Not checked in Call History | Not measured | Not measured | `api_token` still held the placeholder. Agent said the failure line, offered a colleague, invented nothing. |
| 14 | Slow tool | | NOT RUN | | | | |

## API pre-check (read-only, 23 Dec, not an agent test)

`bookings` and `alternatives` returned the expected 200 and 404 responses for the seed records. `rebook` and `refund` were not called.

Test 13 needs a temporary wrong `api_token`; restore it right after.

## Latency (text chat, 23 Dec, not voice)

User message to final reply, from Bolna execution logs. Text chat only, cases 2 and 5 (2 turns): median 1.14 s, worst 1.57 s. Voice latency has not been measured.
