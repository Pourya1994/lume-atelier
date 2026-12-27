# Asset Credits and Image Sources

The current HTML uses remote Pexels images. Pexels source pages label these assets as available for free download at the time checked. Review the current Pexels license and the photographer's page before publication; keep this record with the project.

| Placement | Photographer / creator | Source page | File ID |
|---|---|---|---:|
| Hero background | Gustavo Galeano Maz | https://www.pexels.com/photo/exterior-of-a-modern-villa-13752348/ | 13752348 |
| Studio interior | Griselda Belba | https://www.pexels.com/photo/cozy-modern-living-room-interior-design-34857065/ | 34857065 |
| Project — House No. 08 | alleksana | https://www.pexels.com/photo/modern-house-facade-10610731/ | 10610731 |
| Project — The Still House | Bilal Mansuri | https://www.pexels.com/photo/a-facade-of-a-home-13041126/ | 13041126 |
| Project — Villa Sol | aksinfo7 universe | https://www.pexels.com/photo/modern-luxury-villa-with-pool-exterior-at-twilight-30781823/ | 30781823 |
| Project — Maison L | dada_design | https://www.pexels.com/photo/minimal-interior-design-of-a-living-room-12289395/ | 12289395 |
| Testimonial section background | Pușcaș Adryan | https://www.pexels.com/photo/modern-minimalist-living-room-interior-design-35566560/ | 35566560 |

## Local asset migration

For a self-contained release, download the selected full-size images from the source pages, save them in `assets/images/`, and update the corresponding `src` and `background-image` URLs. Prefer appropriately sized AVIF/WebP derivatives where practical, while keeping a fallback if needed. Do not merely rename JPEG files to `.webp`; convert them with an image tool.

## Typography resources

- Cormorant Garamond — [Google Fonts](https://fonts.google.com/specimen/Cormorant+Garamond)
- DM Sans — [Google Fonts](https://fonts.google.com/specimen/DM+Sans)

Both font families are loaded remotely by the HTML document. The CSS defines local fallback font stacks; no font files are bundled with this project. Review the current family terms before downloading or redistributing font files.
