[Contents](README.en.md) · [The product](projet.en.md) · [Visual studies](etudes.en.md) · [Français](methode.md)

# From Praxora to Adelarts · How I lead development with AI

In nine out of twelve close-ups, I preferred the more detailed version. **I still chose the simpler design.** The reason comes down to a question I ask before development starts. Once the pattern is on paper, what will actually be worth the painter’s time?

## What I learned on Praxora

On [Praxora](https://github.com/romainPerso/praxora-public/blob/main/methode/travailler-avec-l-ia.md), I already worked with Claude on architecture, implementation and testing. I tracked requests in issues, recorded decisions and kept a session journal. For larger audits I also asked ChatGPT for a second opinion so I could compare two readings of the same problem.

I kept that structure. Adelarts brought a new challenge. Changes could be ready to try faster than I could evaluate them. A missing mouth, a lost color and a harsh outline each require a visual comparison. Meanwhile, every discussion generates new ideas.

So I brought ChatGPT in earlier. **An occasional second opinion grew into an ongoing product management role.**

## Three roles and a decision I own

| Role | Responsibility on Adelarts |
|---|---|
| **Me · Romain Moussac** | I set the product direction and artistic standards, choose the priority, try the tools and decide which results to keep. |
| **ChatGPT · Product Manager** | Reviews the last session, proposes a priority, drafts evaluation criteria and flags conclusions the evidence cannot support. |
| **Claude · Lead Developer** | Chooses the technical approach within the agreed scope, runs experiments, tests changes and documents limitations. |

I carry the findings between the two assistants. A brief states the question we need to answer. A journal records the work. The product tracker distinguishes what works technically, what has been merged and what I have personally approved.

## Inside a session

```mermaid
flowchart TD
    A["ChatGPT proposes a priority"] --> B["I set the goal and criteria"]
    B --> C["Claude prepares trials and checks"]
    C --> D["I compare the results"]
    D --> E["ChatGPT reviews discrepancies and limitations"]
    E --> F{"My decision"}
    F -->|Useful gain| G["Accept the change"]
    F -->|Specific doubt| H["Request a check"]
    H --> C
    F -->|Limited benefit| I["Keep the current version"]
    G --> J["Record the decision and close the session"]
    I --> J
```

I want to be able to say “we could try…” without triggering a development task. For example, I thought some lines on a cat’s muzzle looked too harsh. We recorded the idea of softening them. First, I want to find out how easily I can fix the drawing with the existing editor.

## Why I turned down 127 extra regions

Claude prepared two versions of four illustrations. I compared them without knowing which was which. In close-ups I often liked the sharper folds in a garment. At page scale I saw no advantage. And the cat still had no recognizable mouth.

Reviewing the results with ChatGPT, I weighed the gain against the work involved. The more detailed version added 127 regions across the four illustrations. The number of labels that needed a line pointing to their region rose from 14 to 32. I kept the original layout and chose to evaluate an existing alternative, the finishing layer.

This is the part I enjoy most. I can start with a simple observation like “the cat’s mouth is missing,” compare two ways to address it and go back to the drawing to decide. This time a few finishing strokes brought back the line of the hooded character’s mouth and defined the cat’s muzzle. I still need to try those strokes with a brush.

---

Next → [Visual studies](etudes.en.md)
