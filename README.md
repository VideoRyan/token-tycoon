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
- **Infrastructure** (right side): buy generators. Use **×1 / ×10 / ×100 / Max** to buy in bulk. New tiers are revealed as you earn more; the next one shows as "???".
- **Upgrades** (middle): boost a generator tier at ownership milestones (1/10/25/50/100), strengthen prompts, make prompts scale with your tokens/second, cut costs, create synergies, and more. Hover an upgrade to see what it does and what it requires.
- **Hype**: prompting fills the Hype meter (+0.5% production per point). At 100 you can **Go Viral** for ×7 production for 30s.
- **Context Window**: fills while you keep prompting and drains when you stop. A full window gives +25% production (up to +100% with upgrades).
- **Random events**: floating icons appear now and then. Click them for a Viral Demo frenzy, a Benchmark Leak, a hallucinated bonus, grant money or an angel investor. Red ones (GPU Shortage, Cloud Outage) are bad news, so you can just let them float away.
- **Funding Rounds (prestige)**: once you've earned 1 billion tokens all-time you can raise a round. This resets tokens, generators and upgrades in exchange for **Equity**. Each Equity ever earned gives +2% global production forever, and Equity buys Board Perks such as Seed Money, a Golden Parachute and an Auto-Prompter Intern.
- **Offline progress**: your infrastructure keeps working while you're away, at 50% efficiency (upgradable) for up to 8 hours.
- **Settings (⚙️)**: sound toggle, save now, export/import save as text, hard reset. Autosaves every 10 seconds and when you leave the page.

Achievements each give +1% global production. The news ticker scrolls satirical headlines that change as your empire grows.

Works on phones and tablets with a touch-friendly tab layout.

## Files

- `index.html`: the whole game (HTML, CSS and JS in one file)
- `README.md`: this file
- `LICENSE`: MIT License

## License

MIT — see the [LICENSE](LICENSE) file.
