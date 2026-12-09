# Radici & Roccia

Pagina web dedicata alla sostenibilità del **Consorzio Melinda**, il consorzio delle
cooperative frutticole della Val di Non e della Val di Sole (Trentino). La pagina racconta
le principali azioni descritte nel Bilancio di Sostenibilità 2023 e permette di scaricare
i bilanci in PDF.

| | |
|---|---|
| **Autore** | Carmine Rea |
| **Corso di laurea** | Informatica per le Aziende Digitali (L-31), Università Telematica Pegaso |
| **Tema** | n. 3 – Tecnologia web per la sostenibilità d’impresa |
| **Traccia** | n. 17 – Sviluppo di una pagina web per il download dei report di sostenibilità di un’impresa del settore primario |

**Sito online:** https://carminerea9926.github.io/radici-e-roccia-carmine-rea/

## Il progetto in breve
Il nome viene dalle due cose che mi hanno colpito di più leggendo il bilancio: i meleti di
montagna e le celle frigorifere scavate nella roccia di una miniera di dolomia. La pagina
segue proprio questo percorso, dal frutteto alla roccia, in cinque tappe.

Ho scelto di usare **solo HTML e CSS**, senza JavaScript, librerie o font esterni:
la pagina pesa poche decine di kB e si carica bene anche con connessioni lente.

## Caratteristiche
- Struttura semantica e attenzione all’accessibilità (WCAG 2.1): link per saltare al contenuto, focus visibile, contrasti verificati
- Download dei bilanci con l’attributo `download`, sempre affiancato dal link alla fonte ufficiale
- Filtro dei documenti e cambio di colori «per stagione» realizzati in CSS con `:has()`
- Layout responsivo (Grid, Flexbox, `clamp()`), tema scuro automatico, riduzione del movimento, versione per la stampa
- Indicatori del bilancio scaricabili in formato CSV

## Struttura
```
index.html            pagina principale, con commenti
css/style.css         foglio di stile, diviso in 12 sezioni commentate
report/               bilanci in PDF e indicatori in CSV
```

## Fonti
- Consorzio Melinda, *Bilancio di Sostenibilità 2023* (dati dell’esercizio 2021/22)
- Consorzio Melinda / APOT, *Trentino Frutticolo Sostenibile* (2017)
- Sito del consorzio, sito delle celle ipogee e archivio dei bilanci APOT

I PDF nella cartella `report/` sono copie dei documenti pubblicati sul sito del consorzio:
li ho inseriti nel progetto perché l’attributo `download` funziona solo con file dello
stesso dominio della pagina.

## Avvertenza
Progetto didattico, non ufficiale e non affiliato al Consorzio Melinda.
Marchi e documenti appartengono ai rispettivi titolari.
