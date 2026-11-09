# Roadmap

<!-- Unico file per todo, idee, decisioni e diario, letto da Projects Overview. -->

## Capitoli (24 video, mappa in tools/transcripts.py)
- [x] Setup: repo, playlist (sources/playlist.md), trascrizioni 23/24, scheletro LaTeX, build scroll
- [x] Cap. 1: quadro generale, stadio 1 problema, stadio 2 dati (video 1-3)
- [ ] Cap. 2: architettura, loss, ottimizzazione, riepilogo, anteprima (video 4-8)
- [ ] Cap. 3: autoencoder, coordinate per la dinamica (video 9)
- [ ] Cap. 4: SINDy, 5 parti (video 10-14; il 11 senza sottotitoli)
- [ ] Cap. 5: discrepancy modeling (video 15)
- [ ] Cap. 6: Hamiltonian e Lagrangian NN (video 16-17)
- [ ] Cap. 7: NIF, Neural ODE, ResNet (video 18, 19, 21)
- [ ] Cap. 8: symbolic regression PySR (video 20)
- [ ] Cap. 9: operator learning FNO e DeepONet (video 22-23)
- [ ] Cap. 10: PINN (video 24)
- [ ] Appendice "Pseudo-exam and second reading" (esercizi lunghi) quando ce ne saranno
- [ ] Completare dal libro i punti "[da completare dal libro]" (numeri di sezione, equazioni)

## Idee
- [ ] Demo Python dei metodi (SINDy, HNN, PINN) in `code/`, come nel progetto Dynamical Systems
- [ ] Collegare i capitoli a quelli di lecture-notes-dynamical-systems-data (DMD, SINDy, Koopman) con RECALL box

## Decisioni e cose provate
- Capitoli per argomento (non per video); il cap. 1 raggruppa i video 1-3 (panoramica, stadio 1, stadio 2).
- Fotogrammi dei video: RIMANDATO. yt-dlp senza runtime JS (deno) non trova i formati ("Requested format is not
  available"); equazioni e figure delle slide non sono quindi nel testo. Fare: installare deno, scaricare 360p, ffmpeg
  1 fotogramma/30 s, leggere solo le slide con equazioni. Intanto le equazioni standard sono marcate "da verificare sulla slide".
- Video 11 (SINDy parte 2) non ha sottotitoli su YouTube: servirebbe Whisper locale (non installato) o solo il libro.
- Il libro (Dropbox\Studio\data-driven-science-...pdf) non è stato ancora usato per il cap. 1: le lezioni sono concettuali;
  i riferimenti ai capitoli sono "[da completare dal libro]".
- Errata di Brunton annotata nel cap. 1: "transit of Mercury" è in realtà la precessione del perielio.

## Log
- 2026-11-09: progetto avviato: repo, indice playlist, trascrizioni, cap. 1 (video 1-3) scritto e compilato.
