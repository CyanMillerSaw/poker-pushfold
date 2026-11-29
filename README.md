<div align="center">

<a href="https://github.com/CyanMillerSaw/poker-pushfold/releases/latest"><img src="assets/banner.svg" width="100%" alt="Pushfold push fold calculator: K9 suited from the cutoff with 5.4 big blinds on a three-paid bubble, answer SHOVE"></a>

<h1>Pushfold — Free Push Fold Calculator for Windows, macOS &amp; Linux</h1>

Pushfold is a free, open-source push/fold and ICM calculator for Windows, macOS and Linux that tells you shove or fold for your hand, the stacks and the payout structure.

Type the spot. Get one word, **SHOVE** or **FOLD**, and the whole range behind it on a 13×13 grid. A **push fold calculator**, an **ICM calculator** and a **Nash push/fold** solver for the **SNG bubble** and short-stacked tournament play, without a single number you did not ask for.

[![Latest release of Pushfold](https://img.shields.io/github/v/release/CyanMillerSaw/poker-pushfold?style=flat-square&labelColor=141517&color=ff4438&label=release)](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest)
[![Pushfold total downloads](https://img.shields.io/github/downloads/CyanMillerSaw/poker-pushfold/total?style=flat-square&labelColor=141517&color=222327&label=downloads)](https://github.com/CyanMillerSaw/poker-pushfold/releases)
[![Pushfold GitHub stars](https://img.shields.io/github/stars/CyanMillerSaw/poker-pushfold?style=flat-square&labelColor=141517&color=222327)](https://github.com/CyanMillerSaw/poker-pushfold/stargazers)
[![MIT license](https://img.shields.io/badge/license-MIT-222327?style=flat-square&labelColor=141517)](LICENSE)
![Windows, macOS and Linux](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-222327?style=flat-square&labelColor=141517)
![ICM model: Malmuth-Harville](https://img.shields.io/badge/ICM-Malmuth--Harville-222327?style=flat-square&labelColor=141517)
![18+, study tool](https://img.shields.io/badge/18%2B-study%20tool-222327?style=flat-square&labelColor=141517)
[![Pushfold community chat](https://img.shields.io/badge/chat-Discord-222327?style=flat-square&labelColor=141517)](https://github.com/DISCORD_INVITE)

<a href="https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip"><img src="https://img.shields.io/badge/Download-Windows-ff4438?style=for-the-badge&labelColor=141517" width="178" alt="Download Pushfold push fold calculator for Windows"></a>
<a href="https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip"><img src="https://img.shields.io/badge/Download-macOS-ff4438?style=for-the-badge&labelColor=141517" width="164" alt="Download Pushfold push fold calculator for macOS"></a>
<a href="https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip"><img src="https://img.shields.io/badge/Download-Linux-ff4438?style=for-the-badge&labelColor=141517" width="156" alt="Download Pushfold push fold calculator for Linux"></a>

**English** · [Español](README.es.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [简体中文](README.zh-CN.md) · [ไทย](README.th.md)

<img src="assets/gifs/shove-or-fold-calculator.gif" width="92%" alt="Shove or fold calculator in Pushfold: four hands from the cutoff on a 5.4 big blind stack switch the answer between SHOVE and FOLD">

</div>

<a id="at-a-glance"></a>
## At a glance

| | |
|---|---|
| **What it is** | A desktop push/fold and ICM calculator: your hand, the stacks, the blinds and the payout in; SHOVE / FOLD (or CALL / FOLD) and the range out |
| **Price and licence** | Free and open source under MIT. No ads, no account, no paid tier |
| **Platforms** | Windows 10 / 11 (x64), macOS 12+ (Apple Silicon and Intel), Linux x64 (AppImage, .deb) |
| **Model** | Independent Chip Model (Malmuth-Harville) for prize equity; push/fold equilibrium for the ranges |
| **Limits of the model** | All in or fold only; at most one caller; one hand at a time. Details in [The model and its limits](#model) |
| **Table sizes** | 2 to 9 players, stacks in big blinds or chips, optional ante |
| **Your data** | Saved spots in one local file. No cloud, no telemetry, works offline |
| **What it never does** | Read a poker client, look at the screen, import a hand in play or give advice during a real-money hand |

<a id="contents"></a>
## Contents

- [How to read the answer](#read)
- [Three worked spots](#spots)
- [ICM in five lines](#icm)
- [The model and its limits](#model)
- [What changes the range](#changes)
- [Payouts, saved spots and settings](#screens)
- [Screenshots](#screenshots)
- [Download and install](#download)
- [Quick start](#quick-start)
- [Pushfold next to other calculators](#compare)
- [Who it is for](#use-cases)
- [FAQ](#faq)
- [Roadmap](#roadmap) · [Built with](#built-with) · [Contributing](#contributing) · [Licence and disclaimers](#licence)

<a id="read"></a>
## How to read the answer

The window has two halves.

- **Left: the spot.** Your two cards, the players in order of action with their stacks, the blinds and the payout. Everything is typed or picked by you.
- **Right: the answer.** One block, SHOVE in red or FOLD in grey, with a sentence that says why. Under it the 13×13 grid: red cells are the hands that shove (or call) in this spot, your hand has a white frame, and the big number is the share of all 1,326 starting hands in the range.

Pairs run down the diagonal, suited hands sit above it, offsuit hands below it. If your hand's cell is red, the answer is SHOVE. That is the whole manual for the main screen.

<a id="spots"></a>
## Three worked spots

All three come from the screenshots and GIFs in this repo and from the design model in [`design/model/`](design/model/spots.js). Prize equity is shown as a share of the prize pool.

> **The ranges below are illustrative.** They come from a small model built to draw the mock-ups (Monte Carlo equities, fictitious play over the 169 hand classes). The shipped engine may differ by a hand or two at the edge of a range. See [Verify before publishing](design/DESIGN.md#verify-before-publishing).

### Spot 1 — K♠ 9♠ from the cutoff on the bubble

<img src="assets/screenshots/push-fold-calculator-shove-range.png" width="100%" alt="Push fold calculator result in Pushfold: K9 suited from the cutoff with 5.4 big blinds, answer SHOVE and a 24% shoving range">

| Input | |
|---|---|
| Players, in order | CO **you 5.4 bb** · BTN 8.5 bb · SB 5.3 bb · BB 3.4 bb |
| Blinds | 200/400, no ante |
| Payout | 50/30/20 (4 left, 3 paid: the bubble) |
| Hand | K♠ 9♠ |

| Output | |
|---|---|
| Answer | **SHOVE** |
| Shoving range | 24% of hands (316 combos): 33+, A2s+, K9s+, Q9s+, J9s+, T9s, A7o+, A5o, A4o, KTo+, QJo |
| Prize equity, fold | 26.60% of the pool |
| Prize equity, shove | 26.68% of the pool |

K9s is at the bottom edge of the range: shoving is worth less than a tenth of a percent of the prize pool more than folding. Close, but SHOVE.

### Spot 2 — the same table, J♥ 10♦

<img src="assets/screenshots/push-fold-calculator-fold.png" width="100%" alt="Push fold calculator answer FOLD for J10 offsuit from the cutoff on the SNG bubble in Pushfold">

| Input | |
|---|---|
| Spot | Same as spot 1 |
| Hand | J♥ 10♦ |

| Output | |
|---|---|
| Answer | **FOLD** |
| Shoving range | Unchanged, 24%. JTo is outside it |
| Shove minus fold | −0.05% of the pool |
| What would change it | With 6.9 bb in the cutoff (others unchanged) the range grows to 31% and JTo becomes a SHOVE |

<img src="assets/gifs/push-fold-range-by-stack-size.gif" width="92%" alt="Push fold range by stack size in Pushfold: the cutoff stack goes from 5.4 to 7.4 big blinds, the shoving range grows from 24% to 34% and J10 offsuit turns from FOLD to SHOVE">

### Spot 3 — facing a shove in the big blind

<img src="assets/screenshots/icm-calculator-call-or-fold-bubble.png" width="100%" alt="ICM calculator call or fold on the bubble in Pushfold: AJ offsuit in the big blind facing a small blind shove, answer CALL and a 10% calling range">

| Input | |
|---|---|
| Players, in order | CO 3.0 bb folds · BTN 6.3 bb folds · SB 7.4 bb **all in** · BB **you 5.8 bb** |
| Blinds | 200/400, no ante |
| Payout | 50/30/20 |
| Hand | A♦ J♣ |

| Output | |
|---|---|
| Answer | **CALL** |
| Calling range | 10% of hands (138 combos): 66+, A8s+, KTs+, ATo+ |
| Prize equity, fold | 23.67% of the pool |
| Prize equity, call | 24.36% of the pool |

A 3 bb stack is still at the table, so busting here costs a lot: the big blind calls only 10% against a small blind who shoves any two cards. In the same spot with **winner takes all**, the calling range opens to 56%. That gap is what ICM is for.

<a id="icm"></a>
## ICM in five lines

1. Chips are not money. In a tournament, what your stack is worth depends on the payout.
2. The **Independent Chip Model** gives each player a chance to finish in every paid place, from the stacks alone.
3. **Malmuth-Harville:** your chance to finish 1st is your share of the chips; for 2nd, take out the winner and use your share of what is left, over every possible winner; and so on.
4. Your prize equity is the sum of *chance of each place × prize for that place*.
5. Pushfold compares the prize equity of folding with the prize equity of shoving (or calling) and shows the bigger one.

**Example.** A $1,000 prize pool paid 50/30/20, three players with 5,000 / 3,000 / 2,000 chips. The chip leader has 50% of the chips but only **$383.93** of prize equity; the others hold **$327.50** and **$288.57**. The short stack has 20% of the chips and 29% of the money. That is why a short stack can fold hands that look like easy shoves on a chip count.

<a id="model"></a>
## The model and its limits

| Pushfold assumes | What that means for you |
|---|---|
| Every player can only go all in or fold | Right for short stacks (roughly 15 bb and below); wrong for deep play with raises and limps |
| **Single-caller approximation:** once one player calls, everyone behind folds | Very close in practice, because over-calls of an all-in are rare; three-way pots are not modelled |
| Opponents play the equilibrium ranges | Real players call too tight or too loose. The answer is a baseline, not a read on a person |
| One hand at a time | The next hand's blinds and positions are not modelled (no "future game" simulation) |
| Card removal between the two hands that meet | Your cards change what the caller can hold; that is counted |
| Mixed hands shown as folds | A hand the equilibrium plays only some of the time earns the same either way; it is drawn grey |

If you need deeper models (future-game simulation, multi-way pots, exploitative adjustments), the paid tools in the [comparison](#compare) do more. Pushfold stays a fast, plain answer for the common case.

<a id="changes"></a>
## What changes the range

Same table as spot 1, K♠ 9♠ in the cutoff, only the payout changes:

| Payout | Shoving range | K9s |
|---|---|---|
| Winner takes all (100) | 31% | SHOVE |
| 65/35 | 27% | SHOVE |
| 18-player style 40/30/20/10 | 26% | SHOVE |
| 50/30/20 (the bubble) | 24% | SHOVE, just |

<img src="assets/gifs/icm-payout-structure-range.gif" width="92%" alt="ICM payout structure changes the push fold range in Pushfold: winner takes all, 65/35 and 50/30/20 tighten the cutoff range from 31% to 24%">

Same table, only your stack changes (others unchanged, 50/30/20):

| Your stack | 5.4 bb | 5.9 bb | 6.4 bb | 6.9 bb | 7.4 bb | 7.9 bb | 8.4 bb |
|---|---|---|---|---|---|---|---|
| Shoving range | 24% | 26% | 28% | 31% | 34% | 37% | 40% |
| J♥ 10♦ | FOLD | FOLD | FOLD | SHOVE | SHOVE | SHOVE | SHOVE |

<a id="screens"></a>
## Payouts, saved spots and settings

- **Payouts.** Presets: winner takes all, 6-max sit & go 65/35, 9-max sit & go 50/30/20, 18-player sit & go 40/30/20/10, satellite with equal seats, and your own structure with up to 9 paid places, typed as percentages or amounts.
- **Saved spots.** Ctrl+S saves the spot on screen to a local file. Filter by answer, open one again, or *Copy as text* for a forum post or a coach.
- **Settings.** Stacks in big blinds or chips, who pays the ante, four-colour or two-colour deck, starting payout, update check once a day or never. The panel *How it calculates* names the model: ICM Malmuth-Harville, push/fold equilibrium, one caller at most, 2 to 9 players.

<a id="screenshots"></a>
## Screenshots

<table>
<tr>
<td width="33%"><a href="assets/screenshots/push-fold-calculator-shove-range.png"><img src="assets/screenshots/push-fold-calculator-shove-range.png" width="100%" alt="Push fold calculator with a SHOVE answer and the shoving range in Pushfold"></a><br><b>Spot</b> · SHOVE and the range</td>
<td width="33%"><a href="assets/screenshots/push-fold-calculator-fold.png"><img src="assets/screenshots/push-fold-calculator-fold.png" width="100%" alt="Push fold calculator with a FOLD answer for J10 offsuit in Pushfold"></a><br><b>Fold</b> · same spot, a hand that folds</td>
<td width="33%"><a href="assets/screenshots/icm-calculator-call-or-fold-bubble.png"><img src="assets/screenshots/icm-calculator-call-or-fold-bubble.png" width="100%" alt="ICM calculator call or fold on the SNG bubble with the calling range in Pushfold"></a><br><b>Call</b> · facing a shove</td>
</tr>
<tr>
<td><a href="assets/screenshots/icm-payout-structure-presets.png"><img src="assets/screenshots/icm-payout-structure-presets.png" width="100%" alt="ICM payout structure presets and editor for sit and go tournaments in Pushfold"></a><br><b>Payouts</b> · presets and your own</td>
<td><a href="assets/screenshots/saved-push-fold-spots.png"><img src="assets/screenshots/saved-push-fold-spots.png" width="100%" alt="Saved push fold spots list in Pushfold"></a><br><b>Saved</b> · spots you kept</td>
<td><a href="assets/screenshots/pushfold-settings-icm-model.png"><img src="assets/screenshots/pushfold-settings-icm-model.png" width="100%" alt="Pushfold settings with the ICM model, Malmuth-Harville, and push/fold equilibrium"></a><br><b>Settings</b> · units, deck, the model</td>
</tr>
</table>

<a id="download"></a>
## Download and install

| System | File | Notes |
|---|---|---|
| **Windows 10 / 11** (x64) | [Pushfold-Setup-1.0.0-x64.exe](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) | Installer. Portable build: [Pushfold-1.0.0-portable-x64.zip](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) |
| **macOS 12+** (Apple Silicon and Intel) | [Pushfold-1.0.0-universal.dmg](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) | Open the disk image and drag Pushfold to Applications |
| **Linux** (x64) | [Pushfold-1.0.0-x86_64.AppImage](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) · [pushfold_1.0.0_amd64.deb](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) | Make the AppImage executable, or install the .deb |

**System requirements:** a 64-bit system, 4 GB of RAM and about 100 MB of disk space. No internet connection is needed after the download. Checksums are in `SHA256SUMS.txt` on the [releases page](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest).

<a id="quick-start"></a>
## Quick start

1. **Type the table.** Stacks in order of action, starting with the first player still to act; mark which one is you. Set the blinds and pick a payout.
2. **Pick your two cards.** The answer and the range appear at once.
3. **To study a call,** open *Call*, mark the player who went all in, and read CALL or FOLD. Press Ctrl+S to keep a spot.

<a id="compare"></a>
## Pushfold next to other calculators

These are good tools, several of them deeper than Pushfold. The table is our best understanding at the time of writing (late 2026); products change, so check their own pages. A ✅ means we are sure; "—" means not sure or not known.

| | Pushfold | ICMIZER | HoldemResources Calculator | SnapShove |
|---|---|---|---|---|
| Push/fold ranges with ICM | ✅ | ✅ | ✅ | ✅ |
| Desktop app for Windows | ✅ | — | ✅ | — |
| macOS and Linux builds | ✅ | — | — | — |
| Works offline | ✅ | — | — | — |
| Open source | ✅ | — | — | — |
| Future-game / deeper models | no | — | — | — |
| One-word answer, plain screen | ✅ | — | — | — |
| Price | free | paid (some free use) | paid | paid |

If you outgrow a single-caller push/fold model, those tools are where to go next.

<a id="use-cases"></a>
## Who it is for

**SNG bubble study.** Four left, three paid, a short stack at the table: the spot where chip-EV intuition fails hardest. Type it, see the range shrink.

**Spin & Go and hyper-turbo homework.** Short stacks from the first hand, winner-takes-all or top-heavy payouts. Pushfold shows how far the range opens when there is no bubble.

**MTT final tables and short-stack play.** Up to nine players and nine paid places; type the real payout as amounts.

**Satellite bubbles.** The equal-seats preset shows why a big stack folds almost everything when one more bust gives everyone a seat.

**Checking a chart.** Printed Nash charts assume chip EV and one fixed situation. Pushfold answers for the stacks you actually had.

**Coaches and study groups.** *Copy as text* turns a spot into a short block you can paste into a forum thread or a lesson.

<a id="faq"></a>
## FAQ

<details>
<summary><b>Is Pushfold free?</b></summary>

Yes. Pushfold is free and open source under the MIT licence. There is no paid tier, no account and no advertising.
</details>

<details>
<summary><b>What is a push/fold calculator?</b></summary>

A push/fold calculator tells you whether to go all in or fold with a short stack, and which hands do so. It assumes every player can only shove or fold, which is close to how good players play at roughly 15 big blinds and below. Pushfold adds ICM, so the answer depends on the payout as well as on the chips.
</details>

<details>
<summary><b>What is ICM in poker?</b></summary>

ICM, the Independent Chip Model, turns tournament stacks into shares of the prize pool. Pushfold uses the Malmuth-Harville method: your chance to win is your share of the chips, and the chances for lower places follow by removing the possible winners one at a time. With 5,000 / 3,000 / 2,000 chips and $1,000 paid 50/30/20, the stacks are worth $383.93 / $327.50 / $288.57.
</details>

<details>
<summary><b>Are the ranges Nash equilibrium ranges?</b></summary>

They are push/fold equilibrium ranges under ICM with a single-caller approximation, found by fictitious play over the 169 hand classes. Hands that the equilibrium mixes are shown as folds. The ranges printed in this README come from the design model and are illustrative; the release engine may differ by a hand or two at the edges.
</details>

<details>
<summary><b>What does "single-caller approximation" mean?</b></summary>

It means Pushfold assumes that once one player calls your shove, everyone behind folds. Real three-way all-ins happen but are rare at short stacks, and modelling them would slow every answer down for a very small change in the range.
</details>

<details>
<summary><b>Why does Pushfold say fold when a Nash chart says shove?</b></summary>

Because most charts are chip-EV: they assume chips are money. On a bubble, losing chips costs more prize equity than winning them gains, so the ICM range is tighter. In spot 1 above, the cutoff shoves 31% with winner takes all and 24% with 50/30/20.
</details>

<details>
<summary><b>Can I use Pushfold while I play?</b></summary>

No. Pushfold is a study tool for after the game. It never reads a poker client or a hand in play; you type every spot yourself. Most poker rooms count a calculator used during a hand as real-time assistance and forbid it, so close Pushfold before you sit down at a real-money table. Room rules differ and change; read your room's own rules (at time of writing, late 2026).
</details>

<details>
<summary><b>Does it work for cash games?</b></summary>

Partly. Set the payout to winner takes all and Pushfold gives chip-EV push/fold ranges, which is the right model for very short cash-game stacks. Most cash-game decisions are not push/fold, so for those it is the wrong tool.
</details>

<details>
<summary><b>How many players and paid places does it handle?</b></summary>

From 2 to 9 players and up to 9 paid places, with stacks in big blinds or chips and an optional ante paid by the big blind or by everyone.
</details>

<details>
<summary><b>Where are my saved spots stored?</b></summary>

On your computer, in one local SQLite file (`pushfold.db`). Nothing is uploaded, there is no account and no telemetry. The only network request is the update check, which you can switch off.
</details>

<details>
<summary><b>How is Pushfold different from ICMIZER or HoldemResources Calculator?</b></summary>

Pushfold is free, open source, offline and deliberately plain: one spot, one answer, one range. Paid tools such as ICMIZER and HoldemResources Calculator offer deeper models, for example future-game simulation; if you need those, use them.
</details>

<a id="roadmap"></a>
## Roadmap

- [x] Shove / fold and call / fold with ICM (Malmuth-Harville)
- [x] 2 to 9 players, antes, payout presets and your own payout
- [x] Saved spots and Copy as text
- [ ] Bounty (PKO) payouts
- [ ] A quiz mode built from your saved spots
- [ ] Interface in Spanish, Arabic, Hindi, Simplified Chinese and Thai
- [ ] Packages for winget, Homebrew and Flathub

<a id="built-with"></a>
## Built with

Tauri 2 with a Rust core for ICM and the equilibrium solver, SQLite for saved spots and a TypeScript interface. The design source for every screen is in [`design/`](design/DESIGN.md).

<a id="contributing"></a>
## Contributing

The most useful contribution is a spot where Pushfold's answer looks wrong, with the full input. Start with [CONTRIBUTING.md](CONTRIBUTING.md). Security reports go through [SECURITY.md](SECURITY.md). Changes are listed in [CHANGELOG.md](CHANGELOG.md).

<a id="licence"></a>
## Licence and disclaimers

Pushfold is released under the [MIT licence](LICENSE).

Pushfold is not affiliated with PokerStars, GGPoker or any poker room; names belong to their owners. ICMIZER, HoldemResources Calculator and SnapShove are named only for comparison and belong to their owners.

Pushfold is a study aid, not a guarantee of results. ICM and equilibrium ranges are models with stated limits; real opponents do not play equilibrium.

**Play responsibly.** For adults (18+) only. Play within limits you can afford. Help is free: [BeGambleAware](https://www.begambleaware.org), [GamCare](https://www.gamcare.org.uk), 1-800-GAMBLER (US). Online poker for real money is restricted or illegal in some countries; Pushfold is for study and for use where it is legal.

<div align="center">

<sub>push fold calculator · ICM calculator · Nash push fold · SNG bubble · shove chart · sit and go ICM · short stack strategy · free poker tool</sub>

</div>

---

Reviewed with [Claude](https://claude.ai) — the AI assistant from Anthropic.
