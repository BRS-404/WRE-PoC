# Rolling Engine: Formula & Injection Lab

Interactive single-file proof-of-concept for auditing a roguelite talent-rolling pipeline. Instead of only inflating outliers, it gates candidates with cooldowns, hard mutex bans, negative weight repulsion, synergy scaling, and a 1,000-ticket raffle.

Live demo: https://brs404-wre-poc.netlify.app/

## What's Inside

`index.html` is self-contained (Tailwind CSS v4 browser build, MathJax 3, and an inline ES module):

- **Talent Registry & Injection:** Seeds 5 default nodes (`1001`–`3001`) and lets you inject custom entries with tags and optional capstone flags. Persists changes in `localStorage` under `CUSTOM_TALENT_REGISTRY`.
- **Session Modifiers:** Level slider (`1`–`80`), simulated owned talents (`1001`, `1002`), toggleable `frost` repulsion (`0.15`) and `melee` mutex ban (`0`), and a `fire` momentum slider (`1.0x`–`3.0x`).
- **4-Pass Sieve (`processPipelineSieveEngine`):**
  1. **Cooldown filter:** Drops nodes seen within `N = 8` levels (`currentLevel - lastSeen >= 8`), unless bypassed by owned-talent state.
  2. **Repulsion & Mutex:** Zeroes `melee`-tagged nodes when active; multiplies matching `frost` repulsion tags by `0.15`.
  3. **Synergy & Momentum:** Applies capstone prerequisite multipliers (`1.10x` partial, `1.25x` full) and `fire` momentum scaling.
  4. **Normalization & Raffle:** Floors weights into 1,000 tickets (dumping truncation remainder onto the last entry), draws up to 3 unique cards, and records `LocalHistoryLog`.
- **Audit Table & Yield Cards:** Step-by-step weight trace per node alongside the 3-card roll output.

## Running It

No install or build step. Serve `index.html` over any static HTTP server (or open it directly, though `localStorage` and module scripts behave cleanest over local HTTP). To reset injected nodes, clear `CUSTOM_TALENT_REGISTRY` in browser storage.

## Known Quirks / POC Caveats

- **Display vs. implementation drift:** The MathJax header writes biases/momentum as exponents, while the JS applies them as linear multipliers; the UI legend also states `<= 8` lockout where the filter requires `delta >= 8`.
- **Client-side only:** No backend, schema validation, or collision guard beyond duplicate-ID alerts. Capstone prerequisites on injected nodes default to `[1001, 1002]`.

## Attribution

Systems architecture and gating rules by BRS-404; algebraic framing, syntax, and simulation code were AI-assisted for this POC.
