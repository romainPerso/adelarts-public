# Adelarts · From image to paintbrush

**Romain Moussac** · Senior full-stack developer specializing in front-end engineering · [Français](README.md) · [Background and Praxora](https://github.com/romainPerso/praxora-public)

## How does paint by numbers work?

You start with a printable drawing called a **pattern**. Outlines divide it into numbered areas. Each number corresponds to a shade in the **color key**, which lists the paints to prepare.

On this portrait, you could start with **14**. Find the blonde shade in the key and fill every area marked 14. Switch to **13** for the skin. Little by little, the numbers disappear under the paint and a face takes shape.

| Printable pattern · close-up | Color preview |
|:---:|:---:|
| ![The forehead is marked 13 and the fringe 14](visuels/zoom1.png) | ![The same face with blonde hair and turquoise eyes](visuels/zoom2.png) |

[View the full A4 pattern](visuels/page1.png) · [View the full 24-color preview](visuels/page2.png)

## What makes a good Adelarts pattern?

I want people to enjoy painting a picture that looks like the illustration they chose, using the paints they have and the time they want to spend. That leaves me with three design questions.

### Is it comfortable to paint?

On a screen, you can zoom in on an eye as much as you like. On an A4 sheet, the white of the eye, the iris and the pupil may all have to fit within a few millimeters. Each area needs to be easy to find, wide enough for a brush tip and clearly separated from its neighbors.

Look for the tiny blue **1** near the mouth above. It points to the thin white strip in the smile. There’s no room for a number inside, so a line connects it to a label nearby. Following one line is easy. Follow dozens of them and you spend part of your painting session deciphering the drawing.

### What makes the subject recognizable?

Enlarging small areas or combining them makes painting easier. But what happens if the white strip in the smile disappears? Saving a few brushstrokes can change the character’s expression.

Painting every subtle shift of blue in a sky, on the other hand, might take a lot of patience for a difference you can barely see once the picture is on the wall. **I’d rather save the most precise brushwork for the details that make the subject recognizable.**

### How many pots of paint will it take?

Each extra shade may mean buying a pot or mixing a color. If the same mix appears in several places, you need to make enough or be able to match it next time. Few people have a whole shelf of paints to choose from.

A smaller palette cuts down on preparation. It also forces choices. In the [full illustration](visuels/page2.png), I can live with losing a shade of green on the skewer. If the blonde hair blends into the skin, the shape of the face changes.

**Palette size and painting difficulty are separate considerations.** A sky in six broad bands of color can be easier to paint than a hundred tiny patches of foliage in just two greens.

## Giving painters a choice before they print

My goal is to offer several versions of an illustration in a single PDF, each with its own preview and color key. A painter could compare **24 colors** with **36**, see what the extra twelve shades bring to the portrait and decide whether they’re worth preparing.

It also helps to see the pattern at print size. The preview shows what you can expect to achieve. The pattern shows the work it will take.

## From early experiments to pattern design

I’m building the engine that turns illustrations into PDF patterns in Python. Before deciding which outlines to simplify, I wanted to see what image analysis could tell us about the subject.

### Which details should survive?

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
