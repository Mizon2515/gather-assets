# Gather — Host Legal Docs

Templates for bringing new hosts onto Gather. Two documents work together:

- **`host-agreement.md`** — the master Host Agreement (the legal spine). Same for every host. Rarely changes.
- **`order-form.md`** — the per-host cover sheet with the variable commercial terms (plan, price, free period, start date). One per host.

The master agreement references "the fees set out in the Order Form", so you never rewrite the master. Each new host = one new Order Form.

---

## How to onboard a new host

1. Fill in a new Order Form for the host (see prompt below).
2. Send them **both** the Host Agreement and their completed Order Form.
3. Both parties sign the Order Form.

---

## Prompt to fill in for a new host

Paste this to Claude and fill the brackets:

> Fill in a Gather Order Form from `legal/order-form.md` for a new host.
> - Host legal name: [ ]
> - Trading name: [ ]
> - Address: [ ]
> - Contact name + email: [ ]
> - Country of operation: [ ]
> - Plan: [monthly / annual]
> - Subscription fee: [£ / mo or /yr]
> - Free or intro period: [e.g. £0 for first 12 months, or none]
> - Transaction fee: [default 2%]
> - Start date: [ ]
> - Initial term: [e.g. 12 months]
> - Done-for-you services included: [e.g. website build, email automation]
> - Any bespoke terms: [ ]
>
> Output the completed Order Form. Then render it as a PDF for signature.

---

## Fields that vary host to host (everything else stays fixed)

| Field | Notes |
|---|---|
| Subscription fee | Standard monthly/annual price — **confirm the standard number** |
| Free / intro period | e.g. founding hosts get £0 for 12 months |
| Transaction fee | Default 2% |
| Start date + initial term | |
| Done-for-you services | What this host gets beyond platform access |
| Bespoke terms | Anything one-off for this host |

## Fixed across all hosts (in the master agreement)

- 2% transaction fee mechanics
- Stripe processing fees passed through to host
- £20 dispute / chargeback fee
- Host is merchant of record; host bears refunds
- Liability cap, indemnity, IP, GDPR
- England & Wales governing law (with a clause allowing novation to a US entity later)

---

## ⚠️ Before any host signs

These are strong drafts, **not legal advice**. Get a solicitor to review once before use — especially given cross-border hosts, payment processing, and the planned move to a US entity. After the one-off review, the templates are reusable.
