# Radici & Roccia

Pagina web per la divulgazione delle azioni di sostenibilità e per il download dei
bilanci di sostenibilità del **Consorzio Melinda** (Val di Non e Val di Sole, Trentino),
impresa del settore primario.

**Autore:** Carmine Rea

Project Work – CdS Informatica per le Aziende Digitali (L-31), Università Telematica Pegaso
Tema n. 3 «Tecnologia web per la sostenibilità d’impresa» – Traccia n. 17.

**Sito online:** https://carminerea9926.github.io/radici-e-roccia-carmine-rea/

## Caratteristiche
- Solo **HTML5 e CSS3**, nessun JavaScript, nessuna libreria o font esterno
- Struttura semantica e accessibilità secondo le WCAG 2.1 (skip link, focus visibile, contrasti AA)
- Download dei report con attributo `download` e collegamento alla fonte ufficiale
- Filtro dei documenti e temi stagionali realizzati con la pseudo-classe `:has()`
- Layout responsivo (Grid, Flexbox, `clamp()`), tema scuro, riduzione del movimento, foglio di stampa
- Indicatori scaricabili in formato aperto (CSV)

## Struttura
```
index.html            pagina principale (commentata)
css/style.css         foglio di stile (commentato, 12 sezioni)
report/               PDF dei bilanci e CSV degli indicatori
```

## Utilizzo
Aprire `index.html` in un browser. Prima della pubblicazione copiare nella cartella
`report/` i PDF ufficiali indicati in `report/LEGGIMI.txt`.

## Avvertenza
Progetto didattico, non ufficiale e non affiliato al Consorzio Melinda.
Marchi e documenti appartengono ai rispettivi titolari.
