# Essay Tasks: Joke Originality Scorer

This document lists the key tasks the `joke-originality-scorer` function must perform to evaluate the originality of a joke. Each task corresponds to a vector completion that will contribute to the final scalar score.

---

## Task 1: Conceptual Novelty Evaluation

**Description:** Evaluate how novel the core concept or idea behind the joke is. Consider whether the subject matter is rarely explored in comedy, whether the perspective is unusual or unexpected, whether the joke combines disparate concepts in new ways, and whether it reveals a fresh insight about something familiar. Score higher for jokes about underexplored territories, unusual perspectives, surprising conceptual combinations, and genuine observational insights. Score lower for jokes about exhaustively covered subjects (airline food, generational differences, etc.) approached in conventional ways.

**What this task measures:**
- Novelty of subject matter
- Freshness of perspective or angle
- Originality in combining concepts
- Presence of genuine insight

---

## Task 2: Format Innovation Assessment

**Description:** Assess whether the joke uses comedic formats, structures, or conventions in fresh or unexpected ways. Consider whether it subverts familiar joke structures (like "walks into a bar" or knock-knock formats), bends the medium in creative ways, mixes genres that don't typically coexist, or employs anti-comedy techniques. Score higher for structural subversion, creative use of medium-specific affordances, unexpected genre combinations, and deliberate format-breaking. Score lower for jokes that follow established formats exactly as expected without any twist or innovation.

**What this task measures:**
- Structural subversion of joke formats
- Creative use of medium (text formatting, visual elements, editing techniques)
- Genre mixing and format hybridization
- Anti-comedy and meta-comedic techniques

---

## Task 3: Cliché Detection

**Description:** Detect and penalize reliance on tired comedic tropes, stock characters, exhausted subjects, and predictable patterns. Look for nagging wife/clueless husband stereotypes, technophobic elder jokes, overused meme formats, predictable punchlines that can be guessed from the setup, and hacky premises like basic "X is like Y" comparisons. Score higher for jokes that avoid or actively subvert clichés. Score lower for jokes that lean heavily on well-worn tropes without adding anything new. Note that deliberate subversion of a cliché can itself be original.

**What this task measures:**
- Presence of stock characters and stereotypes
- Use of exhausted comedic subjects
- Predictability of punchlines
- Reliance on overused meme formats
- Hacky or lazy premise structures

---

## Task 4: Sense of Discovery Rating

**Description:** Rate the overall sense of discovery the joke produces—the feeling that you've encountered something genuinely new. Consider whether the joke creates genuine surprise (not just a "gotcha" but real unexpectedness), whether the surprise feels inevitable in retrospect, whether there's a sense of delight at encountering something fresh, and whether the joke creates an impulse to share it as a discovery. Score higher for jokes that feel like genuine discoveries, that surprise in satisfying ways, and that would stick in memory. Score lower for jokes that feel familiar even if technically new, that produce no sense of novelty, or that are instantly forgettable.

**What this task measures:**
- Genuine surprise quality
- Retrospective inevitability (the "of course!" feeling)
- Delight at encountering novelty
- Shareability as a discovery
- Memorability and distinctiveness

---

## Summary

The four tasks map directly to the four core evaluation criteria from ESSAY.md:

| Task | Criterion | Focus |
|------|-----------|-------|
| Task 1 | Novelty of Concept | The underlying idea and perspective |
| Task 2 | Fresh Use of Formats | How structures and conventions are employed |
| Task 3 | Avoidance of Clichés | Absence of tired tropes (inverse scoring) |
| Task 4 | Sense of Discovery | The holistic feeling of encountering something new |

Each task produces a score that contributes to the final weighted average. Task 3 (Cliché Detection) is framed as detecting originality (high score = few clichés), not detecting clichés directly, so all tasks use the same scoring direction where higher = more original.

The final scalar output represents the ensemble's weighted judgment across all four dimensions of originality.
