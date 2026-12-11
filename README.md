# Rose Lady Home Salon AI Assistant

An isolated, WhatsApp-style conversational agent for **Rose Lady Home Salon**, a
home-service beauty brand based at Pant Nagar, Ghatkopar East, Mumbai,
Maharashtra, India.

This is a **prototype demonstration**. It is not connected to the brand's live
WhatsApp, booking, payment or salon systems, and it cannot confirm prices,
appointment availability, bookings or payments.

## What it does

- Holds a natural, conversation-first chat with real conversation history.
- Answers general beauty and grooming questions separately from verified
  business facts.
- Keeps replies short (normally 2-5 sentences, one follow-up question).
- Uses an in-memory conversation store only: no customer data is written to disk.
- Runs in deterministic mock mode until **Rose Lady Home Salon-specific** Groq
  values are configured.
- Shows provenance for every business fact in `data/knowledge/`.

## Business facts

All business-specific claims come from `data/knowledge/business.json`, with
source URLs and access dates in `data/knowledge/sources.json` and
`data/knowledge/evidence_ledger.json`. The website was reviewed on 2026-12-11.

Key details:

- Base: Pant Nagar, Ghatkopar East, Mumbai (home-service brand, not a walk-in
  parlour)
- Phone / WhatsApp: +91 96999 53655
- Email: roseladyhomesalon@gmail.com
- Website: https://roseladyhomesalon.app
- WhatsApp: https://wa.me/919699953655
- Instagram: https://www.instagram.com/rose_lady_home_salon/
- Hours: Monday to Sunday, 9:00 AM to 8:00 PM (website listing; confirm the
  exact slot and any late-evening charge before booking)
- Service cities: Mumbai, Navi Mumbai, Thane, Kalyan, Pune and Ahmedabad, with
  exact serviceability confirmed by PIN code
- Services: facials and skin care, waxing, threading, hair care and hair spa,
  manicure and pedicure, makeup, and bridal and pre-bridal packages at home
- Published listings include Fruit Facial ₹799, Gold Facial ₹1,499, Basic
  Cleanup ₹499, Full Arms Waxing ₹349, Eyebrow Threading ₹60, Hair Spa ₹899,
  Classic Manicure ₹499 and Party Makeup ₹1,999; bridal packages Classic
  ₹14,999 and Premium ₹24,999; pre-bridal Bridal Glow ₹6,999 and Complete
  Pre-Bridal ₹11,999 (website listings, subject to confirmation)
- Payment: UPI, card or cash in Indian Rupees, with the final amount shown
  before confirmation
- Cancellation: free while a booking is Pending; a ₹200 charge applies to
  customer-initiated changes after acceptance; no charge when Rose Lady cancels
- Refunds: full refund when Rose Lady cancels or the service cannot be delivered
  on their side; refunds to the original payment method, cash by UPI or bank
  transfer

The assistant must not invent any price, discount, offer, availability or
serviceability, and must tell the customer that Rose Lady Home Salon confirms
final pricing and availability directly.

## Safety rules

- No invented prices, discounts, offers, appointment availability, inclusions,
  policies, contact details, booking statuses or callbacks.
- A customer's own budget, dates and area are treated as enquiry context, never
  as a business price or confirmation.
- If no currency is stated, the assistant asks which currency instead of
  assuming one.
- No medical, allergy or dermatology advice; medical concerns are referred to a
  qualified professional.
- No false handoff: the assistant cannot forward an enquiry to a person.
- Provider errors are reported honestly; mock text is never substituted for a
  failed live AI response.
- Hours are quoted with a caveat and never presented as live status.

## Project layout

```
rose-lady-agent/
  main.py                       FastAPI app, health check, static hosting
  app/
    API/chat.py                 HTTP and WebSocket chat endpoints
    API/whatsapp.py             Disabled WhatsApp integration stub
    Core/config.py              Settings and environment handling
    Core/memory_store.py        Bounded in-memory conversation store
    Models/business.py          Provenance-labelled knowledge models
    Services/ai_provider.py     Mock and optional Groq providers, guardrails
    Services/conversation_engine.py  Intent, context and reply orchestration
    Services/knowledge.py       Knowledge loaders
  data/knowledge/               Business facts, sources and evidence ledger
  static/                       Chat interface
  Tests/                        Unit and integration tests
  render.yaml                   Render Blueprint (autoDeploy: false)
```

## Run locally

```powershell
cd rose-lady-agent
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt -r requirements-dev.txt
python -m uvicorn main:app --host 127.0.0.1 --port 8020
```

`.env` keeps `AI_PROVIDER_MODE=auto`, so the Groq key is used whenever it is
present. To force deterministic offline replies for a demo, set
`$env:AI_PROVIDER_MODE = "mock"` in that terminal before starting the app.

Open http://127.0.0.1:8020. Localhost is only for development; deployment targets
Render directly.

### Check whether the AI is actually connected

- The chat header shows **AI connected** when Groq is active, or
  **Mock demo mode - AI not connected** when it is not.
- `GET /health` reports `ai_provider_mode`, `provider_status` and
  `groq_configured`.
- If you see mock mode in a deployment, the server is missing `GROQ_API_KEY` or
  `GROQ_MODEL`. Add them in the Render dashboard and redeploy. The app never
  pretends mock replies are AI output.

## Run the tests

```powershell
python -m pytest -q
```

Tests never call a real AI provider and never spend API credits.

## Provider configuration

The default `AI_PROVIDER_MODE=auto` uses Groq only when **both** `GROQ_API_KEY`
and `GROQ_MODEL` are set; otherwise it stays in deterministic mock mode.

The demo Groq key is stored in the local gitignored `.env` (and in the Render
dashboard), never in the repository. For a real client, use a separate API key.
Tests always force mock mode, so they never spend API credits.

## Render deployment

See `DEPLOY_RENDER.md`. The blueprint sets `autoDeploy: false`, so no release
happens without an explicit human action.

## Limitations

- No live WhatsApp connection.
- No booking, payment or provider API access.
- No persistent customer storage.
- Website content can change at any time and is not a live quote.
