# upi-sms-parser

I got tired of maintaining regex patterns every time a bank changed their SMS format, so I built an API for it


If you've ever built a personal finance app, expense tracker, or anything that reads Indian bank SMS — you know the pain.

You write a regex for HDFC. Works great. Then HDFC pushes an app update and suddenly half your parses break. You fix it. Then SBI changes theirs. Then ICICI has three different formats depending on whether it's UPI, NEFT, or a card transaction. Then your user is on Kotak and you haven't even started on that.

I spent more time maintaining these patterns than actually building the product. So I stopped and just built the thing properly.

**What I built:** UPI SMS Parser — an API that converts raw Indian bank SMS into structured JSON.

Example input:

```

Acct XX3421 debited INR 1000.00 to Swiggy via UPI. Ref: 4829104720

```

Example output:

```json

{
  "amount": 1000,
  "currency": "INR",
  "type": "debit",
  "merchant": "Swiggy",
  "merchant_category": null,
  "bank": "HDFC Bank",
  "account_masked": "XX3421",
  "reference_id": "4829104720",
  "balance_after": null,
  "transaction_date": "2026-05-05",
  "channel": "upi",
  "confidence": 0.9500000000000001,
  "parse_method": "rule_based",
  "raw_sms": null,
  "latency_ms": null,
  "is_financial": true
}
```

**How it works under the hood:**

It's a 3-tier waterfall — cheapest and fastest path runs first:

**Tier 1 — Rule engine** (~2ms): Regex patterns for 80+ banks. Handles 90%+ of real-world SMS.

**Tier 2 — NLP model** (~15ms): DistilBERT NER for formats the rules don't catch.

**Tier 3 — LLM fallback** (~500ms): Claude Haiku for anything truly novel. Every LLM hit gets logged for retraining Tier 2.

The idea is you only pay (in latency and cost) for what you actually need.

**Coverage:** 80+ banks at launch — HDFC, SBI, ICICI, Axis, Kotak, PhonePe, Google Pay, Paytm, and 70+ more.

**DPDP compliant:** Raw SMS never hits our database. Parse happens in-memory, only structured metadata is returned. Built this way from day one, not bolted on.

**Free tier:** 1,000 parses/month, no credit card required.

Live demo on the site if you want to paste your own SMS and see what comes out: https://upi-smsparser-site.vercel.app

Honestly posting here because I want early feedback more than anything else — especially from people who've actually dealt with this problem. What banks am I missing? What transaction types are breaking for you? Happy to answer anything about the architecture too.

