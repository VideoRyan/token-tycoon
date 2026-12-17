# Token Tycoon

A satirical browser idle/incremental game about scaling AI. Prompt your way from a toaster with autocomplete to the heat death of the universe (now available as a subscription tier).

## Play

Open `index.html` directly in a browser (double-click it), or serve the folder:

```bash
cd ~/games/token-tycoon
python3 -m http.server 8000
```

Then visit http://localhost:8000. No build step, no internet, no dependencies. Progress is saved in your browser's localStorage.

## How to play

- **Prompt**: click the big glowing button (or press **Space**) to generate tokens.
- **Infrastructure** (right side): buy generators. Use **×1 / ×10 / ×100 / Max** to buy in bulk. New tiers are revealed as you earn more; the next one shows as "???". Later tiers are also locked by **investors** until you have raised enough Funding Rounds (see below).
- **Upgrades** (middle): boost a generator tier at ownership milestones (1/10/25/50/100), strengthen prompts, make prompts scale with your tokens/second, cut costs, create synergies, and more. Hover an upgrade to see what it does and what it requires.
- **Hype**: prompting fills the Hype meter (+0.5% production per point). At 100 you can **Go Viral** for ×7 production for 30s.
- **Context Window**: fills while you keep prompting and drains when you stop. A full window gives +25% production (up to +100% with upgrades). Once full it stays full for 3 seconds before it starts draining.
- **Random events**: floating icons appear now and then. Click them for a Viral Demo frenzy, a Benchmark Leak, a hallucinated bonus, grant money or an angel investor. Red ones (GPU Shortage, Cloud Outage) are bad news, so you can just let them float away.
- **Funding Rounds (prestige)**: once you've earned 1 billion tokens all-time you can raise a round. This resets tokens, generators and upgrades in exchange for **Equity**. Equity boosts global production forever (with diminishing returns), buys Board Perks such as Seed Money, a Golden Parachute and an Auto-Prompter Intern, and each round you raise convinces investors to fund bigger infrastructure.
- **Goal line**: the panel under the meters tells you the next tier, whether investors are blocking it, and how much Equity a round would give right now.
- **Offline progress**: your infrastructure keeps working while you're away, at 50% efficiency (upgradable) for up to 8 hours.
- **Settings (⚙️)**: sound toggle, save now, export/import save as text, hard reset. Autosaves every 10 seconds and when you leave the page.

Achievements each give +1% global production. The news ticker scrolls satirical headlines that change as your empire grows.

Works on phones and tablets with a touch-friendly tab layout.

## The scaling loop (v0.2)

The game is built around raising Funding Rounds. A single run can only get so far; each round makes the next run faster and opens the next pair of tiers.

**Investor gates** (funding rounds you must have raised before a tier can be built):

| Tiers | Needs |
|---|---|
| 1–7 (Toaster … Server Rack) | nothing |
| 8–9 (Colo Cage, Hyperscale) | 1 round |
| 10–11 (The Cloud, Orbital) | 2 rounds |
| 12–13 (Quantum, Neuromorphic) | 3 rounds |
| 14–15 (Optical, Bio-Compute) | 4 rounds |
| 16–17 (Dyson Sphere, Time-Loop) | 5 rounds |
| 18 (Multiverse) | 6 rounds |
| 19 (Simulated Universe) | 7 rounds |
| 20 (The Omega Prior) | 8 rounds |

Locked tiers show as dashed gold cards that say how many rounds they need.

**Other economy rules**
- Cost growth per unit owned rises with the tier: 1.15 + 0.012 × tier index (1.15 for the Toaster, about 1.38 for the Omega Prior).
- Tiers 4–7 cost twice as much as in v0.1, and tiers 8+ cost ×1.3 more for each step past tier 7.
- Equity from a round = floor((all-time tokens ÷ 1 billion) ^ 0.25), minus Equity already earned. This is slower than v0.1's cube root.
- Equity bonus = +60% × log10(1 + Equity earned ever), so each extra Equity helps less than the one before.
- Board Perk prices rise ×1.3 for every round raised, so Equity stays a real choice.
- Seed Money now starts at 500 tokens and grows ×20 per level (was 1,000 and ×100).

**Target pacing curve** (active play, about 2 prompts per second, raising a round when the next tier is investor-locked):

| Run | Rounds raised | Target length | Target furthest tier |
|---|---|---|---|
| 1 | 0 | 30–45 min | 7 |
| 2 | 1 | 30–45 min | 9 |
| 3 | 2 | 35–50 min | 11 |
| 4 | 3 | 40–55 min | 12–13 |
| 5 | 4 | 40–55 min | 14–15 |
| 6 | 5 | 30–50 min | 16–17 |
| 7 | 6 | 15–30 min | 18 |
| 8 | 7 | 15–25 min | 19 |
| 9 | 8 | 25–45 min | 20 (Omega) |

After the Omega, runs are about replaying faster and stacking Equity and perks.

**Simulated results** (headless autoplayer: prompts, buys the cheapest affordable upgrade or the best generator per token, catches events, buys the cheapest perks). Three runs of the "prestige when the next tier is gated" strategy at 2 prompts/s:

| Run | Length (3 seeds) | Furthest tier | Equity gained |
|---|---|---|---|
| 1 | 30.0 / 29.9 / 35.2 min | 7 | 1 |
| 2 | 32.9 / 41.4 / 37.3 min | 9 | 1–3 |
| 3 | 46.2 / 34.1 / 44.4 min | 11 | 8–9 |
| 4 | 44.2 / 58.5 / 48.9 min | 12–13 | 35–45 |
| 5 | 48.6 / 39.5 / 53.2 min | 15 | 172–241 |
| 6 | 29.2 / 44.2 / 49.4 min | 17 | 741–1069 |
| 7 | 28.1 / 17.5 / 21.9 min | 18 | |
| 8 | 13.9 / 14.8 / 16.8 min | 19 | |
| 9 | 44.4 / 27.8 / 33.1 min | 20, Omega 32.4 / 15.8 / 21.1 min into the run | |

The Omega Prior was first reached after about 4.6–5.5 hours of total play, on the 9th run (8 rounds raised).

A more cautious strategy (raise a round as soon as it would double your Equity) stretched things out: about one new tier per run, with the Omega first reached on run 14 after about 8.5 hours. A player who never clicks took about 69 min for the first round and reached the Omega after about 13 hours. A player who never raises a round stayed at tier 7 even after 6 hours (with 14 Equity waiting).

## Saves

v0.2 saves are marked version 2. A v0.1 save (loaded or imported) can't be carried over fairly because the economy changed, so it starts fresh. Your sound and buy-mode settings are kept, and a notice explains the reset. v0.2 saves load normally.

## Changelog

### v0.2
- **Fixed issue #1 (Context Window):** filling the context window by prompting kept re-showing "Context window full!", because the window drained slightly between clicks and each new click refilled it. The full notice now shows once per fill, and a full window holds at 100% for 3 seconds before it starts draining, so the full bonus is actually usable. The notice can appear again after the window drops below 75%.
- **Economy redesign:** investor gates tie tiers 8–20 to Funding Rounds, later tiers cost more and get more expensive per unit, Equity scales with the 4th root instead of the cube root, the Equity bonus has diminishing returns, Board Perks get pricier with each round, and Seed Money was toned down.
- **Endgame runaway fixed:** in v0.1, after several prestiges the last tiers arrived within minutes or seconds of a reset. Now the Omega first shows up after about 5 hours of total play, and late runs still take about 10–30 minutes to reach it.
- New goal line under the meters showing the next tier and gate.
- Funding tab text explains the new Equity formula, the next investor gate and perk price growth.
- v0.1 saves are reset with a notice (settings kept).

### v0.1
- First playable version.

## Files

- `index.html`: the whole game (HTML, CSS and JS in one file)
- `README.md`: this file
