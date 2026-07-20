# The AI-Native Classroom (concept prototype)

**Live:** https://classroom.plantbotcomputing.co.uk · **Thesis:** [/thesis](https://classroom.plantbotcomputing.co.uk/thesis) · **Showcase:** [/showcase](https://classroom.plantbotcomputing.co.uk/showcase)

A working prototype of a classroom delivery layer built AI-native from the ground up — **AI proposes at speed; a named human decides every judgement that reaches a learner.**

## What it demonstrates

- **A novel human-AI interaction paradigm**: the shadow-mode Marker Console. The model drafts marks against a real mark scheme; the teacher reveals, accepts, amends or rejects; every action lands in an append-only audit log. The accountable party is fixed by design.
- **Governance enforced in-product, not beside it**: pseudonymised inputs, human marker of record, DPIA-gated design, synthetic records throughout.
- **Capability measured the way assessment science measures it**: baseline → teach → assess → reteach — never engagement proxies.

## Architecture (honest sketch)

```
Browser (this repo: single-file front end, no build step)
   │
   ├── Simulated engine (default) — deterministic, works offline, always demoable
   │
   └── Live engine (gated) ──► Cloudflare Worker proxy ──► Claude API
        · passcode-gated per session          · API key held server-side only
        · every response badged               · never exposed to the client
          "simulated" or "live"
```

**The Worker proxy is deliberately NOT in this repo** — publishing the gate would defeat the gate. The front end shows the pattern: the client never touches a key; the passcode unlocks a session, not a credential.

## Honest boundary

This is a **concept prototype**: simulated or gated-live AI, wholly synthetic and pseudonymised records, no real pupil data, no attainment claims. The curriculum it references is authored and published at [plantbotcomputing.co.uk](https://plantbotcomputing.co.uk) — "published", not "adopted".

## Run it

Open `site/index.html` in a browser. No build step, no dependencies — the whole interactive prototype is a single file by design.

*An independent concept by Saqub Hussain. Not affiliated with Anthropic or Google.*
