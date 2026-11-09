# Instructions for Claude — Brunton "Physics Informed Machine Learning" notes

Talk to Alessio in Italian; notes, code and docs are in English. Global preferences
(`~/.claude/rules/alessio-preferences.md`, "Lecture notes") apply in full. The setup is copied from
`../lecture-notes-dynamical-systems-data` (same preamble, build.py, scroll.py, tools/transcripts.py): do as that repo does.

## Sources, in this order
1. Transcripts `sources/transcripts/CXX-VYY.txt` (auto-captions, no punctuation; fix mis-hearings: "Brenton" ->
   Brunton, "Lran" -> Lagrangian, "Cindy" -> SINDy, "pins" -> PINNs). Paraphrase, never transcribe; never drop content.
   Video 11 has NO captions (YouTube had none): needs Whisper or the book, see ROADMAP.
2. What is on screen (equations, figures): not in the transcripts. Frames were NOT sampled yet (yt-dlp cannot get formats
   without a JS runtime, install deno; then ffmpeg 1 frame/30 s). Until then mark equations taken from memory/standard
   form "to be checked against the slide".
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
