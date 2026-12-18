# Day 12: Colors, fonts, text and backgrounds

The CV uses Poppins for body text and Lora for headings, loaded from Google Fonts on all three pages.

## Palette

| Purpose | Color |
| --- | --- |
| Main | `#174a43` |
| Accent | `#a94718` |
| Text | `rgb(23, 43, 42)` |
| Light background | `hsl(215, 50%, 97%)` |
| White | `#ffffff` |

The hero background is a local SVG with `background-size: cover` and `background-position: center`.

## Contrast checks

WebAIM reported 13.8:1 for dark text on the light background, 10.0:1 for white on the main color, and 5.83:1 for the accent on white. Each passes AA for normal text.

Check the [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) for other color pairs. The screenshot is in `screenshots/day-12-desktop.png`.
