# duplicate-pro-app

Download page for **Duplicate Pro** (a Premiere Pro panel that duplicates the
selected sequence N times with numbered names), to be served by GitHub Pages
at https://tlatvys-ac.github.io/duplicate-pro-app/. Releases on this repo
carry the download: `DuplicatePro_v<v>.zxp`, one file for Mac and Windows,
built in the DuplicatePro repo by `build/package-release.sh`.

Built to the shared download-site rules (reference:
`refractlab-app/index.html`; the closest siblings are `slots-app` and
`cursor-time-app`).

## Images

- `logo.svg`: the panel's own mark (two offset rounded squares with a "+"),
  copied from the header of `DuplicatePro/extension/client/index.html`.
  `favicon.svg` is the same mark on a panel-grey (#232323) tile; the PNG
  icons are Chrome renders of the SVGs and `favicon.ico` is made from the
  32 px PNG with ffmpeg. No brand kit exists; the page wordmark is plain
  text.
- Everything else is rendered in headless Chrome from the REAL panel (the
  `DuplicatePro` checkout next to this one): `scene.html` loads
  `extension/client/index.html` (its own main.js, style.css and
  lib/naming.js) in an iframe with only the host stubbed. `DUP_probe`
  answers with a sample project (an ad campaign, `SpringPromo_30s` /
  `_15s` / `_06s` cutdowns in `Spring Promo/Cutdowns`) and selection;
  `DUP_duplicate` answers with the names the panel sent and adds them to
  the project, so the panel's next poll sees them. The project bin in the
  hero and share image is an original, minimal drawing (not Premiere's
  Project panel art). `close-tokens` uses `{date}`, so it shows the render
  day's date.
- Recipe (`tools/shots/`):
  1. From `~/Documents/GitHub`: `python3 -m http.server 7498 --bind 127.0.0.1`
  2. Headless Chrome: `--headless=new --remote-debugging-port=9411 --user-data-dir=/tmp/dup-chrome-profile`
     (other ports: set `HTTP=` and `CDP=` for render.mjs)
  3. `cd tools/shots`, render into `/tmp/dup-shots/final/` (one at a time:
     the scenes share localStorage):
     - hero loop (8 s): `node render.mjs hero 756 548 /tmp/frames --frames 30`, then
       `ffmpeg -framerate 30 -i /tmp/frames/f%04d.png -c:v libx264 -crf 22 -preset slow -pix_fmt yuv420p -movflags +faststart -an hero.mp4`;
       poster: `T=7.0 node render.mjs hero 756 548 hero-poster.png`
     - panel: `node render.mjs panel-template|panel-continue|panel-newbin 300 680 <name>.png`
     - close-ups: `DPR=3 node render.mjs close-source|close-tokens|close-warn 300 680 /tmp/<name>@3.png`, then crop
       900x570 with ffmpeg (`crop=900:570:0:Y`, Y = 111 / 627 / 1356)
     - share image: `DPR=1 node render.mjs og 1200 630 og.png`
     - icons: `TRANSPARENT=1 DPR=1 node render.mjs icon 32 32 favicon-32.png`;
       `DPR=1 node render.mjs "icon&src=logo.svg&bg=%23232323&pad=22" 180 180 apple-touch-icon.png`
  4. `./encode.sh /tmp/dup-shots/final` writes `images/`: AVIF via
     `avifenc -q 75 -s 4 -y 420 --cicp 1/13/1 -r full`, plus the smaller of
     JPEG q85 / PNG as the fallback (PNG for all of these, so the committed
     PNGs are the lossless originals).
