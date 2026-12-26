# Banner template

Use the approved [profile banner](../assets/banner.png) as the visual master for future project banners.

## Shared design

- Wide 3:1 canvas.
- Black and charcoal background with subtle diagonal planes.
- Restrained red accents, approximately `#ed3348`, with white titles and light-gray labels.
- Hoodie mascot with red Santa hat on the left, matching the master image.
- Large clean sans-serif title on the right, with a red double slash accent.
- Three small, equally sized red outline icons and labels on one baseline.
- Frameless labels: no capsules, pill outlines, panels, or drop shadows.
- Generous spacing and comfortable margins at every edge.

## Project adaptation

1. Use the existing master banner as the image-edit reference.
2. Replace `sloppatore` with the project name. If the title is longer, reduce its size to preserve margins.
3. Keep `Developer`, `AI`, and `Tools` unless the project needs different labels. Describe actual project features only.
4. Preserve the mascot, background, colors, icon scale, and overall composition.
5. Save a new image instead of overwriting the master.
6. Review the preview before publishing.

## Reusable image prompt

> Use the supplied sloppatore banner as the master template. Replace only the large title with "{PROJECT_NAME}" and the three labels with "{LABEL_1}", "{LABEL_2}", and "{LABEL_3}". Use relevant red outline icons, all with the same small visual size and thin stroke, aligned on one baseline. Preserve the left-side hoodie mascot, red Santa hat, expression, minimal charcoal diagonal background, red double slash, white sans-serif typography, generous negative space, and 3:1 aspect ratio. Keep labels frameless: no boxes, borders, capsules, panels, or shadows. Do not introduce extra words or unsupported feature claims. Return the banner asset only.

## README placement

```html
<p align="center">
  <img src="assets/banner.png" alt="Project name — short description" width="100%" />
</p>
```
