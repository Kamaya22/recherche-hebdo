# Algorithmic content moderation — Day 1/7: Panorama

## Context

Every post, image and video uploaded to a major social platform passes, within seconds, through some kind of automated screening before any human ever sees it. This is the starting point for a new two-week cycle: how platforms decide, at a scale of billions of daily uploads across hundreds of languages, what stays up, what comes down, and who — or what — makes that call. The short history is that moderation began as a manual, human task and became an algorithmic one almost by necessity: no workforce could review everything in real time, so platforms built machine-learning systems to flag or remove content automatically, keeping humans mainly for the ambiguous cases, appeals and policy-setting.

This "panorama" reading lays out the basic shape of the system before later readings dig into mechanisms (Day 2), accuracy and bias (Day 3), the human workforce (Day 4), controversies (Day 5) and regulation (Day 6). The central tension to hold onto throughout the cycle: automated systems are fast, cheap and consistent, but they struggle with context, nuance, satire and under-represented languages — and because so much moderation now happens invisibly, by machine, the people most affected by a wrong call (a removed post, a shadow-banned account, an un-flagged harassment campaign) rarely get an explanation.

## Today's readings

**Algorithmic content moderation: Technical and political challenges in the automation of platform governance** (Gorwa, Binns & Katzenbach, *Big Data & Society*, 2020) — https://doi.org/10.1177/2053951719897945 — ~12 min — This peer-reviewed review article, published open access (CC BY-NC) in the SAGE journal *Big Data & Society*, is the standard academic primer on the topic. It defines "algorithmic moderation systems" as the combination of automated hash-matching (for known illegal or infringing material) and predictive machine-learning classifiers (for novel content), surveys how platforms use these tools for copyright, terrorism-related content and toxic speech, and argues that even well-optimized systems remain opaque, hard to hold accountable, and poorly understood by outsiders — a thesis that will recur across this cycle.

**Comparing the Perceived Legitimacy of Content Moderation Processes: Contractors, Algorithms, Expert Panels, and Digital Juries** (Pan, Yakhmi, Iyer, Strasnick, Zhang & Bernstein, *Proceedings of the ACM on Human-Computer Interaction* (CSCW), 2022) — https://doi.org/10.1145/3512929 — ~10 min — A peer-reviewed, controlled survey experiment (Stanford HCI group, with a co-author at the University of Washington) that asked US Facebook users to judge moderation decisions attributed to different decision-makers: paid contractors, algorithms, expert panels, or juries of ordinary users. It is a useful complement to the Gorwa et al. review because it moves from "how the systems work" to "how people perceive them": participants rated algorithms as the most impartial process but still less legitimate than expert panels, and whether someone agreed with the outcome mattered more to their sense of legitimacy than who or what made the decision.

## Watch

No video meeting the quality criteria (English, ≥200k views, reputable channel, verified today) was found for today's topic — this session could not reach YouTube to confirm current view counts, so no video is included rather than estimating one.

## Guided summary

Content moderation is the set of decisions a platform makes about what user-generated content is allowed to stay visible, and "algorithmic" moderation means that a large share of those decisions are now made, in the first instance, by software rather than a person. There are two broad technical approaches. The first is hash-matching: a piece of known bad content (a terrorist propaganda video, a child-exploitation image, a copyrighted song) is converted into a short digital fingerprint, or hash, and new uploads are checked against a shared database of these fingerprints. This is fast, cheap and very precise, but only works for content that has already been identified once by a human and added to the database — it cannot catch something genuinely new. The second approach is predictive machine learning: classifiers trained on large sets of labeled examples try to recognize new instances of hate speech, harassment, graphic violence or spam that were never seen before. This is far more flexible but also far less precise, because it depends on statistical pattern-matching rather than certainty, and it inherits whatever biases and blind spots exist in its training data.

In practice, platforms run a layered pipeline rather than relying on one method. Automated systems handle the large volume of clear-cut cases (known terrorist content, known child-exploitation material, obvious spam) essentially instantly and at near-zero marginal cost. Content that the algorithms flag as uncertain, or that gets reported by users, is routed to human reviewers — a workforce we will look at in Day 4 — who apply more contextual judgment, within policies set by the platform's trust-and-safety and legal teams. Decisions can usually be appealed, though appeals processes vary enormously in speed and transparency across platforms. The overall architecture, in other words, is not "humans versus algorithms" but a division of labor in which algorithms triage scale and humans absorb ambiguity — though, as Gorwa, Binns and Katzenbach stress, the growing automation of even the triage step means more and more consequential decisions are made with little visibility into why.

That opacity is precisely what the Stanford CSCW study probes from the audience's side rather than the system's side. Rather than asking whether algorithms get the "right" answer, the researchers asked what makes a moderation decision feel legitimate to the people subject to it. The counterintuitive finding is that people saw algorithmic decisions as comparatively impartial — free of personal grudges or favoritism — yet still trusted a panel of human experts more. Even more strikingly, whether someone personally agreed with the outcome predicted their sense of its legitimacy better than which decision-maker produced it. That is an important caution for the rest of this cycle: measuring moderation systems purely by technical accuracy will miss a large part of what actually determines whether people accept the system's authority.

Why does any of this matter at the scale it does? Major platforms process uploads in the billions per day, across languages most of their own moderation staff do not speak, under constantly evolving policies about hate speech, misinformation, self-harm content, and electoral integrity. No plausible number of human reviewers could evaluate that volume in real time, which is why the shift to automation has felt, to platforms, less like a choice than a necessity. But necessity does not resolve the underlying problem: automated systems are statistical pattern-matchers, not comprehending readers, so they are structurally prone to two opposite failure modes that will both come up repeatedly this cycle — removing content that is actually fine (false positives: satire, news reporting, minority-dialect speech, medical or educational content about sensitive topics) and missing content that is actually harmful (false negatives: novel hate symbols, coded language, coordinated harassment that no classifier has been trained to recognize yet).

Two threads from today's readings will anchor the rest of the cycle. First, the technical distinction between hash-matching and predictive classification (Day 2 will go deeper into how each is actually built, including tools like PhotoDNA and the move toward large language models). Second, the gap between a system's technical performance and its perceived legitimacy — a gap that reappears whenever platforms are accused of bias (Day 3), whenever moderators themselves are asked to make judgment calls (Day 4), and whenever regulators try to mandate transparency (Day 6).

## Questions to think about

- If algorithms are seen as more impartial but less legitimate than human expert panels, what does that imply about what "legitimacy" actually requires beyond fairness?
- Hash-matching only catches content a human has already flagged once. What does that structural limitation mean for genuinely novel forms of harm (a new extremist movement, a new harassment tactic)?
- Given that platforms process content at a volume no human workforce could fully review, is "algorithmic moderation is necessary" a fact about the technology, a fact about platform business models (ad-supported scale), or both?

## This cycle's theme

**Algorithmic content moderation** — how platforms detect harmful content at scale, and the trade-offs between automation, speech and human oversight.

Every major social platform now moderates content at a scale no human workforce could handle alone: billions of posts, images and videos uploaded daily, in hundreds of languages, under constantly shifting policies about hate speech, misinformation, harassment, child safety and graphic violence. The practical answer has been automation — machine-learning classifiers that flag or remove content before most humans ever see it, backed by a globally distributed, often outsourced, human review workforce that handles the ambiguous cases and the psychological toll of the clearest ones. This is a live site of some of the hardest tensions in modern technology policy: automated systems are fast and consistent but brittle and opaque, prone to both over-removal and under-removal; human reviewers bring judgment but are expensive, slow, inconsistent across cultures, and subject to well-documented mental-health harms. The topic also sits at the center of an active global policy fight — the EU's Digital Services Act, UK Online Safety Act, and US Section 230 debates all hinge on exactly how much responsibility platforms should bear for what their algorithms do and fail to do.

**Schedule**: 7 readings, one every two days, from the start date (2026-12-06) to Day 7 (2026-12-18).

- Day 1 — 2026-12-06 — Panorama (today)
- Day 2 — 2026-12-08 — Mechanisms: how automated detection actually works
- Day 3 — 2026-12-10 — Key findings on accuracy and bias
- Day 4 — 2026-12-12 — The human moderation workforce
- Day 5 — 2026-12-14 — Controversies and open debates
- Day 6 — 2026-12-16 — Governance and regulation (EU DSA, UK Online Safety Act, US debates)
- Day 7 — 2026-12-18 — Synthesis

**Upcoming themes in the backlog** (Kamil can validate, reorder, or edit these directly in `themes/backlog.md` on GitHub):

- The physics and sociology of traffic — why jams form, how self-driving cars might change congestion, and what traffic reveals about collective behavior
- Coral reef restoration — the science of assisted evolution, heat-tolerant coral breeding, and whether restoration can outpace bleaching
- The science of trust and cooperation — what game theory and neuroscience reveal about why humans cooperate with strangers
- Permafrost thaw — the carbon, methane and infrastructure risks of a warming Arctic subsurface
