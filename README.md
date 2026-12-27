# Tiramisu Recipe Adjuster

**Based on James Hoffmann’s original tiramisu recipe and calculator.** This tool adjusts his recipe to account for biscuit weight and gives more flexibility when the calculated amounts include part of an espresso shot or a yolk.

[Open the adjuster](https://tiramisu.joshmc.dev/)

## Original recipe and attribution

The recipe, preparation method and original calculator are James Hoffmann’s work:

- [Watch James Hoffmann’s original recipe video — The Ultimate Tiramisu Recipe](https://www.youtube.com/watch?v=o3AMALUTp8o)
- [Use James Hoffmann’s original tiramisu calculator](https://www.jameshoffmann.co.uk/tiramisu-calculator)

Use his video for the full preparation technique. This is an independent adjustment built on his recipe, with the changes described below.

## What this adjusts

- **Biscuit weight:** enter the weight of one biscuit and the quantity. Coffee grounds, finished coffee liquid and saline scale against a fixed reference of **8.34 g per biscuit**, using the reported measured average as the basis for the adjustment.
- **Cream quantities:** mascarpone, sugar and yolks retain James’s amounts per biscuit, regardless of biscuit weight.
- **Fractional espresso shots:** see the exact double-shot requirement and the percentage of the final shot. Choose to round down, round up, use the nearest whole shot, or measure out the exact espresso portion. Whole-shot rounding changes the nominal coffee strength while the finished liquid target stays fixed.
- **Fractional yolks:** see the decimal yolk count and a whole-yolk suggestion, then choose how to round it yourself.
- **Dilution:** espresso and water are shown separately. An optional liquid percentage lets you adjust the soak further; it changes liquid only, keeping the nominal grounds requirement fixed.

James’s original calculator rounds espresso shot fractions down below 0.4 and up at 0.4 or above. This adjuster makes the shot choices explicit; its nearest-whole option uses a 0.5 threshold and a minimum of one double shot. The yolk suggestion uses the nearest whole yolk, with halves rounding up and a minimum of one.

## Ratio basis

James’s original calculator uses, per biscuit: 4.5 g nominal grounds, 15 g finished coffee liquid, 20 g mascarpone, 4 g sugar, 0.25 yolk and 0.25 saline drop. The original calculator has no biscuit-weight input.

This adjustment calculates equivalent reference biscuits as `biscuit quantity × biscuit weight / 8.34`, then applies the original coffee and saline ratios to that value. Cream ingredients continue to use the actual biscuit count. Biscuit weight is a starting point for the coffee allowance; absorption and extraction still vary.

## Use offline

Open `index.html` in a browser. Calculator CSS and JavaScript are inline, with no build step or runtime dependency for the calculations. The page also loads the external analytics script described below; the calculator still works if that script is unavailable or the browser is offline. `tiramisu-calculator.html` is the identical standalone download. Both versions include recipe copying and printing to PDF, with credit to James and links to his original work.

GitHub Pages publishes the root `index.html` from `main`. Keep the two HTML files identical when making changes.

## Analytics

Both HTML files load [One Dollar Stats](https://onedollarstats.com/) using the
provider’s [standard installation snippet](https://docs.onedollarstats.com/installation):

```html
<script defer src="https://assets.onedollarstats.com/stonks.js"></script>
```

This is a third-party network dependency for usage analytics, separate from the
inline calculator. It loads from `assets.onedollarstats.com`; the provider’s
default collection endpoint is `collector.onedollarstats.com/events`. Page-view
collection uses the provider’s defaults; no custom events or form-value tracking
are configured by this project. The calculator works without analytics.

The page footer links to [One Dollar Stats’ privacy information](https://onedollarstats.com/privacy).
The analytics service and externally loaded script are not covered by this
project’s MIT license. To remove analytics, delete the script tag from both
HTML files and update the footer and this section.

Add `tiramisu.joshmc.dev` to your One Dollar Stats dashboard to receive its
analytics. No API key is embedded in this repository.

## License

The original code and documentation in this repository are available under the
[MIT License](LICENSE), copyright © 2026 Joshua McDonald. You may reuse, modify
and distribute them, including commercially, while retaining the copyright
and license notice.

This license does not grant rights to James Hoffmann’s original video, original
calculator, branding or other third-party material. Credit for his recipe and
original calculator remains with him; links above point to his original work.

Both standalone HTML files include the full MIT notice in their source so that
it travels with downloaded copies.
