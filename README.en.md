# Adelarts · From image to paintbrush

**Romain Moussac** · Senior full-stack developer specializing in front-end engineering · [Français](README.md) · [Background and Praxora](https://github.com/romainPerso/praxora-public)

In **paint by numbers**, you fill in an outline using a color key. Each number stands for one color. Here, **14** is the blonde hair and **13** is the skin.

| Printable pattern · close-up | Color preview |
|:---:|:---:|
| ![The forehead is marked 13 and the fringe 14](visuels/zoom1.png) | ![The same face with blonde hair and turquoise eyes](visuels/zoom2.png) |

[View the full A4 pattern](visuels/page1.png) · [View the full 24-color preview](visuels/page2.png)

## What I want people to be able to do

I’m building a Python tool that turns an illustration into a PDF pattern people can print at home. I want painters to recognize an expression at page scale and still be able to paint the small details that bring it to life.

Look for the tiny blue **1** near the mouth. It points to the thin white strip in the smile. The strip is too narrow to hold a number, so the painter has to follow a line. Each extra callout adds a little reading effort across the page.

## Which details should survive?

In my early experiments I used AI to explore two questions. What stands out from the background? Which details could change the character’s expression if they disappeared?

| Illustration | Estimated depth | Areas of interest |
|:---:|:---:|:---:|
| ![A character in a blue jacket on a neon-lit street](visuels/portrait.jpg) | ![A light silhouette stands out against the street](visuels/profondeur.jpg) | ![The face, eyes and mouth stand out within the silhouette](visuels/attention.jpg) |

The middle view separates the character from the street. Inside the hood, everything is white. The view on the right picks out the eyes and mouth. **Depth alone cannot tell me what matters visually.** These studies helped me decide what to look for when reviewing patterns.

## How I work with AI

I set the goal and choose examples that will reveal whether a change works. I delegate implementation and testing to a coding assistant. I ask a second assistant to challenge the results and flag inconsistencies. I compare the alternatives and decide what to merge.

```mermaid
flowchart TD
    A["I define the expected outcome"] --> B["AI-assisted development and testing"]
    B --> C["I compare visuals and measurements with a second opinion"]
    C --> D{"Is the improvement visible and useful?"}
    D -->|Yes| E["I approve the change"]
    D -->|Defect| F["Reproduce the issue and add a regression test"]
    F --> C
    D -->|Limited benefit| G["I keep the previous version"]
```

## Three decisions from review

### 1 · Bring back the blonde hair within the same palette budget

Back to the opening portrait. In the center panel, the hair of the character on the right blends into her forehead. I asked for the distinction to be restored within the same 24-color limit.

![Source illustration, initial version and revised version](visuels/palette.jpg)

*On the right, the blonde hair is back. The skewer on the left loses a shade of green. Both patterns have 301 regions.*

On another portrait, an AI-assisted review flagged a duplicate color. I asked for a reproduction and a regression test. The pattern went from 23 to 24 distinct colors. The blonde hair still looked off. Palette correctness and visual fidelity needed separate checks.

### 2 · Reconsider my preference for lowercase letters

I expected lowercase letters to fit better. We compared three labeling systems across the same **3,736 regions in eight A4 designs**.

![Numbers, uppercase and lowercase letters compared on patterns and color keys](visuels/reperes.jpg)

| Labels tested | External callouts | Internal labels meeting the target height |
|---|---:|---:|
| Numbers from 1 to 24 | 95 | 2,071 |
| Digits and lowercase letters | **23** | 2,043 |
| Digits, uppercase letters and symbols | 27 | **2,420** |

I chose uppercase letters for further testing. Compared with lowercase, they cost four extra callouts while 377 more labels met the target height. Readability on paper still needs testing.

### 3 · Turn down 127 extra regions

In a blind comparison of four designs, I preferred the more detailed version in nine out of twelve close-ups. At page scale, the two versions looked equally good to me.

External callouts rose from 14 to 32. The folds in a garment looked sharper, yet the cat’s mouth was still hard to see. **I kept the existing pattern.** I would have accepted the extra brushwork to bring back an expression.

## Picking up a brush

While waiting to test Adelarts prints, I tried acrylics on a page from a commercial coloring book. After two coats of yellow, the numbers still showed through. White covered them better. My next print tests need to check both readability before painting and coverage once the paint dries.

**December 2026 · Prototype in development.** The color previews are digital. Home printing and painting trials on Adelarts patterns are still ahead.
