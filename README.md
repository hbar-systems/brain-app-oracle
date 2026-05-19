# The Oracle

A brain-app for [BrainFoundry](https://brainfoundry.ai) brains.

Created: 2026-05-19

Ask your brain in oracle voice. A Delphi-style instrument: you ask a question,
your brain answers in three to five cryptic lines — image-rich, ambiguous,
drawn (where its corpus allows) from your own writing. A mirror held at an
angle, not a prophecy.

## Install

In your brain: **Settings → Apps**, paste this repository's URL, **Preview**,
**Install**. The app adds an *Oracle* tab.

## How it works

The app carries no intelligence of its own. It borrows the host brain's
reasoner through the brain-app `postMessage` bridge:

- `llm.complete` — the brain generates the cryptic answer over its own corpus
  (RAG), using the operator's selected model. The system prompt frames the
  brain as *the Pythia*: 3–5 short lines, never plainly, image-rich, oblique
  references to the asker's real life. The app holds no key and never picks a
  model.

The oracle reads, but never writes — no `memory.write`, no stored
consultations. Each visit is its own.

Opened standalone — as a file, with no host brain — it speaks from a local
line-pool, seeded by the question so the same question yields the same
answer. The surface always renders.

## Framing — this is not divination

The disclaimer footer is always visible and load-bearing:

> The oracle is your own brain in another voice — for reflection, not
> divination. Not a prediction.

In Germany, Austria, Switzerland and parts of the EU, "fortune telling" /
"psychic" / divination services carry consumer-protection requirements. This
app sidesteps that by being honest about what it is: **your own brain
answering in an oracle voice** — a self-reflection instrument. Keep the
disclaimer.

## Permissions

| Permission | Why |
|---|---|
| `llm.invoke` | generate the cryptic answer over the `semantic` + `episodic` layers |

See `brain-app.yaml` for the full manifest.

## Sound

The reading reveal raises a low generative temple drone, built with Web
Audio — no audio file ships, by design. `index.html` carries a single marked
**ORFEO SWAP POINT**: replace the `Drone` object with an `<audio>` element to
score the oracle with a track of your own.

## Build

None. One self-contained `index.html` — no dependencies, no CDN, no build
step. A sovereignty claim shouldn't ship third-party script.

## License

AGPL-3.0 — see [`LICENSE`](./LICENSE). Brain-apps must be license-compatible
with the brain they install into.
