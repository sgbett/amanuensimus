# Proximity to the decision

What working with a coding agent shows about ownership when the unit of collaboration is a decision rather than a sentence.

**Status: held.** A draft direction note. Nothing below is adopted; the amendments at the end are proposals, and no roadmap or core document changes with this note.

Source: Simon's message of 2 December 2026, reconsidering the rule in his agent-working instructions that makes an agent stop for his go before acting, and the Decision Protocol that replaced that rule. The observations about practice are his; this note maps them onto ETHICS and the pillars.

## The decision as the unit

ETHICS asks its ownership questions of prose. An agent doing software work produces something else as well: a stream of decisions, each made while carrying out the work. The same questions apply to each one. Can you defend it under scrutiny you didn't rehearse for? Do you understand its dependencies well enough to notice when they don't hold?

The agent *could* make most of these decisions. Capability has improved to the point where its analysis is usually sound: it identifies the issue, checks the assumptions in reach, weighs the options and concludes. Whether it *should* make them is a different question, and it is the one the framework cares about. Simon's framing of the cost is exact: deciding is cheap for the agent and expensive for the human, because the agent's speed raises the number of decisions and the number of concurrent projects, and every decision put to the human costs a context switch.

## Ratification is the decision-level version of verbatim acceptance

ETHICS, implication 2: content accepted verbatim without engagement is yours in a thinner sense than content argued with. A decision ratified by default is the same case. The agent proposes, the human approves, and nothing in between makes the approval a choice. Implication 3 still applies in full: the consequences are the human's, and they had every opportunity to check.

Two remedies that look like engagement were proposed in the session and rejected:

- **Act first, report after**, for decisions that are reversible. Rejected because the consequence must follow from a choice the human made, not from a default they accepted. Reversibility lowers the cost of a wrong call; it does not make the call the human's.
- **A "flips if" line** naming the assumption the call rests on, so the human checks one condition. Rejected as papering over passive acceptance: a pointer to where to look does not make anyone look.

So the active choice stays. What can change is what it costs.

## Make the choice cheap, not optional

The protocol keeps the choice with the human and changes what arrives at it:

- **The gate.** The agent investigates freely but changes nothing without an explicit go. A plan is not a go, and a recommendation never runs into its own execution.
- **Confirm or decide.** A *confirm* is a decision the agent has worked through: assumptions checked, alternatives weighed, settled on a criterion it can state. A *decide* is one it could not settle, usually because it turns on something only the human holds: a preference, a priority, a fact outside the record. The agent says which, and never dresses one as the other.
- **Park, don't take.** Within authorised work, a call that shapes the outcome is still the human's. The agent parks it with the work that depends on it, carries on with the rest, and presents parked calls together. On a confirm, where the work stays cheap to redo, it may build on its own recommendation first, but it puts the decision as open before anything is merged, released or sent. That the work is already built is no reason to accept it, and a decision reported afterwards gets passive acceptance. Doing the work early is allowed; taking the decision early is not.

"TBC" survives only as the human's own marker in a brief, a question they left open on purpose. The agent never passes one silently: it presents each as a confirm or a decide.

The line between confirm and decide is what the decision rests on, not how hard it is. What makes a confirm cheap is that it is written so "yes" is a complete reply from someone with no memory of the session: the decision in a line, naming the project and the thing; the options, with why and why not for each; the recommendation and the criterion that settled it; what was verified and what was only assumed; what "yes" sets off. A decide gives the few options that cover most of the ground, what each costs, and the question that would settle it. The design target is the shape of the context: enough that the human needn't hunt for it, not so much that every nuance is argued again.

One field in the confirm needs a distinction. "What was verified and what was only assumed" looks like the rejected "flips if" line, and if it were justified the same way, as pointing the human at the one place to check and so making the choice cheaper, it would fail the same way. Its justification is disclosure. A confirm that separates what the agent checked from what it assumed is doing at the scale of one decision what the disclosure practice does at the scale of a paper: section 1.2 separates author work from model work and says how the result was reviewed, so the reader knows what they are taking on. Disclosure tells the human what they are accepting; it does not make them engage with it. So the field stays because it is honest, and it does not count towards engagement: only the human's active choice does that.

This is the reader-side pillar's problem in miniature. A confirm is a text written by a model for a human reader whose attention is the scarce resource, and the doctrine from `procedural-abundance.md` carries over unchanged: measurement proposes, dialogue disposes. The agent proposes; the human's choice disposes. And the treadmill has a decision-level form: Wright's humans "retained to certify that machine-generated paperwork satisfies machine-readable criteria" become humans retained to approve. A workflow whose success is measured in decisions approved per hour is the output multiplier the hard non-goals refuse.

## Proximity as the condition for growth

Simon's second observation is the one the framework lacks. A year of collaborating with AI has, in his account, improved his own thinking, and he attributes part of that to staying close to the decision. The return is concentrated at the edge: the detail he happens to know, right at the boundary of the domain, which when handed over unlocks a region the agent then maps faster and more thoroughly than he could. That exchange only happens if he is present when the decision is made.

The framework has nothing on cognitive offloading or deskilling. The extended-mind frame in ETHICS says the scaffold is part of the cognition; it does not say when the scaffold strengthens the inner partner and when it replaces it. That is arguably the strongest objection to the project's thesis, and proximity to the decision is a candidate answer: offloading the *work* while keeping the *choice* may be what separates collaboration that develops the human from collaboration that hollows them out. It is one practitioner's report so far, not a finding. The literature to start from is Risko and Gilbert, "Cognitive offloading" (*Trends in Cognitive Sciences*, 2016).

A related specimen: the message this note is drawn from began as a carefully worded prompt and became a train of thought in which the central idea formed. That is thinking done in the writing. If the model drafts, where does the author's thinking-in-writing go? The voice pillar protects how the prose sounds; nothing yet protects the thinking that writing the prose used to force.

## Open questions

1. **Anchoring.** A confirm ends with the agent's recommendation, and presenting a recommendation anchors the reader on it, which is a bias the third pillar exists to counter. The confirm lists the options, with why and why not, before the call. Does that counter it enough, or does the human need to form a view before seeing the agent's?
2. **Does the cost actually fall?** The claim is that a well-shaped confirm reduces context switching without reducing engagement. One observable test: how often the human has to go and find context the presentation should have carried.
3. **Proximity: cause or correlate?** Staying close to decisions may develop thinking, or people whose thinking is developing may choose to stay close. The account is first-person; separating the two needs more than one practitioner.

## Proposed amendments (not landed)

- **Roadmap, pillar 2:** the manifest records decisions as well as prose, noting which the human chose and on what presented context. That is the "locus of human verification" requirement applied to agent work.
- **Roadmap, pillar 2: a decision record as a first concrete artefact.** The protocol already sorts each decision by where the human stood: decided by them, confirmed by them on presented context, or never put to them. A record of those is the unit the manifest's "locus of human verification" asks for, and agent-assisted work produces the data every day. Its format can be specified, and records kept by hand, before any code exists, so it could be the framework's first concrete artefact without breaking the documentation-first cadence.
- **Roadmap, pillar 3:** decision presentation as a bias surface; the anchoring question above.
- **VISION, open questions:** offloading against growth, with proximity to the decision as the working hypothesis; it is practice evidence for the theory of AI-collaborative cognition that the success criteria say is tested separately.
- **ETHICS, implication 2:** extend "not all AI-assisted output is equally yours" to decisions: a ratified decision is owned only as thickly as it was engaged with.

## Provenance

Drafted with Simon Bettison in a Claude Code session (Claude Opus 5.5, Anthropic, 2 December 2026), from his message reconsidering his agent-working rules and the discussion that followed. Revised on 6 December 2026, in a later session (Claude Opus 5.5), to the vocabulary of the Decision Protocol as adopted; the decision-record amendment and the disclosure distinction come from a parallel session given the same message (Claude Fable 5.2). The observations about cost, proximity and growth are Simon's, from his own practice; the two rejected remedies were the first session's proposals, rejected by Simon; the mapping onto ETHICS and the pillars, and the open questions, are the sessions' collaborative product, and Simon answers for what stands. Held as a draft — amend it, don't preserve it.
