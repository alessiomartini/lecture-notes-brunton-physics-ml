# Instructions for Claude — Brunton "Physics Informed Machine Learning" notes

Talk to Alessio in Italian; notes, code and docs are in English. Global preferences
(`~/.claude/rules/alessio-preferences.md`, "Lecture notes") apply in full. The setup is copied from
`../lecture-notes-dynamical-systems-data` (same preamble, build.py, scroll.py, tools/transcripts.py): do as that repo does.

## Sources, in this order
1. Transcripts `sources/transcripts/CXX-VYY.txt` (auto-captions, no punctuation; fix mis-hearings: "Brenton" ->
   Brunton, "Lran" -> Lagrangian, "Cindy" -> SINDy, "pins" -> PINNs). Paraphrase, never transcribe; never drop content.
   Video 11 has NO captions (YouTube had none): needs Whisper or the book, see ROADMAP.
2. What is on screen (equations, figures): frames at the key points (ch.1 done; `sources/video/f/`, gitignored). Download:
   `yt-dlp -f "bv*[height<=480]" --remote-components ejs:github -o "<id>.%(ext)s" <url>` (needs deno, installed 2026-11-09 with
   winget), then `ffmpeg -ss <s> -i <id>.mp4 -frames:v 1 f/<id>_<s>.png`; read only the slides with equations (montage 2x3);
   delete the mp4 afterwards. Slides show equations the captions lack: always check them.
3. Gaps from the book *Data-Driven Science and Engineering* (Brunton & Kutz): PDF is in `E:\Alessio\Dropbox\Studio\`
   (`data-driven-science-and-engineering-...pdf`, outside git). Mark unfilled gaps "[da completare dal libro]".
- Every point gets `\ts{C}{V}{m:ss}` (time of the transcript line); `\seg{C}{V}{text}` links a whole video.
  Chapter/video numbers = `CHAPTERS` in `tools/transcripts.py` (regenerates `lecture-notes/videos.tex`).
- Boxes, right column, keep-the-pace rules: see the preamble and the Dynamical Systems CLAUDE.md. Chapter end: Key concepts box.
- History boxes: fact-checked, with References. Write LaTeX with the Edit/Write tools (bash heredocs mangle backslashes).

## Build and check
`cd lecture-notes && python build.py all` (first time / new labels) then `python build.py`; output `build/book.pdf`, copied to
Dropbox `Studio\didattica\Lecture notes - Physics Informed Machine Learning (Brunton).pdf` by `sync-pdfs.ps1`.
Check `build/main.log` for errors/Overfull; look at the pages. Commit and push to main (no branch/PR).

## Roadmap
`ROADMAP.md` is the only file for todos, ideas, decisions and diary (protocol in projects-overview/templates). Update it at the end of every session.
