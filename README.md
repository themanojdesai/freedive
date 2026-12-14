# Freedive

**Talk to your computer and watch it work. Fully local, fully open.**

> **Not affiliated with OpenAI.** This is an independent, community open-source project inspired by the
> public demo of OpenAI's Skydive (livestream "Use your computer at the speed of thought", December 2026).
> "Skydive" is used here only to describe what this project aims to be an open alternative to.

**Status: planning.** This repo holds the plan only; no code yet. Star or watch it to follow along.

## What it is
The fully local edition of the [OpenSkydive](https://github.com/themanojdesai/openskydive) idea: talk to your
computer and watch it work, with **open-weight models running on your own machine**. No cloud, no account, your
screen and voice never leave the device.

## Planned features
- Local speech-to-text and text-to-speech
- Local vision-language model for screen understanding and grounding
- Accessibility-tree actions for speed, so the local model has less to do
- Same overlay, confirmations and action layer as OpenSkydive

## The honest trade-off
Local models today are slower than the best cloud models, so the first versions will feel less instant. The aim
is to close that gap as open models and consumer hardware improve.

## Roadmap
- [ ] Local speech in/out
- [ ] Local screen understanding
- [ ] Run the OpenSkydive loop end to end offline

## The project family
| Repo | Role |
|---|---|
| [openskydive](https://github.com/themanojdesai/openskydive) | Core engine: the live see-hear-think-act loop |
| [openskydive-desktop](https://github.com/themanojdesai/openskydive-desktop) | Desktop app (macOS first, then Windows/Linux) |
| [openskydive-agent](https://github.com/themanojdesai/openskydive-agent) | Action layer: mouse, keyboard, accessibility, screen grounding |
| [openskydive-voice](https://github.com/themanojdesai/openskydive-voice) | Real-time voice: streaming speech in and out, turn-taking |
| [openskydive-web](https://github.com/themanojdesai/openskydive-web) | Website, docs and demos |
| [freedive](https://github.com/themanojdesai/freedive) | Fully local, offline edition (open-weight models only) |
| [skydive](https://github.com/themanojdesai/skydive) · [open-skydive](https://github.com/themanojdesai/open-skydive) · [skydive-oss](https://github.com/themanojdesai/skydive-oss) | Pointers to the main repo |

## License
Planned: MIT.
