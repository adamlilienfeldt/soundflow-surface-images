# SoundFlow surface images

Placeholder images for SoundFlow surfaces: each surface shows its image
until its lifecycle draws the surface. Each is a screenshot of the surface
itself, at twice its canvas size. Linked from the surfaces' Image objects
by their raw URL:

    https://raw.githubusercontent.com/adamlilienfeldt/soundflow-surface-images/main/<name>.png?v=<n>

| Image | Surface | Canvas |
|---|---|---|
| `console.png` | Console | 1366 × 1024 |
| `console-mini.png` | Console mini | 236 × 748 |
| `markers-settings.png` | Marker settings | 880 × 760 |
| `groups.png` | Groups | 300 × 660 |

Deck key images (a key's `iconUrl`, 144 × 144):

| Image | Key |
|---|---|
| `groups-surface-key.png` | Groups deck: SURFACE (opens the Groups surface) |

Keep file names stable: the surfaces link to them. SoundFlow caches an
image by its URL, so the surfaces link with a version (`<name>.png?v=2`):
raise it in the Surface Editor when an image changes.
