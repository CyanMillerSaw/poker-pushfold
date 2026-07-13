# Security policy

## Supported versions
Only the latest release of Pushfold receives security fixes. The app checks for updates once a day; you can turn this off in Settings.

## Reporting a vulnerability
Please **do not** open a public issue. Report privately through
[GitHub Security Advisories](https://github.com/CyanMillerSaw/poker-pushfold/security/advisories/new).
Include the version, the operating system and the steps to reproduce.
We aim to reply within 72 hours and to ship a fix for confirmed issues within 14 days.

## Scope
Pushfold is a small offline calculator, so the list is short:
- The updater: anything that could install an unsigned or tampered build.
- The saved-spots file (`pushfold.db`, SQLite): a crafted file that crashes the app or runs code when it is opened.
- Payout, blind and stack fields: input that crashes the solver or makes it run without end.

## What Pushfold does not do
It has no account system and sends no telemetry. It does not read the screen, other windows, a poker client or hand-history files. The only network request is the update check.
