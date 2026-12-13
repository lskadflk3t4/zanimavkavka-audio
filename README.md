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
| `audio-ru` | Russian listening course (Аудирование) | ~260 MB |
| `video-ru` | Short Russian videos (Аудирование, lessons 21–30) | ~9 MB |

This is now **all** of the program's audio and video (about 890 MB); the program repo holds only code and data.

## Adding a folder

1. Put the folder here (named `audio-…` or `video-…`, with the file names the program asks for) and push.
2. In the program repo, add the files to `AUDIO_FILES` in `sw.js` (so they are saved for offline use) and raise `VERSION`.
   Nothing else: any `audio-…/` or `video-…/` file is fetched from here automatically.

This site is close to the 1 GB GitHub Pages limit. Put new folders in a second site, `zanimavkavka-audio-2`, set up the same way,
and list each such folder in `ELSEWHERE` in both `shell/src/media.js` and `sw.js` in the program repo.

`.nojekyll` is on purpose: GitHub Pages then publishes the files as they are, without a Jekyll build.
