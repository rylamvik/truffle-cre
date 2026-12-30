# truffle-cre 🐷

A commercial real estate truffle pig for **Grok, Claude, ChatGPT, or Gemini**. Tell it what you want to buy in 5 quick questions, and it auto-discovers your market's local commercial brokerages, sweeps public portals + brokerage sites for **verified Active** deals, and on repeat runs surfaces only **new listings and verified price cuts**. Ask for **Rent Check** and it learns local rents to flag which buildings are underrented.

## 30-second first run

Paste `SKILL.md` into **Grok, Claude, ChatGPT, or Gemini** (any chat or project with web access) followed by this prompt:

```text
Follow the truffle-cre skill above. Interview me for my buy box, then run my first sweep.
```

**Skill users (1-command install):**
```bash
git clone https://github.com/rylamvik/truffle-cre.git ~/.claude/skills/truffle-cre   # Claude Code (or ~/.agents/skills/truffle-cre for Codex / Grok Bot)
```
Then say: **"Let's find deals."**

## Real proof: Denver cold test (Dec 26, 2026)

Actual output from a real run on **Dec 26, 2026** (buy box: Denver metro, 25 mi, $500k–$2.5M, retail/industrial/flex, no office or heavy rehab). *Real listings as of that date—availability changes fast.*

- [1356 S Jason St, Denver, CO](https://www.loopnet.com/Listing/1356-S-Jason-St-Denver-CO/43429982/) — **$1,295,000** · 5,587 SF · Industrial/flex · Active on LoopNet.
  Freestanding on 9,525 SF lot, 4 drive-in doors, renovated 2016. *Catch:* three-phase power "to be verified", office + warehouse mix.
- [2192 W College Ave, Englewood, CO](https://www.loopnet.com/Listing/2192-W-College-Ave-Englewood-CO/43160071/) — **$1,449,000** · 6,740 SF · Flex/industrial · Active on LoopNet.
  Renovated 2025 on ~0.37 acres. *Catch:* owner-user sale, "Available in 30 Days."
- [2160 S Lipan St, Denver, CO](https://www.loopnet.com/Listing/2160-S-Lipan-St-Denver-CO/43158646/) — **$997,000** · 4,993 SF · Industrial warehouse · Active on LoopNet.
  Vacant with fenced paved yard, seller willing to finance. *Catch:* built 1959.
- [2139 W 44th Ave, Denver, CO](https://bigfrontiergroup.com/listing/metrolistco/1916922/Denver/2139-W-44th-Avenue/) — **$1,250,000** · 1,925 SF · Retail · 121 days online · Active on Big Frontier Group.
  Freestanding in Sunnyside with 3,000+ SF patio. *Catch:* converted garage pitched for infill redevelopment.
- [2521 Sheridan Blvd, Edgewater, CO](https://www.loopnet.com/Listing/2521-Sheridan-Blvd-Edgewater-CO/39958859/) — **$1,099,000** · 2,110 SF · Retail · Active on LoopNet.
  Across from Sloan's Lake. *Catch:* built 1927, 4 parking spaces, offered for lease or sale.

**Dropped:** 3818 S Broadway, Englewood ($725k—tagged Office/Retail on NavPoint, confirmed Office on LoopNet).  
**Couldn't verify:** 5195 S Santa Fe Dr, Littleton ($1.2M on NavPoint; LoopNet 404).

## Why it's better than portal alerts (v0.2)

- **Delta-only sweeps + verified price cuts (`seen.yaml`):** After each run, it logs every verified Active listing (or prints a compact state block in chat-only tools). Repeat sweeps show **only `NEW` listings and `PRICE CUT`s** (`$old → $new`, dollar drop) and skip unchanged noise. Say `"show all"` anytime for the full list.
- **Auto-discovered local brokerages (`sources.yaml`):** On first run, it finds and verifies 5–10 real regional commercial brokerages in your market and checks their live listing pages alongside Crexi and LoopNet every sweep. Say `"add <brokerage>"` or `"drop <brokerage>"` anytime.

## Rent Check (v0.3.1): which buildings are underrented?

No new onboarding questions. After your first deal sheet, it asks once:

> Want me to learn the rents in Denver? Most sale listings don't publish rents, so you'll mostly get rent ranges and a call list. Add the rents you learn with `add rent`, and I'll tell you which buildings are underrented. Takes a few minutes. 🐽

Say yes and it builds `rents.yaml` from real, sourced lease listings, brokerage flyers, and rent rolls in sale listings, grouped by sub-area (adjacent towns kept separate, premium pockets kept out of the ranges). It plays back the ranges, asks one question (*"You know these streets better than I do. Anything I should split, merge, or treat as a premium pocket?"*), then re-scores your deal sheet:

```
   Rents: below market (in-place $1.45 vs $1.80–$2.10) · range rests on asking rents
   Rents: Can't tell: no rent roll published
```

Plus a short call list (leasing signs, vacant storefronts, listing brokers) for the rents the web doesn't publish. It never contacts anyone.

Add a rent as **$/SF/mo**: `"add rent: <address>, $X NNN/gross, in-place/asking"`, or as a monthly total: `"add rent: <address>, $X/mo, <N> SF, NNN/gross, in-place/asking"`. A current in-place rent you add scores that building against the other comps, never against itself.

Tune it anytime: `"split <area> into <A> and <B>"` · `"merge <A> and <B>"` · `"<place> is premium"` · `"show comps"` or `"show comps for <sub-area>"` · `"refresh rents"` · `"rents off"` · `"rents on"`. Format: `rents.example.yaml`.

Every sweep checks the rent book's date and refreshes it automatically after 90 days, keeping your splits, merges, premium marks, added rents, and Rent Check settings. Chat-only tools print compact summary ranges plus your added rents and any changed comps.

## Run it every Monday

Make it a weekly habit instead of a one-off prompt:

- **Grok Bot:** Tell it *"Every Monday at 8am, run truffle-cre on my buy-box.yaml and send me only new listings and price cuts."*
- **ChatGPT Tasks:** Switch to Tasks and schedule *"Every Monday at 8am, run truffle-cre using my saved buy box and return only new listings and price cuts."*
- **Claude:** Add `SKILL.md` + your `buy-box.yaml` to a Claude Project (or Claude Code) and run `"Weekly truffle-cre sweep"` each Monday (or wire it to a scheduled task / cron).

## First run: the interview

No `buy-box.yaml` yet? It asks five quick questions, saves your buy box, maps your local brokerages, and starts hunting right away.

```
🐷 Hey, I'm truffle-cre. I dig up commercial properties that fit what you
   actually want, and I only show you ones that are really for sale.
   Five quick questions and I'll go hunting.

Where are we hunting?
> Denver metro, 25 miles

Nice. Big enough to find things, small enough to drive them.
What's the budget?
> $500k to $2.5M

Got it. What kind of buildings make you happy?
> Retail, industrial, flex

Good taste. What's a hard "hell no"?
> Office and heavy rehab

Noted. Those never make the list. How often should I go sniffing?
> Weekly

Here's your buy box: Denver metro within 25 mi, $500k–$2.5M, retail /
industrial / flex, no office or heavy rehab, weekly. Look right?
> Yep

Saved to buy-box.yaml. Mapping local brokerages and going sniffing now... 🐽
```

## Your buy box

`buy-box.example.yaml` shows the format. Edit `buy-box.yaml` anytime, or just tell the agent `"add Boulder"` or `"drop flex."`

```yaml
markets:
  - Denver, CO metro
radius_miles: 25
budget_min: 500000
budget_max: 2500000
property_types: [retail, industrial, flex]
exclude: [office, heavy rehab]
sweep: weekly
```

## The rules it plays by

- **Active only.** Search cards don't count—it opens each live listing page and checks status before anything makes the list.
- **Links or it didn't happen.** Every find has a clickable URL to the exact page it checked.
- **No invented facts or fake price cuts.** Missing fields show as "Not published," and price drops are only flagged against a prior verified price in `seen.yaml`.
- **Your hell-nos are law.** Exclusions get dropped first, with clear lines on office vs. incidental warehouse office and heavy rehab.

## Disclaimer

First-pass screening tool only. Listings change fast and can be wrong. Verify status, price, and details with the listing broker before acting. Not investment, legal, or appraisal advice.

## License

MIT
