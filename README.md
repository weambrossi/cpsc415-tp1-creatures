# Pocket Creatures

A web app that draws an original pocket creature from a short description, shows it, and then has a vision model check the picture. You type a description and a one-word name. The server generates the image with the name in a banner, sends that image to a vision model with a yes/no checklist, and plain Python code decides from the answers whether the image passes.

Team Project 1 for CPSC 415 (AI Integration, Trinity College), by Ethan Ambrossi, Joud Bitar, and Lane Faison.

| Component | Code | Owner | What it does |
|---|---|---|---|
| Generator | `app/generator.py` | Ethan | Description and name to prompt, then one image call; records the cost in `manifest.json` |
| Critic-checker | `app/critic.py` | Joud | Asks a vision model for the checklist and, separately, the name in the banner; checks both in code |
| Web app | `app/server.py`, `static/index.html` | Lane | Serves the page and makes the model calls, so the key stays on the server |

The default models, both called through OpenRouter, are `black-forest-labs/flux.2-klein-4b` for images and `minimax/minimax-m3` for the critique. `xiaomi/mimo-v2.6-flash` was the second critic on the saved image sets. The reasons are in [`spec.md`](spec.md).

## Setup

We ran this on Python 3.11 and 3.13.

```
git clone https://github.com/weambrossi/cpsc415-tp1-creatures.git
cd cpsc415-tp1-creatures
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/playwright install chromium      # once, only for the browser test
```

## Run the app

The server reads the OpenRouter key from its environment. It does not load a `.env` file. Never commit the key.

```
export OPENROUTER_API_KEY=...              # your own key
.venv/bin/python -m app.server             # then open http://localhost:8000
```

`--port` picks another port. Without a key the server prints one line and exits. Each click on **Generate** is billed: one image (about $0.014) and one critique (two short vision calls, $0.0002 to $0.002 in our saved runs).

The generator and critic also run from the command line. Only `--compare` is free:

```
.venv/bin/python -m app.generator prompts/ethan.json --out out/ethan     # billed: 5 images
.venv/bin/python -m app.critic out/ethan/manifest.json                   # billed: 5 critiques
.venv/bin/python -m app.critic --compare images/lane/critique.json images/lane/critique-mimo.json
```

`IMAGE_MODEL` changes the image model for the server and the generator. `CHAT_MODEL` changes the critic's model on the command line only; the server always uses the critic's default.

## Test

```
env -u OPENROUTER_API_KEY .venv/bin/python -m pytest     # free: every model call is a fake
.venv/bin/ruff check .
```

`tests/test_browser.py` drives the page in Chromium on fakes and checks that no key reaches the browser. It is skipped if Chromium is not installed. The same file has one billed test (W12, about $0.016) that runs whenever `OPENROUTER_API_KEY` is set, which is why the command above removes the key.

## The artifact chain

| Stage | File |
|---|---|
| Intent, one per component | [`intent/generator.md`](intent/generator.md), [`intent/critic.md`](intent/critic.md), [`intent/web-app.md`](intent/web-app.md) |
| Design: language, model, numbered behaviors | [`spec.md`](spec.md) |
| Work split, order, risks | [`plan.md`](plan.md) |
| Review policy; the findings are comments on the pull requests | [`REVIEW.md`](REVIEW.md), [PRs](https://github.com/weambrossi/cpsc415-tp1-creatures/pulls?q=is%3Apr) |
| Four questions per component | [`ANNOTATION.md`](ANNOTATION.md) |
| Conventions for the coding agent | [`CLAUDE.md`](CLAUDE.md) |

Each member's five creatures are in `images/<name>/`, with the manifest and both critique files; the prompts are in `prompts/`.

## Limits

- The image can be wrong. Lane's REEFKIT banner is printed "REFKIT", with one E missing. Both critics read it as "REFKIT" and the code flagged it, but MiniMax's checklist still said the banner shows REEFKIT.
- The critic can be wrong. Joud's ZAPPLUME banner is spelled correctly, and MiniMax read it as "ZAPLUME". Code catches a skipped or invented requirement and a name that does not match, but it cannot tell whether a "true" is true. A person should look at failures, letter by letter.
- The app reports a bad image. It does not fix it, retry, or pick the best of several.
- Names are 1 to 12 letters, A to Z. The franchise filter is a list of five words, so a description that avoids those words gets through.
- Images made in the web app live in memory and are gone when the server restarts. There are no accounts and no gallery.
- It runs on localhost with Flask's development server. It is not set up for hosting.

## Cost

### The three image sets

Summed from the `cost` of every call in `images/<name>/manifest.json`, `critique.json`, and `critique-mimo.json`: 15 images and 60 vision calls, none with a missing cost.

| Member | Images | Critique (MiniMax) | Critique (MiMo) | Recorded total | OpenRouter usage page |
|---|---|---|---|---|---|
| Ethan | 5 × $0.014 = $0.0700 | $0.0060 | $0.0015 | $0.0775 | not checked |
| Joud | 5 × $0.014 = $0.0700 | $0.0081 | $0.0018 | $0.0798 | not checked |
| Lane | 5 × $0.014 = $0.0700 | $0.0034 | $0.0006 | $0.0740 | not checked |
| **Team** | **$0.2100** | **$0.0174** | **$0.0039** | **$0.2313** | |

Totals are added before rounding, so a row can differ from its parts by $0.0001. **These figures come from the repository's records. Nobody has yet compared them with the members' OpenRouter usage pages**, and only each member can see their own.

Across the 15 images MiMo cost about $0.0003 per image and MiniMax about $0.0012.

### Other billed calls we have a record of

These are not in the table above. The sources are the Week 6 lab records of Ethan ([`CHECKS.md`](https://github.com/weambrossi/cpsc415-week05/blob/ed4a901/week06/CHECKS.md)) and Lane ([`CHECKS.md`](https://github.com/lanefaison1-del/cpsc415-week05/blob/2d9f514/week06/CHECKS.md)), and the comments on PRs 1, 2, and 4. The image sets above are those labs' five images, so adding a lab total to the table would count them twice.

| Calls | Ethan | Lane |
|---|---|---|
| Gemini comparison image | $0.0336 | $0.0336 |
| Critique of the Gemini image | $0.0014 | none recorded |
| Same-seed repeat image | $0.0140 | $0.0140 |
| Open-ended critique | $0.0071 (2 calls) | no cost recorded |
| Critics run twice by accident, first run overwritten | none | about $0.004 |
| `REVIEW.md` reviewer on MiMo | $0.0089 (6 runs, PRs 1 and 2) | $0.0068 (3 runs, PR 4) |
| Browser test W12 on the real models | none recorded | about $0.016 |
| **Subtotal** | **$0.0649** | **about $0.074** |

With these, the recorded spending is about **$0.37**, far below the assignment's $20 mark.

Not covered, because the repository has no cost for them: Joud's lab calls outside `images/joud/`, the reviewer runs on MiniMax that used up their token budget and returned nothing, live use of the app (including the presentation), and the coding agents themselves. The real total is therefore higher than $0.37.

## Provenance

Checked in the image bytes, not taken from a vendor page.

**FLUX.2 klein** (`black-forest-labs/flux.2-klein-4b`, the generator's model). Every JPEG carries an embedded C2PA manifest (content credentials, `c2pa.claim.v2`). It is signed by Black Forest Labs Inc. with a GlobalSign certificate and timestamped by DigiCert. The manifest records a `c2pa.created` action with digital source type `trainedAlgorithmicMedia` (the IPTC term for AI-generated), a `c2pa.ai-disclosure` assertion naming the model as "FLUX.2 [klein]", the generator as "Black Forest Labs API", and the creation time. There is no EXIF or XMP. All 15 images in `images/` have one, each with its own `urn:c2pa` id.

Two limits. C2PA is metadata: a screenshot, a re-encode, or most upload pipelines strip it, and the image then carries no claim at all. And the manifest says who made the file, not what the prompt was; that lives only in our `manifest.json`.

**Gemini** (`google/gemini-3.1-flash-lite-image`, the comparison model). Not checked: the comparison images are in Ethan's and Lane's Week 5 repositories, not here.

To check an image yourself, look for the `c2pa` JUMBF box: `grep -c c2pa images/ethan/profowl.jpg`, or open it at [contentcredentials.org/verify](https://contentcredentials.org/verify).
