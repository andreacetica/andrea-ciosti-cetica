# PIANO EDITORIALE — sezione NEWS di andreaciosticetica.com

Questo file guida i due articoli settimanali (e i loro caroselli Instagram) scritti in automatico.
Puoi modificarlo quando vuoi: aggiungere argomenti, cambiarne l'ordine, togliere quelli che non ti piacciono.

## Come funziona

Ogni venerdì (attività programmata, alle 18:22) vengono scritti DUE articoli, in italiano e in inglese.
REGOLA FISSA: ogni settimana SEMPRE una `lezione` + una `nozione`/`storia`. Mai due nozioni, mai due lezioni.
- uno dalla **CODA TECNICA** (SEMPRE categoria `lezione`: in questa coda vanno solo lezioni; gli argomenti pratici come bacchette o accordatura stanno nella coda storie come `nozione`);
- uno dalla **CODA STORIE E CURIOSITÀ** (categoria `storia`, oppure `nozione` se è cultura/strumenti).

Per ogni articolo:
1. Il file viene creato in `content/articoli/` con `stato: pubblicato` e aggiunto a `content/blog.md` e `content/news.md`.
   Online compare SOLO dopo il push: in VS Code fai `git add .` → `git commit -m "Articoli della settimana"` → `git push`.
   (Prima puoi rileggerlo con Live Server su 127.0.0.1:5500/blog/NOME-ARTICOLO.)
2. Viene creato il carosello Instagram in `social/caroselli/AAAA-MM-GG-NOME-ARTICOLO/`:
   `slide-1.jpg … slide-N.jpg`, `storia-link.jpg` (storia con lo spazio per l'adesivo Link) e `didascalia.txt`.
   Le immagini si generano con `python3 social/_motore/genera-carosello.py CARTELLA` a partire da `carosello.json`.
3. Per scartare un articolo: metti `stato: bozza` nel file, oppure `#` davanti alla sua riga in `content/blog.md` e `content/news.md`.

Puoi modificare le code quando vuoi: aggiungere, togliere o spostare argomenti.
Gli argomenti segnati (Facchin) vengono dal libro di Guido Facchin: per usarli leggi redazione/fonte-facchin.md (la sigla "(Facchin)" non va nel titolo dell'articolo).

## Linee guida per chi scrive

- Voce: in prima persona, come Andrea Ciosti Cetica — batterista e percussionista, insegnante di ruolo al Liceo "Dante-Alberti" di Firenze, autore del metodo "Suona la Batteria" (Edizioni Eufonia). Tono caldo, diretto, appassionato, da insegnante che parla a un allievo. Niente toni da enciclopedia.
- Non inventare MAI esperienze personali di Andrea (concerti, aneddoti, allievi, collaborazioni). Si può parlare del suo modo di insegnare solo in termini generali.
- Lunghezza: 600–900 parole per lingua.
- Struttura: un'apertura che aggancia, 3–5 sezioni con titoletti (##), e una chiusura con un invito pratico (nelle LEZIONI un esercizio; nelle STORIE e NOZIONI solo un ascolto consigliato o una domanda al lettore, MAI esercizi).
- Le LEZIONI devono contenere almeno un esercizio concreto e spiegato passo passo (diteggiatura R/L, tempi di metronomo consigliati).
- Le STORIE e le NOZIONI devono basarsi su fonti verificate: fare ricerca sul web, controllare date e nomi su almeno due fonti, e chiudere l'articolo con una sezione "## Fonti" (in IT) e "## Sources" (in EN) con i link usati. Se un dato non è verificabile, non scriverlo.
- FONTI AUTOREVOLI E NIENTE OPINIONI: segui la regola "Solo fonti autorevoli" in redazione/linee-guida-contenuti.md (due fonti autorevoli e indipendenti per ogni fatto, niente blog/Substack/Songfacts/Grunge, Wikipedia mai da sola, niente superlativi o giudizi non attribuiti, niente nessi di causa non dimostrati).
- Niente immagini prese dal web (diritti d'autore): l'articolo usa la copertina grafica automatica della sua categoria.
- Niente citazioni lunghe da libri o interviste: al massimo una frase breve tra virgolette, con la fonte.
- Inglese: traduzione naturale, non letterale.
- Ogni settimana: un articolo dalla CODA TECNICA e uno dalla CODA STORIE E CURIOSITÀ.

## Formato del file (content/articoli/NOME-ARTICOLO.md)

```
---
slug: nome-articolo
titolo_it: Titolo in italiano
titolo_en: Title in English
data: AAAA-MM-GG
categoria: lezione        (oppure: nozione, storia)
stato: pubblicato
seo_desc_it: Una frase di massimo 155 caratteri per Google.
seo_desc_en: One sentence, max 155 characters, for Google.
---

Testo in italiano (markdown)…

---EN---

English text (markdown)…
```

## CAROSELLI INSTAGRAM (uno per articolo)

- Cartella: `social/caroselli/AAAA-MM-GG-SLUG/` con dentro `carosello.json`; poi lanciare
  `python3 social/_motore/genera-carosello.py social/caroselli/AAAA-MM-GG-SLUG`.
- Il formato di `carosello.json` è spiegato in cima a `social/_motore/genera-carosello.py`.
- 5 slide (massimo 7): la prima `copertina`, l'ultima `finale`; in mezzo `testo`, `passi`, `schede` o `griglia`.
- Colori automatici: `lezione` = fucsia, `storia`/`nozione` = azzurro.
- Testi brevi: titoli massimo 3-4 parole per riga, testo di una slide massimo 35 parole.
- NON MISCHIARE: il carosello della LEZIONE è solo tecnico (la slide `finale` è "ESERCIZIO DELLA SETTIMANA" con un esercizio concreto e i bpm);
  il carosello di STORIA/NOZIONE è solo racconto e fatti verificati (date, persone, dischi, strumenti): niente esercizi, bpm, diteggiature o consigli tecnici,
  nemmeno nella slide `finale`, che chiude la storia (es. l'ultima tappa o "COSA CI LASCIA"). L'esercizio resta solo nell'articolo.
- `didascalia`: 3-5 righe + "👉 Scorri…" + "📖 L'articolo completo è sul sito (link in bio): andreaciosticetica.com/blog/SLUG/" + ESATTAMENTE 5 hashtag (limite di Instagram) (vedi redazione/linee-guida-contenuti.md).
- Niente immagini prese dal web, solo grafica.
- In fondo a `didascalia.txt` ci devono essere SEMPRE i link per l'adesivo Link della storia (li aggiunge da solo `genera-carosello.py`):
  `https://andreaciosticetica.com/blog/SLUG/?utm_source=instagram&utm_campaign=storie` (e la versione `utm_source=facebook`),
  sotto la riga "DA QUI IN GIÙ NON COPIARE NELLA DIDASCALIA".

## CODA TECNICA (dall'alto verso il basso)
(Regola: argomenti curiosi e originali. Se il primo della coda è generico, riformularlo con un taglio curioso prima di scriverlo. Vedi linee-guida-contenuti.md.)

- [x] lezione | Il metronomo non è un nemico: 5 esercizi per un tempo solido
- [x] lezione | Le ghost notes: il segreto dei groove che "respirano"
- [x] lezione | Il groove a sedicesimi: dal rock al funk in 4 passaggi
- [x] lezione | L'indipendenza mani-piedi: esercizi graduali per principianti
- [x] lezione | Accordare la batteria: le basi per un suono che funziona
- [x] lezione | Xilofono: le prime scale a due bacchette
- [x] lezione | Il flam: il rudimento che dà "spessore" al colpo
- [x] lezione | Leggere la batteria: le note sul pentagramma in 10 minuti
- [x] lezione | Il triangolo non è uno strumento facile: presa, colpo e tremolo (Facchin)
- [x] lezione | Il tamburello a cornice italiano: le basi della tecnica (Facchin)
- [x] lezione | I piatti a due dell'orchestra: come si suona un colpo crash (Facchin)
- [ ] lezione | Le castagnette: tecnica orchestrale e tecnica spagnola (Facchin)
- [ ] lezione | Il piatto sospeso: zone di percussione, rullo e smorzamento (Facchin)
- [ ] lezione | Il rullo sul rullante orchestrale: colpi doppi o rullo "pressato"? (Facchin)
- [ ] lezione | Lo hi-hat: regolazione e tecniche di base (Facchin)
- [ ] lezione | Le maracas: come si suonano davvero (Facchin)
- [ ] lezione | Il guiro e lo shaker: il groove della mano sinistra latina (Facchin)
- [ ] lezione | Timpani: prima lezione, colpo, rullo e intonazione (Facchin)
- [ ] lezione | Il metodo Moeller: il colpo "a frusta" per accenti potenti e rilassati
- [ ] lezione | Ride jazz e indipendenza: la mano sinistra libera sul rullante
- [ ] lezione | Il drumming lineare: groove senza due colpi insieme
- [ ] lezione | La coordinazione a 4 vie: braccia e gambe indipendenti
- [ ] lezione | Il groove funky alla Garibaldi: sedicesimi, accenti e ghost notes
- [ ] lezione | Groove con l'ostinato di piedi: il metodo "New Breed"
- [ ] lezione | Il linguaggio dei rudimenti sul set: dai sedicesimi ai fill
- [ ] lezione | Rudimenti applicati al groove: paradiddle e flam sul set

## CODA STORIE E CURIOSITÀ (dall'alto verso il basso)

- [x] nozione | Com'è nata la batteria: dal "double drumming" al drum set moderno
- [x] storia | Buddy Rich: tecnica, velocità e carattere
- [x] nozione | Timpani, rullante, grancassa: le percussioni dell'orchestra spiegate semplici
- [x] nozione | Bacchette: legno, punta, peso — come scegliere quelle giuste
- [x] storia | Tony Williams: il ragazzo che rivoluzionò il jazz a 17 anni
- [x] storia | Steve Gadd e il groove di "50 Ways to Leave Your Lover"
- [x] nozione | Le percussioni latine: congas, bongos, timbales e il ruolo della clave
- [x] storia | Evelyn Glennie: la percussionista che ascolta con tutto il corpo
- [x] storia | John Bonham e il suono di "When the Levee Breaks"
- [x] nozione | La marimba e il vibrafono: le percussioni che "cantano"
- [x] storia | Lo shuffle di Bernard Purdie: il groove nato da un treno
- [x] storia | Il "Funky Drummer" di Clyde Stubblefield: il groove più campionato della storia (scritto il 2026-12-14 e ricontrollato su fonti autorevoli, in BOZZA: per pubblicarlo metti "stato: pubblicato", togli # in content/blog.md e content/news.md e sposta social/caroselli/_bozze/2026-12-14-funky-drummer-stubblefield in social/caroselli/)
- [x] storia | Zildjian: la famiglia che fa piatti dal 1623 (Facchin)
- [ ] nozione | Gong e tam-tam: non sono la stessa cosa (Facchin)
- [ ] nozione | Il triangolo: dalle bande militari turche all'orchestra (Facchin)
- [ ] storia | La musica dei giannizzeri: come i tamburi turchi conquistarono l'Europa (Facchin)
- [ ] nozione | Le campane tubolari: dalle chiese al palco (Facchin)
- [ ] nozione | Lo steel drum: il tamburo nato dai bidoni di Trinidad (Facchin)
- [ ] nozione | La celesta e la Fata Confetto di Čajkovskij (Facchin)
- [ ] nozione | Le campane tibetane: storia, materiali e suono (Facchin)
- [ ] nozione | La tammorra e il tamburello: le percussioni del Sud Italia (Facchin)
- [ ] nozione | Il talking drum: il tamburo che parla (Facchin)
- [ ] nozione | Taiko: i grandi tamburi del Giappone (Facchin)
- [ ] nozione | La tabla indiana: due tamburi, mille suoni (Facchin)
- [ ] nozione | Il darbuka: il tamburo a calice del Medio Oriente (Facchin)
- [ ] nozione | Il pandeiro brasiliano: un tamburello che vale un'orchestra (Facchin)
- [ ] storia | Il tamburo di Basilea: la tradizione dei tamburini svizzeri (Facchin)
- [ ] nozione | La grancassa: dalla banda all'orchestra al pedale jazz (Facchin)
- [ ] nozione | I timpani: dalla cavalleria all'orchestra sinfonica (Facchin)
- [ ] nozione | Lo xilofono: dalle origini africane e asiatiche al concerto (Facchin)
- [ ] nozione | Il balafon: l'antenato africano della marimba (Facchin)
- [ ] nozione | L'hang: lo strumento più giovane della famiglia (Facchin)
- [ ] nozione | Il waterphone e la sega musicale: i suoni del cinema horror (Facchin)
- [ ] nozione | Strumenti trovati: padelle, bidoni e freni d'auto in orchestra (Facchin)
- [ ] nozione | La txalaparta basca: suonare in due su un'asse di legno (Facchin)
- [ ] nozione | Il glockenspiel: i "campanelli" dell'orchestra (Facchin)
- [ ] nozione | Claves, guiro, maracas: la famiglia delle percussioni latine piccole (Facchin)
- [ ] storia | Gary Chester: il batterista dei mille dischi e il suo metodo "The New Breed"
- [ ] storia | Jim Chapin, il "re" della tecnica Moeller e del jazz indipendente
- [ ] storia | David Garibaldi e il funk dei Tower of Power

## ARTICOLI GIÀ SCRITTI

(Qui sotto vengono annotati automaticamente: data — categoria — titolo — file)
- 2026-10-01 — lezione — Il paradiddle: il rudimento che apre mille porte — content/articoli/il-paradiddle.md
- 2026-10-01 — storia — Gene Krupa e "Sing, Sing, Sing": quando la batteria diventò protagonista — content/articoli/gene-krupa-sing-sing-sing.md
- 2026-10-09 — lezione — Il metronomo non è un nemico: 5 esercizi per un tempo solido — content/articoli/metronomo-esercizi.md
- 2026-10-09 — nozione — Com'è nata la batteria: dal "double drumming" al drum set moderno — content/articoli/come-e-nata-la-batteria.md
- 2026-10-16 — lezione — Ghost notes: il segreto dei groove che "respirano" — content/articoli/ghost-notes.md
- 2026-10-16 — storia — Buddy Rich: tecnica, velocità e carattere — content/articoli/buddy-rich.md
- 2026-10-23 — lezione — Il groove a sedicesimi: dal rock al funk in 4 passaggi — content/articoli/groove-sedicesimi.md
- 2026-10-23 — nozione — Timpani, rullante, grancassa: le percussioni dell'orchestra spiegate semplici — content/articoli/percussioni-orchestra.md
- 2026-10-30 — lezione — Indipendenza mani-piedi alla batteria: esercizi graduali per principianti — content/articoli/indipendenza-mani-piedi.md
- 2026-10-30 — nozione — Le storie dietro le tue bacchette: un timpanista, un batterista di Niagara Falls e le sigle 5A e 7A — content/articoli/bacchette-batteria.md
- 2026-11-06 — lezione — Accordare la batteria: perché il tuo tom suona come una scatola (e come sistemarlo) — content/articoli/accordare-batteria.md
- 2026-11-06 — storia — Tony Williams: il ragazzo che a 17 anni entrò nel quintetto di Miles Davis — content/articoli/tony-williams.md
- 2026-11-13 — lezione — Xilofono per batteristi: le prime scale a due bacchette, mano per mano — content/articoli/xilofono-prime-scale.md
- 2026-11-13 — storia — Steve Gadd e "50 Ways to Leave Your Lover": il groove nato tra una ripresa e l'altra — content/articoli/steve-gadd-50-ways.md
- 2026-11-20 — lezione — Il flam: cos'è e come si studia il colpo a due bacchette che suona come uno solo — content/articoli/flam.md
- 2026-11-20 — nozione — Percussioni latine: congas, bongos, timbales e la clave, i due legnetti che comandano tutti — content/articoli/percussioni-latine-clave.md
- 2026-11-28 — lezione — Leggere la batteria: il pentagramma del batterista in 10 minuti (senza conoscere le note) — content/articoli/leggere-batteria-pentagramma.md
- 2026-11-28 — storia — John Bonham e "When the Levee Breaks": il suono di batteria nato in fondo a una scala — content/articoli/john-bonham-levee.md
- 2026-12-05 — lezione — Il triangolo non è uno strumento facile: presa, colpo e tremolo spiegati passo passo — content/articoli/triangolo-tecnica.md
- 2026-12-05 — nozione — Marimba e vibrafono: le percussioni che cantano, tra un nome africano e un motore elettrico — content/articoli/marimba-vibrafono.md
- 2026-12-14 — lezione — Il tamburello italiano: la terzina della pizzica, dove è il tamburo a colpire il dito — content/articoli/tamburello-italiano-terzina.md
- 2026-12-14 — storia — Lo shuffle di Bernard Purdie: il groove nato da un treno che ha fatto il giro del rock — content/articoli/purdie-shuffle.md
- 2026-12-18 — lezione — Piatti a due: come si suona il colpo crash dell'orchestra, passo passo — content/articoli/piatti-a-due-crash.md
- 2026-12-18 — storia — Zildjian: l'alchimista che cercava l'oro e trovò il suono dei piatti, dal 1623 a oggi — content/articoli/zildjian-storia.md

## SEO (per farsi trovare su Google)

- `titolo_it`: chiaro e con la parola che la gente cerca (es. "Il paradiddle: cos'è e come si studia").
- `seo_desc_it` / `seo_desc_en`: massimo 155 caratteri, con la parola chiave all'inizio.
- Nelle LEZIONI aggiungi, in chiusura, un link alla pagina lezioni: `[lezioni di batteria ad Arezzo e Castiglion Fiorentino](/lezioni/)`.
- Quando è utile, collega un articolo a un altro già pubblicato con un link `/blog/nome-articolo/`.
- Le pagine per Google (sitemap, pagine statiche, dati strutturati) si rigenerano DA SOLE a ogni `git commit`
  grazie a `strumenti/genera-seo.py`. Non serve fare altro.
