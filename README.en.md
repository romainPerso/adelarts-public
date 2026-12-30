# Adelarts · From image to paintbrush

**Romain Moussac** · Senior full-stack developer specializing in front-end engineering · [Français](README.md) · [Background and Praxora](https://github.com/romainPerso/praxora-public)

I’m building a Python engine that turns images into vector paint-by-number patterns. A region has to preserve a meaningful color, fit a brush and carry a label that can be read and painted over.

![Source, first rendering and revised rendering. The blonde hair on the right is distinct from the forehead again](visuels/palette.jpg)

*Left to right, the source and two A4 renderings. Both use 24 colors and 301 regions. Restoring the blonde hair cost one shade of green on the skewer.*

## How I work with AI

I set acceptance criteria and make the final visual and product decisions. Claude Code implements changes and runs local tests. I use ChatGPT to challenge assumptions and review evidence before merging.

In a group portrait, ChatGPT flagged two identical RGB values among three reserved colors. I asked Claude Code to check whether rounding explained the duplicate. It reproduced a bug on a striped region whose average color was selected twice and added a regression test. The portrait went from 23 to 24 distinct colors. The hair still looked off, so I kept color fidelity open as a separate issue.

## A usability decision that changed my mind

I expected lowercase letters to save space. We compared three labeling systems on the same 3,736 regions across eight A4 drawings.

| Label set | Labels outside the region | Inside labels meeting the calculated 1.8 mm height threshold |
|---|---:|---:|
| Numbers 1–24 | 95 | 2,071 |
| Digits and lowercase | 23 | 2,043 |
| Digits, capitals, + and # | 27 | 2,420 |

Lowercase saved just four placements. With capitals, 377 more labels reached the height threshold. I picked capitals for further testing. Physical readability still needs verification.

![Pattern and legend prototypes using numbers, capitals and lowercase letters](visuels/reperes.jpg)

## Why I rejected 127 extra regions

Narrower labels also let the engine preserve smaller shapes. In a blind comparison of four drawings, I rated the full images equally and preferred the more detailed rendering in nine of twelve close-ups. But external labels increased from 14 to 32. The extra regions brought back a crease in a coat while the cat’s mouth remained hard to distinguish. I kept the original segmentation.

```mermaid
flowchart TD
    A["Source image"] --> B["Subject and detail detection"]
    B --> C["Palette optimization in OKLab"]
    C --> D["Segmentation and vector outlines"]
    D --> E["Label placement and physical size checks"]
    E --> F["PDF pattern and guide"]
    D --> G["Optional finishing layer"]
```

**December 2026 · In development.** The new labels are experimental. A first brush test on a commercial coloring page informed the next round of print testing. The engine source remains private.
