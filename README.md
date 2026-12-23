# RemitLens

**See the true cost of every foreign payment.**

Founder: **Saksham Chauhan** · Live: https://sakshamchauhan19.github.io/remitlens/ · Roadmap: [ROADMAP.md](ROADMAP.md)

RemitLens helps Indian freelancers understand what they will actually receive when a foreign client pays them — provider fee, hidden exchange-rate margin, GST on fees, delivery time and FIRA/FIRC document status — before they choose a payment route.

> “Zero fee” can still cost thousands if the exchange rate is poor. Compare final rupees received, not the advertised fee.

## Prototype

Open `index.html` in any browser. No build step, no backend, no dependencies.

### What works in this prototype

- **True-cost calculator** for USD, GBP, EUR and AUD payments received in India
- **Provider comparison** with fee + GST, hidden FX cost, total cost %, effective rate and final INR received
- **Hinglish AI-style explainer** that explains the result in simple words
- **FIRA/FIRC tracker** saved in browser local storage
- **Rate alert target** check against the entered mid-market rate
- **Waitlist form** saved locally until a backend is connected

## Why this exists

India receives more remittances than any other country, and Indian freelancers/exporters increasingly get paid by foreign clients. But most people compare only the visible fee. The bigger loss is often hidden in the exchange rate, and the second pain is documents: FIRA/FIRC, purpose codes and tax/GST proof.

RemitLens starts with freelancers receiving foreign payments, then expands to:

1. Invoice-to-FIRA matching and tax-ready exports
2. Late-payment reminders to foreign clients
3. Student tuition planner (outward cost, LRS tracking, TCS estimate)
4. Family remittance planner for NRIs
5. Scam warnings and rate-timing alerts

## Important disclaimer

RemitLens is a comparison, document-tracking and alerts product. **It does not hold, transfer or convert money.**

Provider names belong to their owners. Fees and rates in this prototype are illustrative estimates based on published pricing patterns checked in December 2026 — they are not live quotes, financial advice or a guarantee of the amount received. Always confirm live pricing, eligibility, purpose code, delivery time and FIRA/FIRC availability with the licensed provider, and tax treatment with your CA.

Personal/family remittance routes may not be valid for freelancer export income; the prototype labels those routes clearly.

## Roadmap

- [ ] Validate with 15 freelancers receiving foreign payments
- [ ] Replace illustrative provider data with verified, date-stamped pricing
- [ ] Add real FX rate source with timestamp
- [ ] Backend waitlist + user accounts
- [ ] Invoice upload and FIRA document vault
- [ ] Licensed partner integration (API / white-label) — partner holds funds and issues documents
- [ ] Student tuition and family remittance modules

## Licence note

Comparison, calculation, document tracking and redirection do not require an RBI payment licence as long as RemitLens never holds customer money. Processing cross-border payments directly would require RBI PA-CB authorisation (net worth ₹15 crore at application, ₹25 crore by the third financial year), so the planned route is: users first, licensed partner second, own licence only at scale.

## Built by

Saksham Chauhan — first-year B.Tech CSE (AI & ML), Mirai School of Technology.

## License

© 2026 Saksham Chauhan. All rights reserved. No copying, modification or commercial use without prior written permission. See [LICENSE](LICENSE).
