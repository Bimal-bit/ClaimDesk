# Product note: ClaimDesk (one page)

Name: <your name>

## 1. Who I'm building for

**The customer: Neha, 33, Bengaluru, on her phone at 8:40 pm.** Someone reversed into her
parked Baleno. She is not an insurance expert; she is a person on the worst day of her month
with two questions — *what happens now?* and *what do I get?* She gets one shot at telling us
what happened. ClaimDesk's moment for her: file the claim in under three minutes, see the money
before she submits, and a tracking page that answers "what's next?" without a phone call.

**The ops officer: claim #200 of the day, 2 pm.** Most claims are simple; her queue mixes them
with the few that need judgment. Her moment: 40 open claims and a system that has already
separated routine from risky — and shows its working, so she can trust it in seconds or
overrule it just as fast, with the override on record.

## 2. My bet

**ClaimDesk shows the money while the customer is still typing — and tells her when claiming
is a bad deal.**

A typical claim form asks questions and goes quiet about money until an adjuster calls weeks
later. Ours puts a live, plain-language payout estimate beside the form, recalculated as
documents and estimate lines change — and because we implement the policy rules, we can do what
no form does: when a claim would cost more in lost no-claim bonus than it pays out, we say so
*before* submission and hand the decision to the customer.

Where we'll see it: a sticky **"What you'd get"** card in the filing wizard (sketch below),
powered by the **same engine** that answers the judges' API — one pipeline, so what the
customer sees is exactly what `check_practice.py` tests. No divergence, no surprises at renewal.

## 3. My two screens

Customer — filing wizard, step 3 (phone width). The single most important thing is the
"What you'd get" card: money answers itself before the form finishes.

```
      ┌──────────────────────────────┐
      │ File a claim        step 3/4 │
      │ MP-1006 · Maruti Baleno      │
      │                              │
      │ What happened?               │
      │ ┌──────────────────────────┐ │
      │ │ Reversed into a pole;    │ │
      │ │ rear bumper cracked.     │ │
      │ └──────────────────────────┘ │
      │                              │
      │ ╔═ What you'd get ═════════╗ │
      │ ║ ≈ Rs 2,500               ║ │
      │ ║ Repair Rs 3,500          ║ │
      │ ║ You pay   Rs 1,000       ║ │
      │ ║ ──────────────────────── ║ │
      │ ║ ⚠ Claiming may cost you  ║ │
      │ ║ Rs 4,000 of your 50%     ║ │
      │ ║ no-claim bonus at        ║ │
      │ ║ renewal.                 ║ │
      │ ║ [ Claim anyway ]         ║ │
      │ ║ [ Withdraw claim ]       ║ │
      │ ╚══════════════════════════╝ │
      │ ← Back        [ Submit  → ]  │
      └──────────────────────────────┘
```

Ops — the queue. The single most important thing is the **Why** column: every automated
decision shows its rule and its numbers, so the queue is trusted at a glance and every
override lands in the audit trail.

```
┌ ClaimDesk Ops ───────────────────────────────────────────────┐
│ Search [MP-1006]  Status [All v]  Flag [Needs attention v]   │
├─────────┬────────┬────────────────┬──────────────────────────┤
│ Claim   │ Policy │ Status         │ Why (engine)             │
├─────────┼────────┼────────────────┼──────────────────────────┤
│ CL-0116 │ MP-1006│ SENIOR_REVIEW  │ R4: theft                │
│ CL-0112 │ MP-1001│ DOCS_PENDING   │ R3: missing DL, estimate │
│ CL-0113 │ MP-1009│ DOCS_PENDING   │ S2 due: 3 reminders, 15d │
├─────────┴────────┴────────────────┴──────────────────────────┤
│ Detail: policy · vehicle · docs · estimate · timeline ·      │
│ audit trail ("12-11 12:00 engine triaged → SENIOR_REVIEW")   │
└──────────────────────────────────────────────────────────────┘
```

## 4. My assumptions

The rulebook leaves three things open. We emailed the PO; until an answer arrives, these
defaults ship and each is recorded in our decision log.

1. **`missing_documents` is filled for every claim, not only when status is `DOCS_PENDING`.**
   B1 reads as a standalone check, and ops needs the list even on a claim that's being
   rejected. R3 tells us the status when docs are missing; it doesn't say to blank the
   field elsewhere.
2. **B2 flags are computed on every claim, including rejected ones.** The header says
   "computed on every new claim"; the triage rules *add* their own flags (POLICY_INACTIVE,
   EXCLUSION) on top rather than replacing them.
3. **What happens after the NCB advisory (R6) is unspecified.** Our design: the customer's
   choice — proceed or withdraw — re-runs triage (proceed → the normal R7/R8 path; withdraw →
   the claim closes without payout). Every choice is audit-logged and ops can override.
   Rejections are never messaged automatically (B4) — a human confirms first.

