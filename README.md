# KALCHAKRA: The Fractured Timeline

![KALCHAKRA key art](assets/kalchakra-banner.webp)

> As Arin, shift one Himalayan temple between **1024, 2087 and 3087** — plant a seed in the past, climb the tree it grows in the present, and recover three Temporal Cores before reality collapses.

## ▶ Play now

**[Play KALCHAKRA in your browser](https://kalchakra-fractured-timeline.caringessay1024.chatgpt.site/)**

No sign-in, no install, no payment. Works on phone and desktop.

## About the game

KALCHAKRA is a third-person 3D time-shifting adventure set in one Himalayan temple that exists in three eras at once. What you change in the past reshapes the present and the future:

- **1024 — The Past:** an ancient stone temple. Plant the seed.
- **2087 — The Present:** the seed has grown into a giant tree through the temple. Climb it.
- **3087 — The Future:** a neon-lit temple of rings and portals, powered by what you did centuries earlier.

Recover all **three Temporal Cores** to stop reality from collapsing.

## How to play

### Guided Mode (recommended first run)
One golden button walks you through the whole first objective, step by step:

`AAGE CHALO → WHEEL GHUMAO → SEED LAGAO → PED BADA KARO → PED PAR CHALO → CORE LO`

Arin moves on his own — you just tap the golden button and watch the timeline bend.

### Free play
- **Move:** on-screen joystick (phone) / WASD (desktop)
- **Look:** drag on screen
- **Shift timeline:** timeline buttons / number keys
- **Interact:** context button when it appears

## Features

- 🌳 **Cause-and-effect time travel** — actions in 1024 visibly change 2087 and 3087
- 🏯 **One temple, three eras** — ancient, present-day and far-future versions of the same place
- 💎 **Three Temporal Cores** to recover, with save/continue support
- 📱 **Phone-first design** — big touch targets, one-button Guided Mode, Hindi-English flavour text
- 🎵 **In-browser audio** with a visible sound on/off state
- 🔁 **Replayable rounds** — clear objective, quick restart

## Built for the Astra 6.3 Game Builders Challenge

KALCHAKRA was created for the **OpenAI India Astra 6.3 Game Builders Challenge** (December 2026), where the game had to be newly created in ChatGPT and publicly playable without sign-in.

- **Registration:** confirmed
- **Final submission:** 31 December 2026 — *"Game submitted! You're all set."*
- **One-line pitch:** As Arin, shift one Himalayan temple between 1024, 2087 and 3087 — plant a seed in the past, climb the tree it grows in the present, and recover three Temporal Cores before reality collapses.

## Design journey

The game went through several build passes in a few days:

1. **Vertical slice** — playable core loop: shift timelines, plant seed, recover cores
2. **QA pass** — objective clarity, HUD, save/continue restore
3. **"Beyond Time" expansion** — more objectives, endings and challenge beacons
4. **Graphics passes** — cinematic lighting, then a cute chibi-inspired redesign from reference images
5. **Guided Mode** — after playtesting showed the controls confused first-time players, the game was simplified to one obvious golden button, a stable camera and a visible step-by-step path

The biggest lesson: a first-time player's first minute on their phone is the real acceptance test — not the feature list.

## Tech

- Built and published with **ChatGPT (GPT-6.3 Astra)** as required by the challenge rules
- Runs entirely in the browser as a hosted web game
- No external assets — everything was generated inside the challenge tool

## Author

**Abhinav Kumar** — web/e-commerce developer and creator.
Instagram: [@_abhinavyaduvanshii](https://www.instagram.com/_abhinavyaduvanshii)

---

*KALCHAKRA — samay ko badlo, kahani ko jeeto.* ⏳

## Architecture

```mermaid
flowchart LR
    Player[Player - phone or desktop] --> Browser[Browser game]
    Browser --> Guided[Guided Mode - one golden button]
    Browser --> Free[Free play - joystick / WASD]
    Guided --> Eras{Timeline shift}
    Free --> Eras
    Eras --> Past[1024 - plant the seed]
    Eras --> Present[2087 - climb the tree]
    Eras --> Future[3087 - power the portals]
    Past --> Cores[Recover 3 Temporal Cores]
    Present --> Cores
    Future --> Cores
```

## Quick start for contributors

This repository contains documentation, design notes and community files. The playable game is hosted — there is nothing to install to play:

1. Open the [live game](https://kalchakra-fractured-timeline.caringessay1024.chatgpt.site/).
2. Tap **PLAY**, choose **Guided Mode** for your first run.
3. To contribute docs: fork this repo, edit, and open a pull request.

## Roadmap

- [ ] Collect 10 structured phone playtests and publish findings
- [ ] Hindi (Devanagari) how-to-play guide
- [ ] Accessibility pass: text size, contrast, colour-blind safe indicators
- [ ] Player screenshot gallery (real sessions, with permission)
- [ ] Explore a self-hosted open-source rebuild after the challenge

## FAQ

**Is it free?** Yes — no sign-in, install or payment.
**Does it work on my phone?** Yes, it is designed phone-first; Guided Mode needs one button.
**I don't understand what to do.** Start Guided Mode and follow the golden button — Arin moves on his own.
**No sound?** Tap the sound toggle in-game; some phones need a first tap before audio can play.
**Can I contribute?** Yes — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Troubleshooting

| Problem | Fix |
|---|---|
| Game loads slowly | Wait a few seconds on first load; try Wi-Fi for the first visit |
| Controls confusing | Restart in Guided Mode |
| No audio | Check the in-game sound toggle and phone silent switch |
| Progress lost | Use Continue on the menu; progress is saved in your browser |

## Contributing & community

See [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), [SECURITY.md](SECURITY.md) and [CHANGELOG.md](CHANGELOG.md). Growth and launch notes live in [docs/GROWTH_AND_LAUNCH.md](docs/GROWTH_AND_LAUNCH.md).

If KALCHAKRA made you smile, a ⭐ on this repo helps other players find it — and a playtest comment helps even more.
