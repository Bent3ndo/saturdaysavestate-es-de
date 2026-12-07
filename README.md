# Saturday Save State for ES-DE

A loud, sugar-rush 90s theme: sprinkle-confetti backgrounds, tilted Memphis panels, chunky italic type and big outlined release years.

## Install

1. Copy the `saturdaysavestate-es-de` folder into your ES-DE themes folder:
   - Windows / Linux / macOS: `ES-DE/themes/`
   - Android: `ES-DE/themes/` on your chosen storage
2. Restart ES-DE, open **Main Menu → UI Settings → Theme** and pick **Saturday Save State**.

## Options (UI Settings)

**Theme variant:** 28 layouts. Each name reads **Systems screen - Games screen**, and every systems screen comes with every games screen.

Systems screens:

- **Menu**: the big triangle logo with a tilted menu panel of system names.
- **Cards**: a carousel of console cards, with the system name and game count below.
- **Card Grid**: a grid of console cards, like a TV listings page.
- **Hero**: a system list on the left, the selected console on a sunburst, and a facts card (maker, type, year, media).

Games screens:

- **Track List**: a CD case holding the cover, a mini TV with the video, and a list with the description.
- **Cover Flow**: a carousel of box art with the title banner and the release year in big outlined digits.
- **Gallery**: a grid of framed box art beside an info card.
- **Cover List**: large box art with a list, metadata and description.
- **Comic Strip**: the miximage in a comic panel, the description in a speech bubble, and info chips.
- **TV & Marquee**: the screenshot or video on a 90s TV, the marquee logo above, and a list beside.
- **Basic List**: a large list with a small framed cover.

Layouts that need artwork switch to Basic List for systems that don't have it: Cover Flow, Gallery and Cover List need covers, Comic Strip needs miximages or screenshots, and TV & Marquee needs screenshots or title screens.

**Colour scheme:** Sprinkles (white), Poolside (teal zigzags), Memphis (squiggles), After Dark (navy neon)

**Transitions:** Saturday Save State (instant when switching systems, a fade between the system and game screens) or Instant

## Box shapes

In Track List, Cover List and Basic List the box art is framed by an ink outline and a hard ink shadow that follow the art's own shape, so landscape, tall, square and 3D box scans all fit, including mixed systems in Favourites and other collections. In Gallery each system's frame is shaped like its usual box (landscape for SNES and N64, tall keep-cases for Mega Drive, NES, PS2, GameCube and Wii, jewel cases for PlayStation and CD systems, near-square for Game Boy and Dreamcast, slim for PSP and Vita), following Pocket Pop's frames. Each frame is its own image in `assets/grid/sys/`, named after the system; systems without one use the default frame.

The game count sits on a pink tag beside the status icons at the top right, so it never collides with the button help bar.

## System art

The systems screens show a card for each system (`art/cards/`). 170 systems and collections use FlatUX icons by baxysquare (libretro RetroArch assets, CC BY 4.0), 3 use KyleBing's console icons (CC BY 4.0), and 40 use Pocket Pop's pixel-art hardware. All are shown as stickers with a crisp white border, ink outline and hard shadow. The Track List system screen shows the same hardware as a sticker above the menu (`art/hero/`). 216 systems and collections are covered, and any system without art uses `default.png`. To swap a card, replace `art/cards/<system>.png`, keeping the 600 × 440 size.

This art is a placeholder until the final art style is decided.

## Notes

- Aspect ratios: 16:9, 16:10, 21:9, 19.5:9, 4:3, 5:4, 8:7 and 1:1, the same set as Pocket Pop. Layouts are drawn at 16:9 and re-laid out for each ratio at full height, so nothing is stretched. On wide screens the carousels use the extra width. On narrower screens the layout shrinks to fit the width, and the grid and carousels keep larger items by showing fewer of them.
- Text outlines are built from stacked copies of each text element, because ES-DE text has no stroke.

## Credits and licences

- The artwork in `assets/` was made for this theme.
- The system pictures in `art/` come from Pocket Pop by Ben Dawson (CC BY-NC-SA 4.0), see CREDITS.md. Because of that, the theme as a whole is shared under CC BY-NC-SA 4.0.
- The fonts are Montserrat and Archivo Black, both under the SIL Open Font License. The licence files are in `fonts/`.
