# Instructions for Claude — Brunton "Physics Informed Machine Learning" notes

@~/.claude/templates/lecture-notes/RULES.md

The setup is copied from
`../lecture-notes-brunton-dynamical-systems-data` (same preamble, build.py, tools/transcripts.py): do as that repo does.

## Sources, in this order
1. Transcripts `sources/transcripts/CXX-VYY.txt` (auto-captions, no punctuation; fix mis-hearings: "Brenton" ->
   Brunton, "Lran" -> Lagrangian, "Cindy" -> SINDy, "pins" -> PINNs). Paraphrase, never transcribe; never drop content.
   Video 11 has NO captions: its transcript (`C04-V02.txt`) is a local Whisper run, checked against the slides.
2. What is on screen (equations, figures): frames at the key points (ch.1 done; `sources/video/f/`, gitignored). Download:
   `yt-dlp -f "bv*[height<=480]" --remote-components ejs:github -o "<id>.%(ext)s" <url>` (needs deno, installed 2026-11-09 with
   winget), then `ffmpeg -ss <s> -i <id>.mp4 -frames:v 1 f/<id>_<s>.png`; read only the slides with equations (montage 2x3);
   delete the mp4 afterwards. Slides show equations the captions lack: always check them.
3. Gaps from the book *Data-Driven Science and Engineering* (Brunton & Kutz): PDF is in `E:\Alessio\Dropbox\Studio\ml-dl\ml-e-fisica\`
   (`Brunton, Kutz - Data-Driven Science and Engineering (2nd ed).pdf`, outside git; despite the name it is the 1st edition, 2019: cite it as such). Mark unfilled gaps "[da completare dal libro]".
- Every point gets `\ts{C}{V}{m:ss}` (time of the transcript line); `\seg{C}{V}{text}` links a whole video.
  Chapter/video numbers = `CHAPTERS` in `tools/transcripts.py` (regenerates `lecture-notes/videos.tex`).
- Boxes: see the preamble and the Dynamical Systems CLAUDE.md. Write LaTeX with the Edit/Write tools (bash heredocs mangle backslashes).

## Build and check
`cd lecture-notes && python build.py all` (first time / new labels) then `python build.py`; output `build/book.pdf`, copied to
Dropbox `Studio\ml-dl\ml-e-fisica\Lecture notes - Physics Informed Machine Learning (Brunton).pdf` by `sync-pdfs.ps1`.
Check `build/main.log` for errors/Overfull; look at the pages. 
