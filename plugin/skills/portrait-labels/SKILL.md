---
name: portrait-labels
description: Print a portrait label, with the text turned to run along the roll instead of across it. The user gives the target width (how much paper feeds out); the height is at most the width of the loaded roll. Every line goes on the one label, in the largest size that fits. TRIGGER when the user asks for a portrait, horizontal, sideways, lengthwise, landscape or rotated label, a long or wide label, a banner or strip, a shelf or bin label longer than the roll is wide, or gives a label width bigger than the roll.
allowed-tools: Bash(print-to-thermal *)
---

# Portrait labels

The text runs along the roll, so the label can be any width while its height
is limited by the roll. Use the `thermal` skill for printer setup, the job
format, `preview` and `print`. For folder tabs, use `folder-labels`.

## 1. Get the sizes

- **Target width W** is the length of paper that feeds out, and the direction
  the text reads. The user must give it. If they haven't, ask; never pick one.
  Convert inches to mm (× 25.4).
- **Height H** is the loaded roll's width. Printing covers `print_dots /
  dots_per_mm` of it, 72mm on an 80mm roll. If the user wants a taller label,
  say it can't be done on this roll. If they want a shorter one, cap the text
  (step 3) and tell them to trim the piece.

Run `print-to-thermal stocks` for the `loaded` roll, `print_dots`,
`dots_per_mm`, `line_dots` and `dead_zone_mm`. A label that must stick needs
an `adhesive` roll. Name the `stock` in the job.

## 2. Work out the block length

The printer always feeds blank paper before it cuts, and W includes it:

- `feed = 3 × line_dots / dots_per_mm` (11.25mm on most 80mm printers)
- `lead = max(feed − dead_zone_mm, 0)`, blank paper that centres the text
- `length = W − dead_zone_mm − lead − feed`

If `length` is under 10mm, or the text comes out too small, drop the lead:
`length = W − dead_zone_mm − feed`. The text then sits off-centre, so say so.
If that is still under 10mm, W is too short for this printer. Never lower
`feed`: a shorter feed cuts into the text.

## 3. Compose

For W = 100mm on an 80mm roll with no dead zone:

```json
{ "stock": "label-80-adhesive", "blocks": [
  { "type": "space", "mm": 11.25 },
  { "type": "portrait", "text": "FLOUR\nBest by 2027", "length": 77.5 }
] }
```

- One `portrait` block is one label. Each `\n` starts a new line below the
  last. For several labels, put a `cut` block between them and repeat the
  `space`.
- The text is never wrapped for you. All lines share one size, set by the
  longest line or by the number of lines. When the text is long, preview it
  with one, two and three lines and keep the split with the largest capitals.
- `height` caps the capitals in mm. For a label only H mm tall with n lines,
  use `height = 0.7 × (H − 4) / n`.
- `align` moves lines along the width: `left` is where the text starts.

## 4. Preview, then print

`print-to-thermal preview` shows the capital height and the piece's length.
Check that the length (plus `dead_zone_mm`) equals W, and fix every
`warning:`. Tell the user the text size and the split you chose.

The first time, print one label and have the user measure it. If it is longer
than W by d mm, run `print-to-thermal set dead_zone_mm <current + d>` and work
the length out again.
