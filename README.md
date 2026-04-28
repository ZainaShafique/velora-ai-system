# Velora — Intelligent Omnichannel AI Communication System

> Production-ready AI platform handling customer service and sales automation 
> across Voice, Web Chat, and WhatsApp — built from scratch in Python.

---

## Results

| Metric | Result |
|---|---|
| Cost reduction | 99% (£4,500 → £45/month) |
| Query accuracy | 96% |
| Average response time | 1.1s (KB mode) / 1.4s (Voice) |
| Simultaneous conversations | 20+ (thread-safe) |
| Automated test coverage | 54 tests across full stack |
| Intent accuracy (after slang normalisation) | 91.3% (up from 61%) |

---

## What It Does

Velora is a single AI engine that handles three communication channels simultaneously:

- **Web Chat** — real-time customer service via WebSockets
- **Telephone** — voice call integration via Twilio
- **WhatsApp** — automated messaging with order handling

---

## How It Works

**Hybrid KB/GPT Architecture:**
- 75% of queries are answered instantly from a deterministic knowledge base
- Only genuinely complex queries escalate to GPT-4 — keeping costs low and latency down

**Custom NLP Pipeline:**
- Intent detection across 12 categories
- Sentiment analysis across 6 emotional states (including sarcasm detection)
- 60+ regex substitution patterns for UK slang normalisation
- Full entity extraction for conversational ordering

**Abandoned Cart Recovery:**
- Three-email pipeline personalised by GPT-4
- Triggered automatically at 30 min / 24 hr / 48 hr

**Real-Time Analytics Dashboard:**
- Sentiment trends, channel breakdown, cart recovery rates

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Backend | Python, Flask, Socket.IO |
| AI/ML | GPT-4 API, custom NLP pipeline |
| Voice | Twilio Voice API |
| Messaging | Twilio WhatsApp API |
| Real-time | WebSockets |
| Testing | 54 automated tests |

---

## Project Context

Built as my Final Year Dissertation Project — BSc Computer Science with AI,
University of Hertfordshire (2026).

This started as an academic project. It ended as a system I'd genuinely deploy.

---

## Contact

**Zainab Shafique**  
zainabkimama@gmail.com  
[LinkedIn](https://www.linkedin.com/in/zainabshafique-/)
