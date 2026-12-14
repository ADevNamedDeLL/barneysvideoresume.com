![Barney Stinson's Video Resume — Website](images/site.png)

# Barney Stinson's Video Resume

Archived website reconstruction based on the January 26, 2018 Wayback Machine capture.

**Click <a href="https://adevnameddell.github.io/barneysvideoresume.com" target="_blank" rel="noopener noreferrer">here</a> to see the site online**

## Project files

- `index.html` — Main landing page.
- `style.css` — Page styling, including the non-repeating background image.
- `resume_info.htm` — Video resume page with both quality options embedded in HTML video players.
- `images/to_use/` — Original background, title, and sponsor images.
- `video/` — Browser-ready MP4 versions of the two archived videos.
- `preservation/original-extraction/` — Original extracted HTML, image assets, and MOV video files.

## Changes made

- Set the background image to display once, centered at the top, instead of tiling.
- Replaced the video download links with embedded video players, so visitors can play either version on the page.
- Remuxed the original H.264/AAC MOV files into MP4 containers for broader browser playback compatibility. The original MOV files remain in the preservation directory.
- Kept the original page content and visual assets.

## Or Run locally

Open a terminal in this folder and run:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Preservation notice

This is an unofficial archival and educational reconstruction. It is not affiliated with, endorsed by, or sponsored by the original website, its creators, or any associated rights holders. Original names, characters, logos, images, video, and other content remain the property of their respective owners. Site design and content credit in the recovered source is attributed to Aaron Drake.
