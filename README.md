# Physics Informed Machine Learning — lecture notes

Personal LaTeX study notes of Steve Brunton's YouTube playlist
[Physics Informed Machine Learning](https://www.youtube.com/playlist?list=PLMrJAkhIeNNQ0BaKuBKY43k4xMo6NSbBa)
(24 videos), companion to Brunton & Kutz, *Data-Driven Science and Engineering* (http://databookuw.com).
Same layout as the other lecture notes (see `lecture-notes-brunton-dynamical-systems-data`): A4, one column,
course notes and history as PDF comments, `\ts{chapter}{video}{m:ss}` tags that link to the video at that second.

## Status
Complete: chapters 1-10 cover all 24 videos (the five stages, autoencoders, SINDy, discrepancy modelling, Hamiltonian
and Lagrangian networks, neural implicit flow, neural ODEs, ResNets, symbolic regression, operator learning with
DeepONet and Fourier neural operators, physics informed neural networks) and are built. Video 11 has no captions; its
section comes from an automatic Whisper transcription checked against the slides. Open points: `ROADMAP.md`. Playlist
index: `sources/playlist.md`.

## Layout
```
sources/playlist.md          playlist index (video -> chapter)
sources/playlist.json        yt-dlp --flat-playlist -J (not copyrighted)
sources/transcripts/         auto-captions and clean transcripts (local only, gitignored)
tools/transcripts.py         CHAPTERS map; builds playlist.md, transcripts CXX-VYY.txt, lecture-notes/videos.tex
lecture-notes/               main.tex, preamble.tex, chapters/, build.py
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
