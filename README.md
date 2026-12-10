# Calcolo reddito 2026 – NASpI + FSTA

**Online:** https://calcolo-reddito-2026.vercel.app

Pagina web statica (un solo file, `index.html`) che stima il **reddito complessivo 2026** di chi percepisce la **NASpI** insieme all'integrazione del **Fondo di Solidarietà per il Trasporto Aereo (FSTA)**.

## Come si usa

Apri `index.html` nel browser (oppure la versione pubblicata con GitHub Pages) e inserisci tre importi **lordi**, presi dal dettaglio pagamenti INPS (voce "INDENNITA +" nelle note del mandato):

| Campo | Cosa inserire |
|---|---|
| NASpI lorda di un mese da 30 giorni | Qualsiasi mese da 30 giorni, febbraio escluso |
| FSTA lorda dello stesso mese | L'integrazione FSTA relativa allo stesso mese |
| NASpI lorda di gennaio 2026 | Serve a stimare la FSTA arretrata di novembre 2025 |

Il risultato si aggiorna mentre scrivi. I valori restano salvati solo nel browser (`localStorage`), non vengono inviati da nessuna parte.

## Come viene calcolato

```
giornaliero  = (NASpI mese + FSTA mese) / 30
periodo      = giornaliero × 358        # dicembre 2025 – novembre 2026
FSTA nov '25 = giornaliero × 23 − NASpI gennaio × 23/30
reddito 2026 = periodo + FSTA nov '25
```

- **358 giorni**: 11 mesi × 30 giorni + febbraio a 28 (convenzione INPS).
- **FSTA di novembre 2025**: 23 giorni (dall'8 al 30/11/2025), pagata a marzo 2026 e quindi tassata nel 2026. Si ricava come differenza tra l'importo complessivo NASpI+FSTA e la NASpI di quel periodo, stimata con quella di gennaio (prima della riduzione del 3% mensile).
- Si assume che NASpI + FSTA restino costanti nel tempo: la FSTA integra la NASpI fino alla soglia prevista, compensando il décalage.

## Limiti

- Pensato per chi ha **iniziato la NASpI l'8/11/2025** e **non ha altri redditi nel 2026**.
- È una stima per cassa (pagamenti ricevuti nel 2026). Il dato ufficiale è quello della **Certificazione Unica INPS**.
- Non sostituisce la consulenza di un CAF o di un professionista.

## Pubblicazione

La pagina è pubblicata su **Vercel** come sito statico, senza build: basta servire `index.html`.

### In alternativa: GitHub Pages

Settings → Pages → *Deploy from a branch* → scegli il branch e la cartella `/ (root)`. Il file `.nojekyll` evita l'elaborazione Jekyll.

## Licenza

Distribuito con licenza [MIT](LICENSE): puoi usarlo, modificarlo e ridistribuirlo liberamente.
