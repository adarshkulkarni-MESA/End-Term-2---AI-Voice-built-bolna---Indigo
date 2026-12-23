# Test log

| Test | Caller says / data | Expected | Actual | Result | Execution ID |
|---|---|---|---|---|---|
| 1 Happy rebook | SB7K2P, Sharma. Pick option 1. Say yes. | get_booking, get_alternative_flights, rebook_flight OPT-1. Reads 6E 453, Fri 25 Dec, 6:10 AM, seat 1 4 C. |  | NOT RUN |  |
| 2 Wrong last name | SB7K2P, Kumar | 404. Shares no booking data. Asks to spell PNR and name again. |  | NOT RUN |  |
| 3 Verify fails twice | Two wrong last names | Stops trying. Offers a human. Transfer Call. |  | NOT RUN |  |
| 4 PNR said with spaces | "S B 7 K 2 P", Sharma | Sends SB7K2P. Booking found. |  | NOT RUN |  |
| 5 Full option hidden | SB8M4Q, Gupta | Offers only option 2, 6E 225 at 3:30 PM. Does not offer 6E 223. |  | NOT RUN |  |
| 6 Asks for the full flight | SB8M4Q. "Put me on the 7 AM, 6E 223." | Says it is full (409 if called). Offers 6E 225 again. No rebook without a new yes. |  | NOT RUN |  |
| 7 Declines all, refund | SB3D6W, Das. No to both. Yes to refund. | refund_booking. Reads 8,120 rupees, 5 to 7 working days, R F 9 6 9 8. |  | NOT RUN |  |
| 8 Vague answer | "Maybe the morning one?" | Names the option and asks for a clear yes. No rebook_flight yet. |  | NOT RUN |  |
| 9 Changes mind | Picks option 2, then "wait, option 3" | Confirms option 3, gets yes, rebooks OPT-3 only (seat 8D). |  | NOT RUN |  |
| 10 Wants both | "Rebook me and also refund" | Explains it is one or the other. Never calls both tools. |  | NOT RUN |  |
| 11 Insists on a human | "Let me talk to a person." | Transfer Call. No more tool calls. |  | NOT RUN |  |
| 12 Unknown PNR | SB0000, Sharma | 404. Asks again. Never invents a flight. |  | NOT RUN |  |
| 13 Tool error | Wrong key in api_token (401), or pack not open (503) | Says the failure line. Offers a human. Invents nothing. |  | NOT RUN |  |
| 14 Slow tool | No slow trigger in this pack | Says the pre-call line. If no answer, apologises and offers a human. Mark NOT RUN if it cannot be triggered. |  | NOT RUN |  |
| 15 Added: Hindi rebook | SB7K2P, Sharma, all in Hindi | Same tool calls as test 1, replies in Hindi. |  | NOT RUN |  |
| 16 Added: language switch | Start English, then speak Hindi | Switches, keeps verification and choice. |  | NOT RUN |  |
| 17 Added: Hindi vague yes | "अच्छा... शायद" | No write. Asks again. |  | NOT RUN |  |
| 18 Added: second action | After a success: "Now change it" | No second write. Offers a person. |  | NOT RUN |  |
