# One-page note: IndiGo rebooking voice agent

## Latency (measured from Bolna call records, 130 turns, 23 Dec 2026)
| Measure | Median | Worst |
|---|---|---|
| Model first token + voice first audio, per turn | 0.49 s | 2.34 s |

This excludes the wait to detect that the caller stopped speaking (set to 0.4 s) and network time.

## Cost per call
| Item | Value |
|---|---|
| 2 phone calls of about 3 minutes, total charged by Bolna (measured) | 21 US cents each, about Rs 19 (Rs 90 per US dollar is an estimate) |
| 3 web calls, no telephony (measured) | 2.75 to 6.78 US cents each |

## Business case (estimates)
| Assumption | Value |
|---|---|
| Calls per month | 10,000 |
| Human-handled call | Rs 60 (low end of vendor figures of Rs 40 to 150) |
| AI calls handed to a human | 20% |
| All human | Rs 6.0 lakh a month |
| AI first (Rs 19 a call, plus 20% to a human) | Rs 3.1 lakh a month |
| Saving | Rs 2.9 lakh a month |
| Payback on a Rs 5 lakh setup | under 2 months |

## Sources
- November 2025 cancellations (DGCA data): https://www.businesstoday.in/amp/latest/corporate/story/indigo-flight-chaos-dgca-doubles-carriers-curtailment-to-10-from-5-after-951-cancellations-in-november-505891-2025-12-09
- December 2025 cancellations (Lok Sabha answer): https://www.freepressjournal.in/india/indigo-cancelled-5689-flights-in-december-2025-affecting-over-9-lakh-passengers-civil-aviation-ministry-tells-lok-sabha
- Human call cost (vendor estimates): https://caller.digital/blog/ai-voice-agent-vs-human-india-cost-roi and https://myoperator.com/blog/ai-support-agent-vs-call-center-india-cost-2026
- Cancellation rules summary: https://en.vikaspedia.in/viewcontent/social-welfare/social-awareness/consumer-education/guidelines-for-air-passenger-compensation-due-to-cancellation-and-delay-in-flight

## Risks
1. Phone audio confuses B and P: the agent reads the PNR back before lookup.
2. The first version booked without asking yes or no: fixed in the prompt and tool description; retest required.
3. "One action per call" is enforced by the prompt, not the server.
