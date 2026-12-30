[Contents](README.en.md) · [The product](projet.en.md) · [Visual studies](etudes.en.md) · [Français](methode.md)

# From Praxora to Adelarts · How I lead development with AI

At one point, I couldn’t keep up with my own ideas. I’d start the day with a clear priority, open the latest drawing from Adelarts and spot three more things to try. Afraid I’d forget one, I’d bring them all up with Claude straight away.

Claude would advise me on how to approach them. But by sharing every thought as it occurred to me, I sometimes made thinking out loud sound like an instruction. As we kept changing direction, I was losing sight of the question we’d set out to answer.

That’s why I brought ChatGPT into the day-to-day management of Adelarts. **I needed a way to keep an idea without making it the project’s next priority.**

## What I learned on Praxora

On [Praxora](https://github.com/romainPerso/praxora-public/blob/main/methode/travailler-avec-l-ia.md), I already worked with Claude on architecture, development and testing. Issues, a decision log and a session journal helped me trace what we’d decided and why. I also asked ChatGPT for a second opinion on major audits.

I brought those habits to Adelarts. I could look up a past decision, but I still had to sort through all the possible next steps. When several changes were already waiting for my review, did it make sense to start another one?

## Who keeps track of the bigger picture?

I gave ChatGPT the role of **Product Manager**. Before each session, it reviews the previous findings, open questions and ideas we’ve set aside. It recommends one priority and explains what we should be able to decide by the end of the session. I can challenge that recommendation before committing to it.

**Claude, acting as Lead Developer**, chooses how to tackle the problem. It can challenge an approach, suggest a simpler experiment or flag that we’re drifting away from the goal. It runs the trials and documents what didn’t work as well as what did.

**I own product direction and artistic judgment.** I approve the goal, try the tools and compare the drawings. It’s my call whether an improvement is worth the extra work it asks of the painter.

## What happens when I have an idea mid-session?

```mermaid
flowchart TD
    A["I suggest an idea"] --> B{"Does it help answer the current question?"}
    B -->|Yes| C["Claude assesses its value for the trial"]
    B -->|No| D["We record it for later"]
    C --> E["I evaluate the session’s results"]
    D --> E
    E --> F["ChatGPT revisits priorities and deferred ideas"]
    F --> G["I choose the next priority"]
```

What I enjoy most about this change is being able to think out loud again. I know where to find my ideas and I can finish the comparison in front of me. Sometimes the outcome of a session is a decision to keep what we already have.

## The case of the cat’s missing mouth

| Original image | Without the finishing layer | With the finishing layer |
|:---:|:---:|:---:|
| ![Tabby cat with a distinct mouth below its nose](visuels/chat-source.jpg) | ![The nose is visible but the mouth blends into the fur](visuels/chat-sans.jpg) | ![A stroke defines the mouth and highlights return to the eyes](visuels/chat-avec.jpg) |

*Look just below the nose. In the middle, the mouth has disappeared. On the right, a single stroke brings it back. Both versions use the same regions and palette.*

Before trying this layer, we wanted to know whether smaller labels would let us keep more detail. Claude prepared two versions of four drawings. In nine of twelve close-ups I preferred the more detailed version. The folds in a garment, for instance, looked sharper.

Reviewing the findings with ChatGPT brought me back to what had bothered me in the first place. **The cat still had no recognizable mouth.** The new version would have asked the painter to fill in 127 extra regions across the four drawings without solving that problem.

I kept the existing layout. For the next session we revisited a tool that was still waiting for my review, the finishing layer. This time we had a specific question. Could a few final strokes bring back the cat’s expression?

On screen, yes. I immediately had an idea for blending those strokes into the fur. We wrote it down. **First, I’ll use the next session to see whether I can get the result I want with the editor I already have.**

---

Next → [Visual studies](etudes.en.md)
