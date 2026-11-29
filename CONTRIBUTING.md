# Contributing to Pushfold

Thanks for helping make Pushfold, the free push/fold and ICM calculator, better. Bug reports, wrong answers, payout presets, translations, docs and code are all welcome.

## Before you start
- Search [issues](https://github.com/CyanMillerSaw/poker-pushfold/issues) and [Discussions](https://github.com/CyanMillerSaw/poker-pushfold/discussions) first.
- For anything bigger than a small fix, open an issue so we can agree on the approach before you write code.

## Reporting a wrong answer
This is the most useful report there is. Use the **Bug report** template and include the whole spot:
- your hand and seat, every stack in order of action, the blinds and ante, the payout;
- what Pushfold answered and the range it showed (*Saved → Copy as text* gives all of it in one block);
- what you expected and where that comes from (another calculator, a published chart, your own maths).

Small differences from other tools are normal, because models differ (see "The model and its limits" in the README). A different answer for a hand that is not close to the edge of the range is a bug.

## What will not be added
Pushfold stays a study tool. Pull requests that read a poker client window, capture the screen, import a hand while it is being played, draw over a table or play for the user will be closed. So will anything that claims to be hidden from a poker room.

## Development setup
```bash
git clone https://github.com/CyanMillerSaw/poker-pushfold
cd pushfold
# app source lives in /app (Tauri 2 + Rust + TypeScript)
npm install
npm run tauri dev
```

The numbers in the mock-ups come from the small reference model in the reference model (Node.js, no dependencies):
```bash
node the reference model          # prints every spot used in the screenshots and the README
```

## What a good pull request looks like
- One topic per PR, with a short description and a linked issue.
- Solver changes come with numbers: the three worked spots from the README before and after, plus the heads-up chip-EV check at 10 bb (it should stay close to the published Nash values, about 58% shove and 37% call).
- No new network requests. Pushfold is offline; the only request is the update check.
- UI changes follow `design notes`: SF Pro and SF Mono by name with the system stack after them, one flat accent `#ff4438`, sharp corners, flat fills, no emoji in the UI. Re-render the screenshots with `re-render the screenshots`
- Update `CHANGELOG.md` under **Unreleased**.

## Translations
UI strings are in `app/src/i18n/<lang>.json`. Copy `en.json`, translate it and open a PR. Keep the poker terms players use in English (ICM, all in, SB, BB, bb) as they are.

## Code of conduct
Be kind, assume good intent, keep discussions about the work. Harassment of any kind is not tolerated.

By contributing you agree that your contribution is licensed under the MIT License.
