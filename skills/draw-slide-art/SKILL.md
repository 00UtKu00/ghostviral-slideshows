---
name: draw-slide-art
description: Draw pixel art, a diagram, a map or an illustration for a GhostViral slideshow slide with code. Use when the user wants pixel art slides, a drawn cover, or an illustrated carousel instead of stock photos.
---

# Draw a slide's picture

`draw_slide` runs a Canvas 2D program you write and uses the result as one slide's picture. No image model is involved.

1. Call `get_drawing_guide` once and read it.
2. Decide on one clear subject per slide and one palette of 8 to 14 colours for the whole slideshow, so the slides look like a set.
3. Write the program. For pixel art, start with `const P = s.pixels(ctx, { cols: 180 });` and use only that painter.
   - Fill the whole canvas: background, middle ground, subject, then small details.
   - Make the subject at least a third of the frame, with a dark outline and a lighter side.
   - Leave words out of the drawing. The template puts the slide's text over it, so keep the subject away from the text.
4. Call `draw_slide` without `save` and look at the preview. Fix empty areas, shapes that cannot be recognised and low contrast. Repeat until it looks designed.
5. Call `draw_slide` with `save: true`. Look at the finished slide and check that the text is readable over the picture.

If the tool says the template has no picture on each slide, tell the user and offer a new slideshow with a photo template. A new slideshow uses credits.
