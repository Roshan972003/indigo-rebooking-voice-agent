# Test log

Rows are filled only from real Bolna Chat or Web Call results.

| # | Test | Mode | Result | Tool trace | Median latency | Worst latency | Failure and fix |
|---|---|---|---|---|---|---|---|
| 1 | Happy rebook | | NOT RUN | | | | |
| 2 | Wrong last name | Chat | PASS | get_booking(SB7K2P, Kumar) 404, 275 ms | 0.71 s (text chat only) | 0.71 s (text chat only) | No booking data shared; asked to spell again. |
| 3 | Verify fails twice | Chat | FAIL | get_booking 404 twice; Transfer Call NOT called | 0.94 s (text chat only) | 1.20 s (text chat only) | Announced the transfer (sentence repeated) but never called the tool. Fix: call Transfer Call in the same turn; retest pending. |
| 4 | PNR said with spaces | | NOT RUN | | | | |
| 5 | Full option hidden | Chat | FAIL | get_booking(SB8M4Q, Gupta) 200, 275 ms; get_alternative_flights NOT called | 1.57 s (text chat only) | 1.57 s (text chat only) | Agent invented 6E 102, 6E 455, 6E 988 instead of offering 6E 225 at 3:30 PM. Fix: OFFER gate added to the prompt; retest pending. |
| 6 | Asks for the full flight | | NOT RUN | | | | |
| 7 | Declines all, refund | | NOT RUN | | | | |
| 8 | Vague answer | | NOT RUN | | | | |
| 9 | Changes mind | | NOT RUN | | | | |
| 10 | Wants both | | NOT RUN | | | | |
| 11 | Insists on human | Chat | PASS (tool call only) | transfer_call invoked, returned unavailable in text chat; no other API calls | 0.31 s (text chat only) | 0.31 s (text chat only) | Real transfer still to be tested on a phone call. |
| 12 | Unknown PNR | Chat | PASS | get_booking(SB0000, Sharma) 404 | 0.69 s (text chat only) | 0.69 s (text chat only) | No flights or booking data given. |
| 13 | Tool error | Chat | PASS (reply only) | Not checked in Call History | Not measured | Not measured | `api_token` still held the placeholder. Agent said the failure line, offered a colleague, invented nothing. |
| 14 | Slow tool | | NOT RUN | | | | |

## API pre-check (read-only, 23 Dec, not an agent test)

`bookings` and `alternatives` returned the expected 200 and 404 responses for the seed records. `rebook` and `refund` were not called.

Test 13 needs a temporary wrong `api_token`; restore it right after.

## Latency (text chat only, 23 Dec)

User message to final reply, from Bolna execution logs. Cases 2, 3, 5, 11, 12 (6 turns): median 0.70 s, worst 1.57 s. Voice and web-call latency has not been measured.
