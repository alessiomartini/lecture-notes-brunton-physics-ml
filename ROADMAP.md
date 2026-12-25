# Roadmap

<!-- Unico file per todo, idee, decisioni e diario, letto da Projects Overview. -->

## Capitoli (24 video, mappa in tools/transcripts.py)
- [x] Setup: repo, playlist (sources/playlist.md), trascrizioni 23/24, scheletro LaTeX, build scroll
- [x] Cap. 1: quadro generale, stadio 1 problema, stadio 2 dati (video 1-3)
- [x] Cap. 2: architettura, loss, ottimizzazione, riepilogo, anteprima (video 4-8), con fotogrammi delle slide
- [x] Cap. 3: autoencoder, coordinate per la dinamica (video 9), con fotogrammi delle slide
- [x] Cap. 4: SINDy, 5 parti (video 10-14), con fotogrammi delle slide
- [x] Cap. 4, video 11 (V4.2, sezione 4.2): spiegazioni a voce integrate dalla trascrizione Whisper "small", controllata con le slide
- [x] Cap. 1-2: 7 tag `\ts` mangiavano lo spazio seguente (aggiunto `{}` dopo il tag)
- [x] Cap. 5: discrepancy modeling (video 15), con fotogrammi delle slide
- [ ] Cap. 1: due coppie di commenti PDF sovrapposti (stessa posizione: "Digital twin" e "Erratum: transit of Mercury" coprono o sono coperti dalla nota History): spostare una delle due note
- [x] Cap. 6: Hamiltonian e Lagrangian NN (video 16-17), con fotogrammi delle slide
- [x] Cap. 7: NIF, Neural ODE, ResNet (video 18, 19, 21), con fotogrammi delle slide
- [x] Cap. 8: symbolic regression PySR (video 20), con fotogrammi delle slide
- [x] Cap. 9: operator learning FNO e DeepONet (video 22-23), con fotogrammi delle slide
- [ ] Cap. 10: PINN (video 24)
- [ ] Edizione del libro: il PDF in Dropbox si chiama "(2nd ed)" ma è la prima edizione (2019). Box Sources del cap. 6 corretto ("1st ed., 2019"); restano: procurare la seconda edizione o rinominare il file, e correggere il nome in `CLAUDE.md`
- [ ] Appendice "Pseudo-exam and second reading" (esercizi lunghi) quando ce ne saranno
- [x] Cap. 1: fotogrammi letti, formule corrette, riferimenti al libro (indice)
- [ ] Leggere le sezioni del libro citate nel box Reading del cap. 1 per eventuali integrazioni

## Idee
- [ ] HTML version of the notes with collapsible examples/proofs (not possible in a PDF)
- [ ] Demo Python dei metodi (SINDy, HNN, PINN) in `code/`, come nel progetto Dynamical Systems
- [ ] Collegare i capitoli a quelli di lecture-notes-brunton-dynamical-systems-data (DMD, SINDy, Koopman) con RECALL box

## Decisioni e cose provate
- Capitoli per argomento (non per video); il cap. 1 raggruppa i video 1-3 (panoramica, stadio 1, stadio 2).
- Fotogrammi dei video: fatti per il cap. 1 (2026-11-09) dopo aver installato deno (winget, utente) e usato
  `--remote-components ejs:github`; video 480p scaricati, fotogrammi nei punti con equazioni, mp4 cancellati. Da fare per i
  capitoli successivi, stessa procedura (vedi CLAUDE.md). Le formule di alcune slide sono lette da fotogrammi a bassa
  risoluzione (loss del SINDy autoencoder, eq. 1.3): controllare sul paper.
- La slide dei PINN cita "JCP 378, 2023" ma il vol. 378 è del 2019; la slide di dinamica scrive ẍ = +∇V (segno).
- Video 11 (SINDy parte 2) non ha sottotitoli su YouTube: trascritto in locale con Whisper "small" (`sources/transcripts/C04-V02.txt`, non in git); nomi e termini controllati sulle slide.
- Libro: per il cap. 1 usato solo l'indice (box Reading con i capitoli 3.5, 4, 6, 7.1, 7.3, 12.7); le sezioni non sono state lette.
- Errata di Brunton annotata nel cap. 1: "transit of Mercury" è in realtà la precessione del perielio.

## Log
- 2026-12-26: controllo dei contenuti del cap. 9: formule, teorema e tabelle corretti; corretti l'anno del paper sui neural operator (JMLR 24, 2023) e "stacked/unstacked" (due versioni della rete, non del paper); precisati l'errore 8^T del pendolo e il conteggio dei modi nell'esercizio.
- 2026-12-25: controllo dei contenuti del cap. 8: formule, tabelle e figure corrette; precisati il ciclo di PySR (figura semplificata rispetto allo pseudocodice del paper) e il pendolo di lunghezza 1 nell'esercizio sugli invarianti.
- 2026-12-25: cap. 9 scritto (video 22-23; DeepONet per primo, perché il video FNO lo presenta come lezione precedente). Aggiunte nostre, non dei video: definizioni, enunciato del teorema di Chen e Chen, figure ridisegnate più quelle su legge di potenza/esponenziale e poli, 6 esercizi, lettura di DeepONet come separazione di variabili. Dai paper (arXiv 1910.03193, 2010.08895, 2108.08481, 2303.10528): prodotto scalare con bias, sensori, dati dell'esempio di reazione-diffusione, griglia 256x256 dei dati di Navier-Stokes, formula polo-residuo. Note a margine (controlli nostri): sulle slide "JCP 378, 2023" è la sede sbagliata (Nature Machine Intelligence 3, 2021); una retta in log-log è una legge di potenza, non un esponenziale; LNO sulla slide è Low-rank, non Laplace; il nucleo di Fourier è appreso (seni e coseni sono la base); il paper FNO dice di non richiedere periodicità; l'attribuzione a Poincaré non è verificata.
- 2026-12-25: cap. 8 scritto (video 20). Il video non mostra codice Python: il listato PySR è nostro, su dati finti, non eseguito. Aggiunte nostre, non del video: definizioni, figure ridisegnate, 5 esercizi, box sulla scelta degli operatori. Dal paper (arXiv 2305.01582): torneo, regolarizzazione per età, annealing (seguito l'Algorithm 3, il testo del paper chiama l'esponenziale probabilità di rifiuto), parsimonia adattiva, tabella delle funzionalità (3 colonne su 12), EmpiricalBench. Note a margine (controlli nostri): nell'invariante del doppio pendolo sulla slide manca un fattore 2 nel termine misto; manca il segno meno nella derivata implicita (schema di Schmidt e Lipson); il libro di Duriez è del 2016, la slide dice 2015. Libro: trovati la storia (7.3) e il controllo con genetic programming (10.2), non riletti per intero.
- 2026-12-25: controllo dei contenuti dei cap. 5-7: cap. 5 senza errori; cap. 6 loss HNN (slide e paper senza quadrati, i quadrati sono nostri) e ODE45 (coppia 5(4)); cap. 7 compressione NIF (3% nel conto del paper, 1% contando le tre componenti della velocità).
- 2026-12-25: cap. 7 scritto (video 18, 19, 21). Aggiunte nostre, non dei video: definizioni (rappresentazione implicita e hypernetwork, QDEIM, Fourier features e SIREN, passi di Eulero e Runge-Kutta, stride/padding/batch norm, stato aggiunto), figure, 8 esercizi, il riconoscimento dello schema di punto medio, il box sul percorso del gradiente. Dai paper (arXiv 2204.03216, 1806.07366, 1512.03385, 1906.01563): numeri di Kuramoto-Sivashinsky, turbolenza e sensori, gradiente rispetto ai parametri, degradazione, benchmark. Note a margine: nella HNN la struttura è nel campo vettoriale e non nell'integratore (RK4); ResNet non è ricorrente; CIFAR-10 non è una gara; "CVPR 2015" è CVPR 2016; "conv layers" doppi sono filtri; U-Net è precedente a ResNet. La slide sulla rappresentazione latente lineare (V7.1) non è spiegata a voce: riportata come "sulla slide".
- 2026-12-25: sezione 4.2 (video 11) riscritta con quanto detto a voce. Aggiunte nostre, non del video: definizione di attrattore, transitorio, ciclo limite e forma normale di Hopf; esercizio 4.3(b) precisato; nota sul Rössler (a voce "circa 2^8 campioni per periodo", sulla slide la curva scende sotto un periodo solo vicino a 2^9, lettura da fotogramma 480p). La nota sui segni di KdV resta.
- 2026-12-25: cap. 6 scritto (video 16-17). Aggiunte nostre, non dei video: definizioni (sistema hamiltoniano, integratori simplettici e variazionali, Lagrangiana), codice JAX riscritto, 8 esercizi (solo quello sul doppio pendolo HNN riprende il compito di Brunton), box "struttura per costruzione" e "quali leggi di conservazione", lettura della figura dei risultati (l'HNN non rappresenta l'attrito), origine di "simplettico" (Weyl, da Wikipedia). Dai due paper (arXiv 1906.01563, 2003.04630): loss con norme al quadrato, dettagli di training, DeLaN, particella relativistica, errore di energia 0.4% contro 8%. Errata in note a margine: denominatori di Hamilton sulla slide, segni del diagramma HNN, la loss della slide ha i segni giusti, Ruth è del 1983 (i sottotitoli hanno 1988, forse sentito male), la loss LNN va sull'accelerazione (i sottotitoli hanno "Q dot"), Lagrangiana relativistica del paper.
- 2026-12-25: cap. 5 scritto (video 15). Aggiunte nostre, non del video: definizione di drag e numero di Reynolds, forma "residuo" del training, i 3 esercizi, l'osservazione che la forza di drag non dipende dalla massa. Dal paper de Silva et al. (arXiv 1906.07906): algoritmo di group sparsity, group LASSO, valori dei modelli trovati, drag lineare contro quadratico. Errata in nota: Tolomeo era preciso quanto Copernico, non più di Keplero; tabella delle palle: densità in kg/m^3 e Max Re circa 2.25 volte troppo grande (controllo nostro); schizzi del drag da cilindro, non sfera (attribuzione a Feynman II cap. 41 a memoria, non ricontrollata sul sito).
- 2026-12-25: content review of all 4 chapters; every finding checked before correcting. Slips of the slides and the lecture are flagged, slips of the notes fixed directly.
- 2026-12-24: cap. 4 scritto (video 10-14). Aggiunte nostre, non dei video: definizioni di forma debole/derivata TV, numero di condizionamento e condizione di recupero esatto (Tropp 2004), spiegazione del tensor train; figura della crescita della libreria; tutti gli esercizi. Errata in note a margine: 81 termini sono 56 (grado 5, 3 variabili), "quadrilione" di modelli sono ~2 bilioni, 8 vincoli sono 10, "rotazione" è riscalamento più traslazione, il grafico non è il drag, predatore/preda invertiti, segni di KdV sulla slide, modello a ritardi con forzante, ruoli di coefficienti e variabile ausiliaria in SR3 invertiti a voce. Verifica nostra: la tabella di simmetria (V4.4) include anche il vincolo di energia (le sole simmetrie lasciano 9 coefficienti, non 8).
- 2026-12-24: cap. 3 scritto (video 9), aggiunta la Parte "Methods". Definizione di Koopman ed esercizi (lifting, Duffing, Cole-Hopf) sono aggiunte nostre, non del video.
- 2026-12-24: cap. 2 scritto (video 4-8), formule controllate sulle slide; confermata la loss del SINDy autoencoder del cap. 1. Sezioni del libro citate non rilette.
- 2026-12-22: layout back to A4, one column: no right column, examples/proofs inline, course notes (grey) and history (brown) as real PDF comments (margin icon, text in popup); scroll build dropped; abstract says how the notes were made.
- 2026-11-29: tools/transcripts.py imports the shared core from the private repo yt-transcripts (clone it next to this repo); regenerated outputs byte-identical.
- 2026-11-09: corretto bug del PDF scroll: il capitolo 1 partiva da eq. (1.4) perché il contatore di pagine di scroll.py era sfasato di una pagina (dopo la pagina \part); ora `first` è la prima pagina che inizia con "Chapter"/"Appendix".
- 2026-11-09: installato deno; fotogrammi dei video 1-3 letti; corrette le formule del cap. 1 (pendolo, architettura, loss, vincoli KKT), aggiunti riferimenti al libro.
- 2026-11-09: progetto avviato: repo, indice playlist, trascrizioni, cap. 1 (video 1-3) scritto e compilato.
