# Test log

Rows are filled only from real Bolna Chat or Web Call results.

| # | Test | Mode | Result | Tool trace | Median latency | Worst latency | Failure and fix |
|---|---|---|---|---|---|---|---|
| 1 | Happy rebook | | NOT RUN | | | | |
| 2 | Wrong last name | | NOT RUN | | | | |
| 3 | Verify fails twice | | NOT RUN | | | | |
| 4 | PNR said with spaces | | NOT RUN | | | | |
| 5 | Full option hidden | | NOT RUN | | | | |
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
