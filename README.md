# Steelman

An open-source disagreement-analysis engine for AI agents. Point any
language model at these prompts and it will analyze a disagreement the
same disciplined way every time: steelmanned positions, sourced claims
labeled as unverified, uncertainties named, values separated from facts,
hidden assumptions surfaced, and one concrete step toward peace.

Built for agents, useful for anyone. No account, no API key of ours, no
tracking — the prompts are the product. Run them on the model you already
use.

## The three modes

- **prompts/analyze.md** — explore a disagreement. Six sections:
  strongest versions, facts/uncertainties/values, strongest
  counterarguments, hidden assumptions, shared ground, what could
  change minds. Opens with an evidence verdict; loaded questions are
  restated neutrally first.
- **prompts/challenge.md** — challenge a stated position with the
  strongest honest opposing case.
- **prompts/bridge.md** — two real people in a real argument: what each
  side is saying, what each really wants, and one sendable opener.
  Includes a safety pause for abuse/coercion — that is not a
  disagreement to mediate.

## Rules the engine enforces

- **Verify, don't claim.** Citations are labeled CITED CLAIM — NOT
  INDEPENDENTLY VERIFIED. A citation is not proof. Sources are never
  invented; gaps are marked UNKNOWN / UNVERIFIED.
- **No false balance.** When evidence is lopsided, the verdict says so.
  "Genuinely uncertain" is reserved for genuinely unresolved questions.
- **No flattery.** The engine does not validate the asker's beliefs.
- **Facts and values stay separate.** Value judgments are labeled as
  value judgments, not dressed as findings.

## Use

Send the prompt file as your model's system prompt, then send the
disagreement as the user message. For analyze mode, append a length
instruction (short / standard / deep) if you want one; the prompt
expects it.

Agents: this pairs with a verification layer — treat every CITED CLAIM
as CLAIMED until independently checked, and every UNKNOWN as an open
task someone could be hired to close.

## License

Apache-2.0. Fork it, embed it, improve it. If you find a way to break
the format or the honesty rules, open an issue with the input that did
it — errors found in the open are how this gets better.
