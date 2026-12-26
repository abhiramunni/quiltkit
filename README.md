# QuiltKit — Patchwork, Planned Square by Square

A free, single-file web app for designing a patchwork quilt and buying exactly enough fabric: paint squares on a grid, get per-colour metres, backing, batting, binding and an honest cost estimate.

**Live:** https://abhiramunni.github.io/quiltkit/

## What it does
- **Design studio** — tap-to-paint grid (4–14 across, 4–16 down, 3–10 inch finished squares), 6 warm fabrics (terracotta, cream, amber, bronze, rust, sand), 6 one-tap patterns (Checkerboard, Rail stripes, Diagonal, Diamond, Scrappy mix, Border frame), 5 size presets (baby to double, plus cushion), fill / rotate / swap light-and-dark.
- **Cutting ticket** — finished size, cut size (finished + ½ inch for the ¼-inch seam allowance), total squares, squares and metres per colour, backing/batting size, binding strips, estimated total. Copyable as a shopping list.
- **Fabric & cost** — worked out for 42-inch-wide quilting cotton: squares per strip, strips per colour, metres rounded up to the nearest 10 cm, editable fabric and batting prices (₹), backing and batting sized 4 inches bigger all round, binding with 12 inches added for joins and corners.
- **Saved designs** — kept on-device (localStorage), with two samples, one-tap load/delete and mini previews.
- **Make-it checklist** — 9 steps in the honest order, progress remembered.
- **Troubleshooter, quiz, guides** — 6 wobbly-quilt fixes, a 6-question seam-allowance quiz with saved best score, 6 plain-language guides, 3-step onboarding coach, cinematic patchwork intro (tap to skip, quick on return), two-tap erase.

## Hand-checked examples
- Default throw (8 × 10 squares, 6 in finished, checkerboard): finished **48 × 60 in**, cut squares at **6.5 in**, 80 squares, 40 terracotta + 40 cream. Each 6.5 in strip across 42 in fabric gives 6 squares, so 7 strips per colour = 45.5 in = **buy 1.2 m each (2.4 m top fabric)**.
- Backing/batting **56 × 68 in**, buy **1.8 m** each. Binding: perimeter 216 in + 12 in joins = 228 in, so **6 strips** of 2.5 in, buy **0.4 m**.
- Cost at ₹450/m fabric and ₹350/m batting: top ₹1,080 + backing ₹810 + batting ₹630 + binding ₹180 = **₹2,700**.

## How the maths works
Cut size = finished square + 0.5 in (¼ in seam each side). Squares per strip = floor(42 ÷ cut size). Strips = ceil(squares ÷ squares-per-strip). Metres to buy = strips × cut size, converted and rounded up to the nearest 0.1 m. Backing/batting = finished size + 8 in in each dimension. Binding strips = ceil((perimeter + 12) ÷ 40).

## Tech
One self-contained `index.html` (no backend, no signup, localStorage only), Fraunces + Inter, warm editorial palette (ivory paper, espresso ink, terracotta/amber/bronze), AI-generated photography with slow Ken Burns drift. QA: 50/50 headless jsdom assertions, `node --check` clean, zero uncaught JS errors.

## Licence
MIT — see `LICENSE`.
