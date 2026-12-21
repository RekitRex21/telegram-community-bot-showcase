# Custom Telegram Community Bots

A working community bot, built for a real private group and now available as a custom build for other communities. This page shows what it does. The source code stays private — you get a bot themed and configured for your group, not a copy-paste template.

**Try the live demo:** [Demo group on Telegram](https://t.me/+FzueRlMPhSJjYjIx)

## Example output

![Pricing example](images/pricing.svg)

![Games example](images/games.svg)

![Owner tools example](images/owner-tools.svg)

## What the bot does

### Community and engagement
- Themed ranks and a leaderboard that reward active members
- Meetup RSVPs with reminders
- A 10-game arcade (dice, slots, trivia-style games and more), playable in the group or inline in any chat
- A jukebox: song requests with search links, a request queue, now-playing posts with props buttons, and a DJ claim/pass rotation for music nights (the bot runs the queue; the DJ plays the links)
- Conversation starters, truth-or-dare, would-you-rather, quotes and birthday shout-outs
- Nightly activity digest and a weekly champion

### Admin tools
- Analytics for admins and group owners: message counts, active vs quiet members, 14-day activity trend, member flow (joined / left / removed / net), peak hour, top posters and commands
- Anti-spam controls and repeat-offense tracking
- Announcement and rules commands

### Security — the part most bots don't have
- **Scam watchlist:** known scam accounts are blocklisted by permanent numeric ID. If one joins or posts, it is removed automatically.
- **Join screening:** every new member is checked for risk signals — brand-new account, ID close to a known scammer's, display name that doesn't match the username, no profile photo, fake-looking name patterns, emoji-only names. Admins get an alert with a structured 0-100 risk score (high = act now, medium = watch, low = note); a human decides. Nobody is auto-banned on a flag or score alone.
- **Member checker:** admins can vet any account privately before trusting it, with account-age estimate, duplicate profile-photo detection, stolen-photo reverse-image steps, and a clear list of which signals fired and which were clean. No face recognition. Every check is logged.
- **DM safety logger (optional add-on):** with the account owner's permission, a separate private bot watches incoming direct messages for classic scam markers — upfront-payment and gift-card talk, payment-app names, login-code requests, risky file types — and alerts only the owner. It never replies, never marks messages read, and the other person sees nothing. Logs are reviewed and purged on a regular cycle; only flagged material is kept.

## Case study: a scam ring, caught and documented

In December 2026 this system was used to investigate a coordinated set of scam accounts targeting a private community:

- Deposit-scam scripts were documented message by message (explicit photo in the first minute, a price quote, an instant price drop, then a demand for half payment upfront through a payment app or gift card only).
- Cross-account links were established: one account vouched another into the group, and when the first was exposed, a second account messaged to ask for the exposure to be made to "vanish" — then admitted it builds accounts to sell them.
- **9 accounts were blocklisted by permanent ID**, the two inside the group were removed with their messages preserved as evidence, and a warning announcement was posted for members.
- The findings were turned into a shareable investigation report and a 7-page scam-protection guide covering privacy lockdown settings, the script markers to recognize, and the next-wave tactics to watch for (fake support accounts, admin cloning, login-phishing links, malicious files).
- The lessons were then built into the bot itself: the join screening and member checker above came directly out of this case.

No member was scammed. That is the point of the system: spot the pattern early, document it, and make the group a hard target.

## About the builder

I build tools for communities I actually run, then harden them against what really happens in them. Earlier this year I proposed and iterated a configurable auto-update system for [OpenClaw](https://github.com/openclaw/openclaw/pull/23025) — CLI flags, config, background checks, tests. The maintainers shipped their own core implementation of the feature and closed my PR as superseded, with thanks for pushing auto-update forward. That is the same approach behind this bot: spot the real problem, build the fix, iterate on feedback until it ships.

## Pricing

- **Basic: $95** — themed bot, ranks, games, rules and welcomes
- **Standard: $200** — Basic plus meetups, music jukebox and owner analytics
- **Premium: $250** — Standard plus scam protection, join screening and member checks
- **Hosting and support: $25/month**
- Half up front to start, half when your bot is live
- Payment by Cash App: https://cash.app/$RekitRex

## Get started

Join the [demo group](https://t.me/+FzueRlMPhSJjYjIx), try the games and commands, and message the admin there to talk about a build for your community.

---

*Built and maintained as a hosted service. Your group's data stays in your group; scam-watch and checker logs are private to your admins.*

## DinoScan Guard — security scanning bot

A separate bot built on [DinoScan](https://github.com/RekitRex21/Dino_Scan), the open-source scanner for AI agent skills and MCP configs. [DinoScan Guard](https://t.me/DinoScanGuardBot) checks public GitHub repos and files for prompt injection, credential theft, malicious install hooks, and data exfiltration, with line-by-line findings. Static scan only, nothing submitted is executed, and a clean result means no known threats found, not a guarantee of safety.

Free: 10 public GitHub scans a day in DM and 3 file scans a month, plus a free `/sample` demo scan. Group Admin Pro is 1,500 Telegram Stars/month per group; Builder is 3,000 Stars/month with batch repo scanning and 1 included Group Pro seat.
