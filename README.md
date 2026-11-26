# Consulting Partner

One skill for consulting work. It reads the request, picks the right mode, packages the result, and does not return it until it passes a partner-style review.
## Install in two minutes

1. [Download consulting-partner.zip](https://github.com/echostate-labs/consulting-claude-skills/releases/latest/download/consulting-partner.zip).
2. In Claude, open **Customize > Skills** and upload the zip.
3. Start a chat and say "set up consulting partner", or just ask for a piece of consulting work.

No account, key or configuration is needed. Skills must be switched on in your Claude settings.

Using Claude Code? Copy the `skills/consulting-partner` folder from this repository into your own skills folder.


## What it does

Ask for a piece of consulting work in plain words. The skill routes it to one of eight modes:

| Mode | Use it for |
|---|---|
| Diagnose | What is wrong, where value is lost, why performance lags |
| Market | Market size, segments, customers, competitors |
| Business Case | ROI, scenarios, sensitivities |
| Strategy | Options, sequencing, roadmap |
| Storyline | Executive summary, storyline, deck |
| Steering | Steering packs, decisions, stakeholder alignment, readouts |
| Change | Adoption, capability build, rollout |
| Proposal | Scope, statement of work, pricing |

Every mode follows the same rules: state the answer first, tag each number as fact, estimate or assumption, and end each finding with what it means for a decision.

When the result leaves the chat as an email, white paper, one-pager or deck, an output layer applies your brand and format standards. A Partner Critic gate then checks answer, logic, evidence, so-what, client lens, risk and form. The verdict is PASS, or RETURN with fixes, for at most two loops.

## How to use it

Describe the work, for example "build the business case for moving support to self-service" or "partner review this deck". The reply starts with a line naming the mode it chose.

Other things you can say:

- "Set up consulting partner" runs first-time setup.
- "This is golden" saves an example as a pattern to follow.
- "Learn this" saves a standing style rule.
- "What have we built for this client" answers from the engagement index.
- "Map this engagement" draws the deliverables and how they link.

## First-time setup

The skill ships as a blank template. On first use it offers a short setup: the names you publish under, brand guidelines for each, one example each of your best deck, white paper and email, your typical readers, and your house style. Every question can be skipped. Work is never held up for setup; it is delivered on neutral defaults first.

## What it reads and writes

This plugin contains one skill and nothing else: no scripts, hooks, connectors or network calls. It sends no data to any service.

- **Style ledger.** Your brand, voice, format rules and golden patterns. It is kept in Claude's memory when memory is on, otherwise in a file named `consulting-partner-ledger.md` that you keep.
- **Engagement index.** One small file per client, with a five-line record for each deliverable. You choose where it is stored.
- **Seeding.** During setup, or when you say "refresh the ledger", the skill may read your saved preferences and past chats, where those features are on, to suggest style rules. It takes professional style signals only, shows each suggested line, and saves only the lines you approve.

The ledger holds style only. The skill is instructed never to store client-confidential content, financial figures, or personal details there.

## Limits

- The skill gives structure and review discipline. It does not supply data. Numbers it cannot source are labelled as estimates or assumptions, and you should check them before they reach a client.
- Building decks and documents depends on what your Claude app can create.
- "Map this engagement" uses a knowledge-graph skill if you have one installed, and otherwise draws a simple diagram.

## Licence

MIT. See `LICENSE`.
