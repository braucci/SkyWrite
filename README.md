# ✈ Skywrite

[![License: MIT](https://img.shields.io/badge/License-MIT-1f4e79.svg)](LICENSE)
[![LaTeX](https://img.shields.io/badge/LaTeX-pdf%20%7C%20Xe%20%7C%20Lua-2f6ba8.svg)](#requisiti)
[![Art: 100% TikZ](https://img.shields.io/badge/art-100%25%20TikZ-1f8a82.svg)](#icone)
[![Build](https://github.com/braucci/skywrite/actions/workflows/build.yml/badge.svg)](https://github.com/braucci/skywrite/actions)
![Version](https://img.shields.io/badge/version-1.0.0-555.svg)

**Skywrite** è un tema LaTeX *drop-in* per appunti tecnici e di ingegneria —
Costruzioni Aeronautiche, fisica, matematica. Un solo file `.sty`, estetica
**tavola da disegno**: fondo freddo, accenti configurabili, riquadri tematici
con **badge-icona**, cartiglio tecnico in frontespizio, silhouette di velivolo
disegnate in TikZ e stile `pgfplots` coordinato. Modalità **giorno** e **notte
(blueprint)**, cinque accenti cromatici, etichette in **italiano o inglese**.

![Anteprima Skywrite — frontespizio e riquadri](preview.png)

## ✨ Caratteristiche

- **Un pacchetto, una riga.** `\usepackage{skywrite}` e sei operativo.
- **Configurazione chiave-valore.** Scegli tema, accento e lingua dalle opzioni
  del pacchetto, senza toccare il sorgente.
- **Otto riquadri tematici** — definizione, teorema, dimostrazione, esempio,
  intuizione, proprietà, nota, avvertenza — ciascuno con **icona vettoriale** e
  badge a pastiglia. Più un riquadro *highlight* per la formula chiave.
- **Fabbrica di riquadri.** `\newcallout{...}` crea un tuo riquadro tematico
  in una riga.
- **Identità grafica originale**: rosa dei venti come marchio, silhouette di
  velivolo in pianta come filigrana, cartiglio tecnico in stile tavola da disegno.
- **Stile `pgfplots`** (`skyaxis`) coordinato alla palette.
- **Colori e lessico esposti**: ridipingibili e traducibili.

## Requisiti

- **Qualsiasi motore**: pdfLaTeX, XeLaTeX o LuaLaTeX. Il pacchetto rileva il
  motore in automatico — su Xe/Lua carica `fontspec`, su pdfLaTeX carica
  `lmodern` + `T1`, con resa tipografica equivalente.
- TeX Live / MiKTeX completa: `tcolorbox`, `tikz`, `pgfplots`, `titlesec`,
  `enumitem`, `fancyhdr`, `booktabs`, `kvoptions`, `microtype`, `iftex`,
  e (solo pdfLaTeX) `lmodern`. Per `font=garamond`: `ebgaramond` (pdfLaTeX) o il font di sistema EB Garamond (Xe/Lua).
- **Font:** Latin Modern (incluso in TeX Live).

## Avvio rapido

Scarica `skywrite.sty`, mettilo accanto al tuo `.tex`, poi:

```latex
\documentclass[11pt]{article}
\usepackage[theme=day, accent=steel, lang=it]{skywrite}

\renewcommand{\skyheadL}{Costruzioni Aeronautiche}
\renewcommand{\skyheadR}{Appunti — B. Raucci}

\begin{document}

\skytitle{I miei appunti}{Sottotitolo tecnico}{Costruzioni Aeronautiche — IV ACA}

\skypart{I}{Aerodinamica}{coefficienti}

\begin{definition}[Coefficiente di portanza]
$\CL = L / (\half \rho V^2 S)$.
\end{definition}

\begin{highlight}
$L = \half\,\rho\,V^2\,S\,\CL$
\end{highlight}

\end{document}
```

Compila con **un motore qualsiasi, due volte** (perché testatine e riferimenti si
stabilizzino):

```bash
pdflatex example.tex   # oppure xelatex / lualatex
pdflatex example.tex
```

Su **Overleaf**: carica `skywrite.sty` accanto al `.tex`. Funziona con il
compilatore predefinito (pdfLaTeX); se preferisci XeLaTeX o LuaLaTeX, impostalo
in *Menu → Compiler*. Nessuna modifica al documento è necessaria.

## Copertina, premessa e intestazioni

Il tema fornisce una **copertina in stile monografia** e una **macchia di caffè**
opzionale per la prima pagina, oltre alle intestazioni fisse su ogni pagina.

![Copertina e premessa](preview-cover.png)

### Copertina — `\skycover`

```latex
\skycover[copertina_velivolo.png]   % immagine centrale (opzionale)
  {Titolo\\ su più righe}
  {Sottotitolo in corsivo}
  {Riga destinatari}
  {Autore}
  {Data}
```

Passa il percorso della tua immagine come argomento opzionale: deve trovarsi
**accanto al `.tex`**. Se il file esiste viene incluso a piena larghezza; se
manca (o ometti del tutto l'argomento), il tema disegna una **vista tecnica di
ripiego** in TikZ e compila comunque, segnalandolo con un warning.

### Macchia di caffè — automatica

Una macchia di caffè (pacchetto `coffeestains`) compare **sempre e solo** sulla
pagina in cui inizia la **prima `\section`** del documento — non sulle sezioni
non numerate (`\section*`) come la premessa, e una volta sola in tutto il
documento. Non devi chiamare nulla: è automatica.

Per disattivarla in un singolo documento, metti `\skynocoffee` nel preambolo.

### Intestazioni

Di default ogni pagina mostra **Costruzioni Aeronautiche** a sinistra e
**prof. B. Raucci** a destra. Per personalizzarle:

```latex
\renewcommand{\skyheadL}{Il mio corso}
\renewcommand{\skyheadR}{prof. Nome Cognome}
```

### Parti come capitoli — `\skypart`

```latex
\skypart{I}{Aerodinamica}{coefficienti e similitudine}
```

Ogni parte **inizia in testa a una nuova pagina** (come il capitolo di un libro)
e mostra un **grande numero in EB Garamond** che trabocca dal bordo destro del
riquadro, in una tinta appena più marcata dello sfondo. Le parti compaiono anche
nell'indice. Il numero (primo argomento) può essere romano (`I`, `II`, …) o arabo.

### Indice

Inserisci `\tableofcontents` seguito da `\clearpage` per avere l'indice in pagina
separata. Le voci di parte e le sezioni vi appaiono automaticamente.



| Opzione  | Valori                                          | Default |
| -------- | ----------------------------------------------- | ------- |
| `theme`  | `day`, `night`                                  | `day`   |
| `accent` | `steel`, `prussia`, `teal`, `copper`, `violet`  | `steel` |
| `lang`   | `it`, `en`                                      | `it`    |
| `font`   | `lmodern`, `garamond`                           | `lmodern` |
| `paper`  | `tinted`, `white`                               | `tinted` |

```latex
\usepackage[theme=night, accent=teal, lang=en]{skywrite}
```

### Font — `font=garamond`

Con `font=garamond` il corpo del testo usa **EB Garamond**, un Garamond
rinascimentale elegante. Il comportamento dipende dal motore:

- **XeLaTeX / LuaLaTeX**: EB Garamond come font di sistema, con **legature
  storiche attive** (`Ligatures={Common,Historic,TeX}`) e cifre *old-style*.
- **pdfLaTeX**: pacchetto `ebgaramond` con legature standard (fi, fl, ff…). Le
  legature *storiche* sono una feature OpenType e non sono disponibili in
  pdfLaTeX; per averle, compila con XeLaTeX o LuaLaTeX.

Il default resta `lmodern` (Latin Modern), così il tema funziona anche senza EB
Garamond installato. Su Overleaf entrambi i font sono presenti.

### Carta — `paper=white`

Per impostazione predefinita (`paper=tinted`) la pagina ha un tenue fondo
color-carta e i riquadri hanno uno sfondo leggero. Con `paper=white` il fondo
pagina e gli sfondi dei riquadri diventano **bianco puro**, per **risparmiare
toner** in stampa: i riquadri restano riconoscibili tramite la barretta laterale
colorata e il badge-icona, e il banner di parte riceve una cornice tenue.

```latex
\usepackage[paper=white]{skywrite}
```

(L'opzione ha effetto in tema chiaro; con `theme=night` viene ignorata.)

## I riquadri

Ogni riquadro ha un colore di ruolo e un'**icona** disegnata in TikZ.

| Ambiente     | Ruolo            | Icona            |
| ------------ | ---------------- | ---------------- |
| `definition` | definizione      | libro aperto     |
| `theorem`    | teorema          | architrave       |
| `proof`      | dimostrazione    | spunta (QED)     |
| `example`    | esempio          | matita           |
| `idea`       | intuizione       | lampadina        |
| `ruleset`    | proprietà        | checklist        |
| `remark`     | nota             | graffetta        |
| `warning`    | avvertenza       | triangolo        |
| `highlight`  | formula chiave   | rosa dei venti   |

Ogni riquadro accetta un sottotitolo opzionale:

```latex
\begin{theorem}[Kutta–Žukovskij]
La portanza per unità di apertura vale $L' = \rho V \Gamma$.
\end{theorem}
```

### Creare un riquadro su misura

```latex
\newcallout{lemma}{role@thm}{\swicoThm}{Lemma}
% poi:  \begin{lemma}[titolo opzionale] ... \end{lemma}
```

## Icone

Macro vettoriali, parametriche nel colore:
`\swicoDef` · `\swicoThm` · `\swicoProof` · `\swicoEx` · `\swicoIdea` ·
`\swicoRule` · `\swicoNote` · `\swicoWarn`.
Arte di marchio: `\swcompass{<scala>}{<colore>}` (rosa dei venti),
`\swplane{<scala>}{<colore>}` (velivolo in pianta).

## Giorno & notte

| Giorno | Notte (blueprint) |
| ------ | ----------------- |
| ![giorno](preview.png) | ![notte](preview-night.png) |

## Ridipingere il tema

I neutri (`sw@bg`, `sw@panel`, `sw@ink`, `sw@line`…), gli accenti (`accent`,
`accentdeep`) e i colori di ruolo (`role@def`, `role@thm`…) sono esposti:

```latex
\colorlet{accent}{teal!80!black}
\definecolor{role@warn}{HTML}{B23A2E}
```

## Grafici coordinati

```latex
\begin{tikzpicture}
\begin{axis}[skyaxis, xlabel={$\CD$}, ylabel={$\CL$}]
  \addplot {x};
\end{axis}
\end{tikzpicture}
```

## Macro matematiche

`\CL` `\CD` `\CDz` `\CM` `\AR` `\W` `\Rey` `\Mach` `\half` `\dd` `\ee` `\sgn` `\qed`,
con notazione aeronautica anglosassone.

## Contenuto del repository

```
.
├── skywrite.sty          ← il tema (l'unico file necessario)
├── example.tex           ← esempio completo
├── example.pdf           ← esempio compilato
├── preview.png           ← anteprima (giorno)
├── preview-night.png     ← anteprima (notte)
├── preview-cover.png     ← anteprima (copertina + premessa)
├── CHANGELOG.md
├── LICENSE
├── README.md
└── .github/workflows/build.yml   ← CI: compila l'esempio a ogni push
```

## Licenza

[MIT](LICENSE) © 2026 Biagio Raucci. Usalo, modificalo, ridistribuiscilo;
una citazione è gradita ma non richiesta.

---

✈ *Buon volo tra le formule.*
