[Contents](README.en.md) · [The product](projet.en.md) · [Working with AI](methode.en.md) · [Français](etudes.md)

# From early experiments to pattern design

I’m building the engine that turns illustrations into PDF patterns in Python. Before deciding which outlines to simplify, I wanted to see what image analysis could tell us about the subject.

## Which details should survive?

In my early experiments I used AI to explore two questions. What stands out from the background? Which details could change the character’s expression if they disappeared?

| Illustration | Estimated depth | Areas of interest |
|:---:|:---:|:---:|
| ![A character in a blue jacket on a neon-lit street](visuels/portrait.jpg) | ![A light silhouette stands out against the street](visuels/profondeur.jpg) | ![The face, eyes and mouth stand out within the silhouette](visuels/attention.jpg) |

The middle view separates the character from the street. Inside the hood, everything is white. The view on the right picks out the eyes and mouth. **Depth alone cannot tell me what matters visually.** These studies helped me decide what to look for when reviewing patterns.

## Two decisions from review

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

---

[Contents](README.en.md) · [Working with AI](methode.en.md)
