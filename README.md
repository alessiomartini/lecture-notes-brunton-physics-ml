# Physics Informed Machine Learning — lecture notes

Personal LaTeX study notes of Steve Brunton's YouTube playlist
[Physics Informed Machine Learning](https://www.youtube.com/playlist?list=PLMrJAkhIeNNQ0BaKuBKY43k4xMo6NSbBa)
(24 videos), companion to Brunton & Kutz, *Data-Driven Science and Engineering* (http://databookuw.com).
Same layout as the other lecture notes (see `lecture-notes-dynamical-systems-data`): 31.5x18 cm screen page,
right column for notes/answers/history, `\ts{chapter}{video}{m:ss}` tags that link to the video at that second,
scroll book (one long page per chapter).

## Status
Chapter 1 (videos 1-3: the big picture, stage 1 problem, stage 2 data) is written and built. Plan of the other
chapters: `ROADMAP.md`. Playlist index: `sources/playlist.md`.

## Layout
```
sources/playlist.md          playlist index (video -> chapter)
sources/playlist.json        yt-dlp --flat-playlist -J (not copyrighted)
sources/transcripts/         auto-captions and clean transcripts (local only, gitignored)
tools/transcripts.py         CHAPTERS map; builds playlist.md, transcripts CXX-VYY.txt, lecture-notes/videos.tex
lecture-notes/               main.tex, preamble.tex, chapters/, build.py, scroll.py
```

## Run
```
python -m venv .venv && .venv/Scripts/pip install yt-dlp
# captions (one json3 per video in sources/transcripts/raw/, name NNN-<id>.en-orig.json3):
.venv/Scripts/yt-dlp --write-auto-subs --skip-download --sub-langs en-orig --sub-format json3 -o "%(playlist_index)03d-%(id)s" <playlist-url>
python tools/transcripts.py
cd lecture-notes && python build.py all     # first time; later: python build.py   -> build/book.pdf
```

Needs the private repo `alessiomartini/yt-transcripts` cloned next to this one (shared transcript core).
Never commit the book, videos or transcripts (copyright).
