SCALE project page (offline copy)

Open index.html in a browser (double-click). Everything the page needs is in this folder:
  index.html        the page, with the episode data embedded so it also works when opened from disk
  ep_data.json      the same episode data as a separate file (used when the page is hosted on a web server)
  ep/s1, ep/s2      rollout videos (2560x1920, 62.5 fps, H.264), their posters and the gallery thumbnails, runs 1 and 2
  ep/teaser         the eight 960x720 clips at the top of the page

Fonts load from Google Fonts when online; offline the page falls back to system fonts.
To host it, upload the whole folder as is (e.g. GitHub Pages) and open index.html.
