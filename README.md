# IndiGo flight rebooking voice agent (Bolna, English + Hindi)

Mesa School case study. Mock API and mock data. Not affiliated with or endorsed by IndiGo.

The agent ("Asha") verifies a passenger by PNR and last name, explains the cancellation, offers flights with free seats, then rebooks **or** refunds after a clear yes. It transfers to a person on request.

## Components
| Part | Choice |
|---|---|
| Platform | Bolna |
| Speech to text | Deepgram nova-3 (en, hi) |
| LLM | OpenAI gpt-5.4-mini, temperature 1, 250 max tokens, reasoning none |
| Text to speech | Sarvam bulbul:v3, voice Ritu |
| Tools | get_booking, get_alternative_flights, rebook_flight, refund_booking |
| Handoff | Bolna Transfer Call |

gpt-5.4-mini is used instead of gpt-4.1-mini because Bolna's docs say gpt-4.1-mini stops working on 31 Dec 2026.

## Files
- `prompt/`: system prompt and welcome lines
- `tools/`: tool JSON, with `<SANDBOX_KEY>` and `<TRANSFER_NUMBER>` placeholders
- `test_log.md`: test results

## Behaviour added after testing
- Reads the PNR back before lookup; a PNR is always six characters.
- Asks window, middle or aisle and front or back, with a recommendation. The seat is assigned by the system and is not promised.
- Stays in the chosen language until the caller asks to change.
- After two unheard PNR attempts the agent offers typing it on the demo page or a colleague, and waits for the answer.
- Web calls cannot transfer to a person; phone calls can. The agent says what to do before transferring.

## Known limits
- "Only one write per call" is enforced by the prompt, not by the server.
- Email notification: not built (no notify endpoint in the problem pack).

## Links
- Public demo call: https://adarshkulkarni-end-term.vercel.app (web call; transfer to a human works only on phone calls)
- Bolna agent ID: `6e1eaf84-5503-4166-907c-17fb9249c132`
- Pitch deck: https://gamma.app/docs/6vkbh7c8poces6q
- One-page note: `one_page_note.md`
