# joke-originality-scorer

An ObjectiveAI Function that scores the novelty and freshness of jokes on a scale of 0 to 1.

## Overview

This function evaluates whether a joke feels new and original versus derivative or rehashed. It uses an ensemble of LLMs to assess jokes across four key criteria, producing a scalar score where 0 indicates completely derivative content and 1 indicates strikingly original content.

## Input

The function accepts a single `joke` field that can be:

- **Text** (`string`): One-liners, puns, narrative jokes, observational humor, etc.
- **Image** (`image`): Memes, comic strips, captioned photographs, visual puns
- **Video** (`video`): Sketch comedy, TikTok humor, stand-up clips, edited video jokes

```json
{
  "joke": "Why did the chicken cross the road? To get to the other side."
}
```

Or with an image:

```json
{
  "joke": {
    "type": "image_url",
    "image_url": {
      "url": "https://example.com/meme.jpg"
    }
  }
}
```

## Output

A scalar value between 0 and 1:

- **0.0**: Completely derivative - a joke everyone has heard, a meme format used exactly as expected
- **0.5**: Mixed originality - familiar format with a fresh twist, or novel concept executed conventionally
- **1.0**: Strikingly original - genuinely new, makes you think "I've never seen anything quite like this"

## Evaluation Criteria

The function evaluates jokes across four dimensions:

### 1. Conceptual Novelty
- Is the subject matter rarely explored in comedy?
- Is the perspective unusual or unexpected?
- Does it combine disparate concepts in new ways?
- Does it reveal a fresh insight about something familiar?

### 2. Format Innovation
- Does it subvert familiar joke structures in unexpected ways?
- Does it use the medium (text/image/video) creatively?
- Does it mix genres or formats that don't usually coexist?
- Does it employ anti-comedy or meta-comedic techniques?

### 3. Cliché Avoidance
- Does it avoid stock characters (nagging wife, clueless husband, etc.)?
- Does it steer clear of exhausted subjects (airline food, Mondays, etc.)?
- Is the punchline unpredictable rather than guessable from the setup?
- Does it avoid overused meme formats or hacky premises?

### 4. Sense of Discovery
- Does it create genuine surprise?
- Does the surprise feel inevitable in retrospect?
- Is there delight at encountering something fresh?
- Would this joke stick in memory?

## Use Cases

- **Content Curation**: Surface genuinely creative humor on platforms
- **Creative Feedback**: Help comedy writers identify when they're treading familiar ground
- **Meme Research**: Track how humor evolves and when genuine innovations occur
- **AI Comedy Evaluation**: Assess originality of AI-generated humor
- **Educational Feedback**: Help comedy students find their unique voice

## Important Notes

- This function measures **originality**, not funniness
- A low score doesn't mean "bad joke" - some great comedy is brilliantly executed familiar material
- A high score doesn't guarantee quality - some original comedy is inaccessible or simply not funny
- Originality is always relative to cultural context and changes over time

## Links

- [ObjectiveAI Platform](https://objective-ai.io)
- [ObjectiveAI API](https://api.objective-ai.io)
- [Documentation](https://docs.objective-ai.io)
