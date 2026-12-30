[Contents](README.en.md) · [The product](projet.en.md) · [Working with AI](methode.en.md) · [Français](etudes.md)

# Mathematical precision and artistic judgment

Which change does more harm to a portrait? Shifting the color of a large patch of sky slightly, or erasing the tiny stroke that lifts the corner of a mouth?

Measured by area, the sky wins by a mile. Look at the face, though, and an entire smile may be gone. **Deciding what to measure is already an artistic choice.**

This is one of the challenges I enjoy most about Adelarts. Building the engine in Python means putting words to what I intuitively see in a picture, then working out which parts the software can check.

## How do I turn an expression into measurable criteria?

Take this hooded character. I want to preserve the intensity of his gaze and the seriousness of his expression. What gives me that impression? I look at the angle of the eyebrows, the contrast in the eyes and the curve of the mouth.

In my early AI experiments, I explored two ways of reading this illustration.

| Illustration | Estimated depth | Areas of interest |
|:---:|:---:|:---:|
| ![A character in a blue jacket on a neon-lit street](visuels/portrait.jpg) | ![A light silhouette stands out against the street](visuels/profondeur.jpg) | ![The face, eyes and mouth stand out within the silhouette](visuels/attention.jpg) |

The middle view separates the character from the street. Inside the hood, everything is white. The view on the right picks out the eyes and mouth. **Depth alone cannot tell me what matters visually.** These studies helped me decide what to look for when reviewing patterns.

I can now ask more precise questions. Can I still distinguish the iris from the pupil after reducing the palette? How much of the line of the mouth survives in the PDF? These checks give me clues about what changed. Then I look at the whole portrait at print size. Does the character still look at me the same way?

## When a useful rule erases an essential detail

On the [cat portrait](methode.en.md#the-case-of-the-cats-missing-mouth), I tapered the ends of the mouth to blend the line into the fur. A rule designed to prevent shapes too thin to paint erased most of my edit during export.

I had to decide where that rule belonged. I kept it for shapes the software proposes on its own. When I deliberately draw a fine tip by hand, I want it to survive in the pattern.

**Measurement became a way to protect an artistic choice.** The check now compares the outline in the PDF with my original stroke. I decide whether the mouth looks natural. Once I’ve made that call, the software can verify that it preserved my drawing.

## Two more trade-offs

### 1 · Bring back the blonde hair within the same palette budget

In the illustration on the [home page](README.en.md), two similar shades play very different roles. In the center panel, the hair of the character on the right blends into her forehead. I asked for the distinction to be restored within the same 24-color limit.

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

---

[Contents](README.en.md) · [Working with AI](methode.en.md)
