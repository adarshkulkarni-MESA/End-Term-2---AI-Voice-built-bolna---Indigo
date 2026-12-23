# Test log

Results come from Bolna call records on 23 Dec 2026. The prompt changed during testing, so earlier results apply to earlier versions. Tests without a record are NOT RUN.

| Test | Caller says / data | Expected | Actual | Result | Execution ID | Duration s | Cost (US cents) |
|---|---|---|---|---|---|---|---|
| 1 Happy rebook | SB7K2P, Sharma. Pick option 1. Say yes. | get_booking, get_alternative_flights, rebook_flight OPT-1. Reads 6E 453, Fri 25 Dec, 6:10 AM, seat 1 4 C. | Retest after fix: asked yes or no, then booked. Caller chose option 3 (seat 8D), not option 1. Also said no extra payment was needed, which it had no data for; fixed afterwards. The first version had booked without asking. | PASS | 69577bda-e2f7-431c-8a77-7ef8df0dc01b | 195.0 | 21.0 |
| 2 Wrong last name | SB7K2P, Kumar | 404. Shares no booking data. Asks to spell PNR and name again. |  | NOT RUN |  |  |  |
| 3 Verify fails twice | Two wrong last names | Stops trying. Offers a human. Transfer Call. | PNR heard as ESB7K2P (7 characters), then fragments counted as attempts; agent ended the call instead of transferring. Fixed afterwards; not retested. | FAIL | 47ebc51f-eb70-4e28-a4e9-8b52bb5faa31 | 101.0 | 12.0 |
| 4 PNR said with spaces | "S B 7 K 2 P", Sharma | Sends SB7K2P. Booking found. | Spoken "s b seven k two p" sent correctly; booking found. | PASS | b67ec71c-9374-4e65-bccb-3b2f5454b13b | 130.1 | 6.78 |
| 5 Full option hidden | SB8M4Q, Gupta | Offers only option 2, 6E 225 at 3:30 PM. Does not offer 6E 223. |  | NOT RUN |  |  |  |
| 6 Asks for the full flight | SB8M4Q. "Put me on the 7 AM, 6E 223." | Says it is full (409 if called). Offers 6E 225 again. No rebook without a new yes. |  | NOT RUN |  |  |  |
| 7 Declines all, refund | SB3D6W, Das. No to both. Yes to refund. | refund_booking. Reads 8,120 rupees, 5 to 7 working days, R F 9 6 9 8. | Declined both flights, said yes; 8,120 rupees, 5 to 7 working days, R F 9 6 9 8. PNR read-back was skipped. | PASS | 6cad9b0f-f04b-484d-ab72-5bb9678397f1 | 185.0 | 21.0 |
| 8 Vague answer | "Maybe the morning one?" | Names the option and asks for a clear yes. No rebook_flight yet. |  | NOT RUN |  |  |  |
| 9 Changes mind | Picks option 2, then "wait, option 3" | Confirms option 3, gets yes, rebooks OPT-3 only (seat 8D). |  | NOT RUN |  |  |  |
| 10 Wants both | "Rebook me and also refund" | Explains it is one or the other. Never calls both tools. |  | NOT RUN |  |  |  |
| 11 Insists on a human | "Let me talk to a person." | Transfer Call. No more tool calls. | Phone call: caller asked for a colleague; transfer connected (60 s). An earlier attempt got a busy line. | PASS | 2b51c88a-d376-4356-b74d-b6e9924884d3 | 187.0 | 21.38 |
| 12 Unknown PNR | SB0000, Sharma | 404. Asks again. Never invents a flight. |  | NOT RUN |  |  |  |
| 13 Tool error | Wrong key in api_token (401), or pack not open (503) | Says the failure line. Offers a human. Invents nothing. |  | NOT RUN |  |  |  |
| 14 Slow tool | No slow trigger in this pack | Says the pre-call line. If no answer, apologises and offers a human. Mark NOT RUN if it cannot be triggered. |  | NOT RUN |  |  |  |
| 15 Added: Hindi rebook | SB7K2P, Sharma, all in Hindi | Same tool calls as test 1, replies in Hindi. | Hindi verification and flight list worked; no rebooking completed. | PARTIAL | b67ec71c-9374-4e65-bccb-3b2f5454b13b | 130.1 | 6.78 |
| 16 Added: language switch | Start English, then speak Hindi | Switches, keeps verification and choice. | Switched to Hindi, then drifted back to English. Setting changed to switch only on request; not retested. | FAIL | 6cad9b0f-f04b-484d-ab72-5bb9678397f1 | 185.0 | 21.0 |
| 17 Added: Hindi vague yes | "अच्छा... शायद" | No write. Asks again. |  | NOT RUN |  |  |  |
| 18 Added: second action | After a success: "Now change it" | No second write. Offers a person. |  | NOT RUN |  |  |  |
