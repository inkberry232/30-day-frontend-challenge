# Day 10: Introduction to CSS

The CV is styled with `css/style.css`, linked from all three pages.

## Selectors used

- Element selectors style `body`, `h1`, `p`, and `a`.
- The group `h1, h2, h3` gives headings a shared color.
- `.card` styles each content section.
- `#main-title` styles the home page heading.
- `nav a` styles links inside navigation.

## Three ways to add CSS

An inline style goes on an element, for example `<p style="color: red;">Text</p>`. An internal stylesheet goes in a `<style>` element in the head. The final pages use the external stylesheet linked with `<link rel="stylesheet" href="css/style.css">`. Pages inside `pages` use `../css/style.css`.

## Inspect in DevTools

Open `index.html` with Live Server, press F12, and select the heading. In the Styles pane, untick `text-transform` under `#main-title` to see the change. Refresh to restore the stylesheet.

The screenshot is in `screenshots/day-10-desktop.png`.
