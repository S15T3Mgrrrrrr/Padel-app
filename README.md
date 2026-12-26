# Padel

Poengteller for padel: Normal (2 vs 2 eller 1 vs 1), Americano og Mexicano, med historikk og spillerstatistikk.
Kjører på GitHub Pages: https://s15t3mgrrrrrr.github.io/Padel-app/

## Filer

| Fil / mappe | Hva |
|---|---|
| `index.html` | Selve appen. Øverst: stil og skjermene (HTML-mal). Nederst, i `<script type="text/x-dc">`: all logikk (poengtelling, turneringsoppsett, tabell, historikk). Det er her du redigerer. |
| `vendor/dc-runtime.js` | Kjøremiljøet som tegner malen i `index.html`. Ikke rediger. |
| `vendor/react*.js` | React 18.3.1. Ikke rediger. |
| `fonts/` | Fonten Archivo. |
| `icons/` | Hjemskjerm-ikonet (svart med hvit P). |

Data (kamper, spillere, oppsett) lagres i nettleseren under nøkkelen `padel.scorekeeper.v1`, knyttet til adressen over.
