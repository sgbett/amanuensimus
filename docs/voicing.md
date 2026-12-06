# Voicing: moving machine rendering toward the author

How Amanuensimus's voice-fidelity pillar actually works — the architecture settled in a Claude Code session on 26 August 2026, from Simon's original sketch. A design note at sketch level: the direction is fixed, the build is not begun. VISION pillar 1 states the *what*; this states the *how*, and why the obvious approaches fail.

## The task, stated precisely

The collaborative pattern is: Simon and the model bounce ideas around, and the model writes them up. So the text is the model's from the outset — the ideas and direction are Simon's, the rendering is the machine's. The task is to move that rendering toward Simon's voice.

This is not two things it is often confused with. It is not *restoration* — there is no prior Simon-authored version to recover. And it is not *style transfer onto foreign text* — the "rewrite as Simon" mission that hit the model-fingerprint floor in the earlier style-transfer experiment and was retired. The content is already Simon-directed; only the surface is the machine's.

## Why the obvious approaches fail

**Whole-passage rewriting** invokes the model's full generative prior and reverts to its mean — the fluent, neutral register that is exactly the laundering VISION's anti-laundering framing warns against. No amount of prompting escapes it, because the mean *is* the distribution the tokens are drawn from.

**Decompose-and-isolate** — break the text into a tree of clauses, edit each node in isolation toward a reference, recombine with minimal repair — is more sophisticated but wrong at the root. Voice is *supra-clausal*: burstiness (variance in sentence length), rhythm, perplexity and the precision-then-adventure oscillation that is Simon's fingerprint are properties of the *sequence*, not of any clause. Isolation deletes the level voice lives at. Worse, editing each node toward a reference drives every node to the reference's central tendency and sands the *variance* off — a smoothing toward a different mean. The features you most want to preserve are precisely the ones isolation cannot touch.

## The problem underneath: self-observation

The deepest obstacle is a fixed-point problem. You cannot use a model as both the generator and the unbiased judge of its own deviation from itself, because the judgement is drawn from the same distribution it is meant to critique. Define "more Simon" as "less like my typical output" and optimising against that target does not move toward Simon — it moves toward the model's *blind spots*, the regions it fails to recognise as its own, which are adversarial noise, not voice (the gibberish-scores-high-on-perplexity failure mode). A model has no Archimedean point outside its distribution from which to observe that distribution.

The escape sets the whole architecture: the target must enter as *data from outside the model* — the author's corpus — not as the model's introspection about its own typicality. Once the author's distribution is an external estimate, "more Simon" is a well-defined direction toward a target, not the ill-defined "away from myself".

## The architecture: decode-time expert steering

A small expert model, trained (LoRA) on Simon's corpus over an open base, supplies a learned *probability deviation*: the logit difference between the Simon-tuned expert and its own base. That difference is added to a base model's logits at each decoding step. The small model supplies the Simon-direction; the base model supplies fluency and coherence. This is the proxy-tuning / DExperts / logit-steering family.

It resolves all three failures at once. The direction comes from an external corpus (self-observation dissolved). The deviation is *learned* by gradient descent on the corpus, not searched across hand-tuned levers (no combinatorial explosion). And it operates *during* generation with full left-context, so the supra-clausal features — rhythm, burstiness — are handled natively.

**The binding constraint:** logit steering needs the steered model's logits and a shared vocabulary. Claude cannot be steered this way — closed weights, no logit access. So decode-time steering produces text from an *open* model, not from Claude. That forces a fork:

- **Post-hoc transducer** — Claude writes (best rendering of the ideas), the small Simon-model re-voices its finished text. Keeps Claude's quality; re-voicing is harder and risks coherence damage.
- **Decode-time steerer** — an open base generates under Simon-steering from the start. Clean and sequence-aware, but a weaker base writer.
- **Hybrid (chosen)** — Claude drafts; an open steered model re-decodes the draft as its content plan, under Simon-steering. Claude's content, decode-time voice with full left-context, a *learned* deviation rather than hand-pulled levers.

The honest ceiling: you cannot switch the prior off while the model still generates the tokens — those controls *are* its distribution. You can only out-vote it, with a learned deviation and a measurement gate.

## Measurement is the gate

The drift metric — `voice.detect_ai` inverted, machine-typicality scored per axis from the stylometric math — is a classifier. It gates output: does this rendering sit far enough from the machine attractor and close enough to the author profile? Pointed at the author's own draft it verifies the voice survived; pointed at generated output it decides whether to accept or iterate. Measurement guides generation; it never becomes a transferable score (the reader-side constraint holds here too).

## Corpus: two filters, not one

Sources: tweets, emails, documents, macOS Notes, every prompt Simon has written, and verbatim `/transcript` session logs. The corpus is not clean buckets — it is high signal embedded in noise, and the real work is selection. Two operations, routinely conflated:

- **Authorship filtering — a delete.** Remove non-Simon text: quoted email replies, cited passages, the model's turns. For transcripts this is *exact* (role tags: user turns are Simon, assistant turns excluded); for emails it is heuristic quote-stripping. Going forward, the provenance pillar records Simon-vs-model per span, so collaborative prose stays separable by construction.
- **Register/craft filtering — a tag-and-weight, never a delete.** For all-Simon sources (prompts, Notes, tweets), do not discard by register — tag it and let generation-time conditioning select the register. *Range is voice.* Only genuine non-prose is deleted: shopping lists, one-word acknowledgements. The functional, imperative prompts are the *precision pole* of the AuDHD signature; binning them trains out half the oscillation that is the fingerprint.

Two sources deserve note. **Prompts** are the purest authorship in the set — 100% Simon, zero contamination — register-skewed imperative but including a "waxed lyrical" subset that is pure-authorship-and-target-register gold. **Transcripts** are the likely *primary* source: exact purity by role tag, and the best register match in the corpus, because user turns are Simon thinking aloud and arguing — the collaborative-thinking mode the tool exists to voice.

**The bootstrap.** Curating craft from cruft needs a Simon-voice classifier, which needs the corpus — chicken-and-egg. The escape is active-learning: seed on obvious signal (documents plus a handful of hand-picked lyrical passages), train a rough first-pass expert, rank the noisy sources with it, surface the top-scoring material for Simon to confirm, retrain on the confirmed set. This *is* a calibration loop.

## Relationship to Cabinet

`cabinet` is Simon's agent-orchestration control plane. Its "mixed models" — whole models routed to roles by a Conductor — is composition at the *orchestration* layer; voicing composes at the *decode* layer, per token. Coincidence on the metaphor; different mechanism.

The real overlap is infrastructure, and it is worth reusing rather than rebuilding. Cabinet §8 is designed to host a local model (Ollama/MLX on the same M2 Max) behind a classifier seam (`#call(item) → [verdict, usage]`) that earns a calibrated gate against precision/recall floors. The voice drift metric is exactly such a classifier. Cabinet's hash-chained, redacted, append-only RunLedger is very nearly the provenance manifest the disclosure pillar specifies. Natural division of labour: **Python** owns the voice expert and the decode-time steerer; **Cabinet (Ruby)** orchestrates, calibrates, gates and ledgers; the classifier seam is the join. Couple only at the seam — the projects' purposes stay distinct.

## Status and next step

Design sketch, unbuilt, gated on corpus. The first build task is the stratify-and-purify pipeline: authorship-filter to Simon-only spans, bucket by register, seed the bootstrap. The Phase 1 grounding experiment gains a third arm — decode-time expert steering alongside prompted transfer and retrieval-augmented few-shot, scored by the diagnostic layer.

## Provenance

Drafted with Simon Bettison in a Claude Code session (Claude Opus 4.8, Anthropic, 26 August 2026). The architecture is Simon's sketch — text-as-data-structure to defeat over-smoothing — stress-tested and re-founded over the session: the isolation approach was refuted, the self-observation problem named and resolved by anchoring on an external corpus, and the decode-time-steering family identified as the implementation. The corpus doctrine and the Cabinet-reuse mapping are the session's collaborative product; Simon answers for what stands. A living document — amend it, don't preserve it.
