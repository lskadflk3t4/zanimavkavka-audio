# zanimavkavka-audio

Recordings and videos for **Language Drills** ([lskadflk3t4/zanimavkavka](https://github.com/lskadflk3t4/zanimavkavka)), kept in a
separate GitHub Pages site so the program's own site stays well under the 1 GB Pages limit.

Served at `https://lskadflk3t4.github.io/zanimavkavka-audio/` — the same web address as the program, so the program can
save these files for offline use and cut clips from them.

| Folder | What | Size |
|---|---|---|
| `audio-1` … `audio-8` | Chinese listenings, podcasts, stories, cards | ~370 MB |
| `audio-de` | German listenings | ~227 MB |
| `video-de` | German videos | ~32 MB |

Russian audio and video (`audio-ru`, `video-ru`) are still in the program's own repo.

## Adding or moving a folder

1. Put the folder here (same name and file names as the program asks for) and push.
2. In the program repo, add the folder name to `MOVED` in **both** `shell/src/media.js` and `sw.js`,
   run `python3 tools/build_shell.py`, raise `VERSION` in `sw.js`, and remove the folder there.

Keep this repo under about 900 MB; when it gets full, start `zanimavkavka-audio-2` the same way
(and give that folder the new address in `media.js` / `sw.js`).

`.nojekyll` is on purpose: GitHub Pages then publishes the files as they are, without a Jekyll build.
