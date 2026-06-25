# Changelog

Tutte le modifiche degne di nota a questo progetto sono documentate qui.
Il formato segue [Keep a Changelog](https://keepachangelog.com/it/1.1.0/)
e il progetto adotta il [Versionamento Semantico](https://semver.org/lang/it/).

## [1.6.0] — 2026-06-25

### Aggiunto
- Opzione `paper` = `tinted` (default) | `white`. Con `white` il fondo pagina e
  gli sfondi dei riquadri diventano bianco puro per risparmiare toner; i box
  restano leggibili tramite barretta laterale e badge-icona, e il banner di parte
  riceve una cornice tenue.

### Modificato
- L'immagine di copertina `copertina_velivolo.png` ora ha lo **sfondo bianco reso
  trasparente** (rampa morbida sulla luminanza): in copertina si fonde con la
  carta, senza più il riquadro bianco netto.

## [1.5.0] — 2026-06-25

### Modificato
- `\skypart` inizia in testa a una nuova pagina, con grande numero in EB Garamond
  traboccante dal riquadro. Caffè automatico robusto rispetto a titlesec/hyperref.
- Dipendenze: `etoolbox`, `letltxmacro`.

## [1.4.0] — 2026-06-25
### Aggiunto
- Opzione `font` = `lmodern` (default) | `garamond`.

## [1.3.0] — 2026-06-25
### Modificato
- Caffè automatico sulla prima `\section`; `\skycover` include l'immagine reale.

## [1.2.0] — 2026-06-25
### Aggiunto
- `\skycover`, `\skycoffee`, intestazioni di default; `graphicx`, `eso-pic`, `coffeestains`.

## [1.1.0] — 2026-06-25
### Aggiunto
- Supporto a pdfLaTeX (rilevamento via `iftex`).

## [1.0.0] — 2026-06-25
### Aggiunto
- Prima versione pubblica di Skywrite.
