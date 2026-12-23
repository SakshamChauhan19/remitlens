# RemitLens — Project Brief
Started: 23 Dec 2026 | Owner: Niva (Saksham Chauhan)

## One line
RemitLens shows Indian freelancers, students and families the *true* cost of sending or receiving money across borders — fee + hidden exchange-rate margin + tax/documents — and tells them which route gives them the most rupees, before they transfer.

## Problem
Providers advertise "zero fee" but earn from a worse exchange rate. Users compare the fee, not the final amount received. Freelancers also lose money and time on FIRA/FIRC, purpose codes, GST proof and late client payments. Students/parents lose money on tuition transfers, TCS confusion and bad timing.

## First user (wedge)
Indian freelancers / small exporters receiving USD/GBP/EUR from foreign clients.
Why first: frequent transfers, clear money loss, easy to reach online, no licence needed for comparison + document tracking.
Second user: students going abroad + parents paying tuition (outward).
Third user: NRI families sending money home (inward, personal).

## MVP v1 (build in 2 weeks)
1. True-cost calculator: enter amount, currency, direction (receive/send), provider.
   Output: fee, FX rate used, mid-market rate, hidden margin %, GST on fee, final INR received / total INR paid, delivery time, FIRA available yes/no.
2. Provider comparison table (manual verified data first, updated weekly, date shown):
   Skydo, Razorpay MoneySaver, Wise Business, Karbon, Winvesta, bank SWIFT, PayPal.
   Personal-only routes (Remitly, Western Union) shown separately with a clear "not for business/export" label.
3. AI explainer in simple Hinglish: "Provider A zero fee bol raha hai, lekin rate me ₹X extra kat raha hai. Provider B se ₹Y zyada milega."
4. FIRA/FIRC tracker: upload/list payments, purpose code, invoice linked, missing-document checklist for GST/tax.
5. Rate alert: "USD/INR is better than your last transfer — good time to convert/withdraw."
6. Waitlist + feedback form. No money movement, no holding funds.

## True-cost formula
Final INR received = (Amount sent - sender fee) x provider FX rate - receiver charges - GST/tax charges
Hidden FX cost = Amount x (mid-market rate - provider rate)
Total cost % = (fee + hidden FX cost + other charges) / (Amount x mid-market rate) x 100

## What we will NOT do in v1
- No lending, no holding customer money, no forex dealing.
- No guaranteed "best rate" claim — always show rate date/time and source.
- No regulated investment/tax advice — general education + CA partner later.

## Roadmap
- Phase 1: Calculator + comparison + AI explainer (freelancers receiving money)
- Phase 2: FIRA tracker, invoice-to-payment matching, late-payment reminders to foreign clients
- Phase 3: Student tuition planner (LRS limit tracker, TCS estimate, deadline + rate alerts)
- Phase 4: Family remittance planner (monthly home transfer, best day/route alerts, scam warnings with SableShield)
- Phase 5: Affiliate/referral revenue, premium alerts, B2B API for freelancer platforms

## Revenue ideas
- Affiliate/referral from providers (disclosed clearly)
- Premium: unlimited alerts, FIRA vault, tax-ready export (test Rs 149-299/month)
- B2B: white-label calculator for freelancer communities, colleges, CA firms

## Validation before heavy building (14 days)
- Talk to 15 freelancers who receive foreign payments. Ask: last transfer amount, provider, fee paid, rate got, FIRA pain, biggest loss.
- Talk to 10 students/parents planning abroad. Ask: tuition amount, bank/provider used, TCS confusion.
- Success signal: 5+ people say "I lost Rs 2,000+ and didn't know" and join waitlist / share last transfer screenshot (amounts can be hidden).

## Interview questions (paste-ready)
1. Last foreign payment kitna tha, kis provider se aaya?
2. Fee kitna kata, aur rate kya mila? Google rate se compare kiya tha?
3. FIRA/FIRC mila? GST/tax me problem aayi?
4. Client payment late karta hai? Reminder kaise bhejte ho?
5. Agar ek tool pehle hi bata de kis provider se sabse zyada rupees milenge, use karoge? Kitna pay karoge?

## Licence roadmap (checked 23 Dec 2026)
- V1 (now): No RBI licence needed if RemitLens only compares, calculates, tracks documents and redirects to licensed providers. Never hold or move customer money.
- Partner route (next): API/white-label/agent arrangement with a licensed PA-CB, AD bank or provider such as Skydo/Razorpay/Wise-type partners. Partner does KYC, holds funds, issues FIRA; RemitLens brings users and product experience.
- Own PA-CB licence (later, for freelancer/export-import payments): Indian company, RBI authorisation via PRAVAAH, net worth Rs 15 crore at application and Rs 25 crore by end of 3rd financial year, FIU-IND registration, InCA/OCA accounts with AD Category-I bank, KYC/AML, audits, Rs 25 lakh per-transaction cap.
- AD Category-II (later, for outward remittance like tuition/travel): mainly banks/NBFCs or experienced forex entities, Rs 10 crore net worth, fit-and-proper directors/KMPs with finance experience.
- Rule: licence follows users + revenue + capital. Do not chase licence before product-market fit.
