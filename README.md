# Lezioni di acquerello

Due corsi di acquerello: base (dieci tappe, ventinove lezioni) e avanzato (sette tappe, ventidue lezioni, numerate A1, A2...). Ogni lezione ha una spiegazione, un video scelto tra quelli gratuiti su YouTube, un esercizio passo per passo, un controllo e i rimedi agli errori più comuni. Ogni tappa ha anche lezioni facoltative per fare più pratica. Tutto è in italiano. 
I video si guardano dentro l'app con il lettore incorporato di YouTube; se un autore non lo permette, c'è il link.

- `index.html`: tutta l'app. L'elenco dei video è nell'array `V`: `[id YouTube, titolo, nota, autore, minuti]`; le tappe sono in `S`, i testi delle lezioni in `LE`, i rimedi in `AI`, i soggetti in `X`.
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: installazione sul telefono con icona propria.

L'installazione con l'icona richiede un indirizzo web pubblico (per esempio GitHub Pages).
