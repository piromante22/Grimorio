# Cyclonic Trade: note di passaggio per Claude Code

Leggi questo file per intero prima di toccare qualsiasi cosa. Le richieste originali dell'utente, così come le ha scritte, sono in `RICHIESTE.md`.

## Cos'è il progetto

Cyclonic Trade è una web app per collezionisti di Magic: The Gathering, pensata soprattutto per lo scambio. La collezione serve ad alimentare il Trade binder (carte da scambiare o vendere) e la Wish List. L'utente non vuole competere con ManaBox e Moxfield sulla scansione: la funzione distintiva da curare è l'inserimento a voce.

- Pubblicazione: GitHub Pages, ramo `main`, cartella radice. Il repository si chiama `Grimorio` (nome storico, non rinominarlo).
- L'app è un unico file: `index.html` (HTML, CSS e JavaScript insieme, immagini incorporate in base64).
- Dati delle carte, immagini e prezzi: API di Scryfall, chiamate direttamente dal browser.
- I dati dell'utente stanno solo nel `localStorage` del browser. Non esistono ancora account né server.

## Chi è l'utente e come lavorare con lui

- Vive in Danimarca. Prezzi in euro e in corone danesi (cambio EUR-DKK da api.frankfurter.dev).
- Usa Android: tablet Samsung Galaxy S8+ e telefono Samsung A33. Non è chiaro se abbia un computer: assumi che lavori da tablet o telefono.
- Non è un programmatore. Scrivi in italiano, spiega in modo semplice e dai passaggi verificabili.
- Prima di ogni modifica verifica cosa esiste già. Se una funzione c'è e funziona, non toccarla. Intervieni solo su ciò che manca o è difettoso.
- Vuole accumulare più modifiche e farle insieme. Quando dice di non applicare ancora una modifica, annotala e aspetta.
- Ogni rilascio deve aumentare il numero di versione scritto in fondo alla pagina (elemento `#ver`, ora "versione 12"). Serve a lui per capire se sta guardando la versione nuova.
- Non perdere i suoi dati: ogni operazione che rimuove o sposta carte chiama `copia()` (salva in `localStorage` la chiave `grimorio_prima`, usata da "Annulla ultima rimozione"). Le eliminazioni chiedono doppia conferma.
- Non dire che una funzione "funziona" se non l'hai provata. Dichiara cosa hai verificato e cosa no.

## Regola critica sui dati

La chiave di `localStorage` è `grimorio`. Appartiene all'indirizzo di pubblicazione (origine). Se cambia l'indirizzo del sito (nome del repository, dominio, sottocartella), l'utente perde tutte le carte salvate nel browser. Non cambiare nome della chiave né indirizzo senza prima prevedere un export/import.

## Schema dei dati (oggetto `db`)

- `places`: oggetto `percorso -> [righe]`. Percorsi: `Collezione`, `Mazzi/Commander/...`, `Wish List`, `Trade binder`, `Vendite/In vendita/...` e così via, con sottocartelle libere.
- Riga: `{id, q, f, l, cond, m, pri, any, auto, d}` = id Scryfall, quantità, foil, lingua, condizione (NM, LP, MP, HP, DMG), `m` carta mancante (si vede sbiadita con "!" e non conta tra le possedute), `pri` priorità Wish List, `any: false` = edizione precisa, `auto` aggiunta automatica alla Wish List, `d` data di aggiunta.
- `cards`: dati ridotti per id (`slim()`): nome, `oid` (id oracle), set, numero, immagine, prezzi `eur` e `foil`, colori, tipo, testo, valore di mana, rarità, legalità (`leg`, `ban`, `res`).
- Altri campi: `folders`, `rate`, `view`, `vis` (Privata/Amici/Community per cartella), `zona`, `cover` (copertine), `deck` (formato e comandanti), `setf` (cartelle di set completi), `sold` (registro vendute), `trades` (scambi a due colonne), `lang` (it/en), `lastBackup`, `v2` (migrazione fatta).

## Funzioni già presenti (versione 12)

Home con valore complessivo, Smart Match (solo segnaposto) e tessere Mazzi e Trade binder; Collezione, Mazzi, Wish List, Trading Post (In vendita e Vendute), Trades (scambio a due colonne), Marketplace (solo impostazioni di visibilità, nulla viene condiviso).
Aggiunta carte con barra testo o codice (ACR 49), voce e foto; set completo con scelta di lingue e versioni alternative; importazione da testo, da CSV di ManaBox e da backup; filtri avanzati, ordinamento, raggruppamento, Visuale; selezione multipla (pressione prolungata) con spostamento tra cartelle; selezione e spostamento di cartelle intere, rinomina, eliminazione; formato del mazzo con controllo di legalità (Commander, con comandante e partner); "Sistema doppioni"; ricerca dalla Home che mostra in quali liste sta una carta; backup e ripristino; interfaccia italiano/inglese parziale.

## Grafica

- Solo nero e oro. Niente blu né emoji: le icone sono SVG a linea (classe `.i`, tratto dorato).
- Immagini di riferimento dell'utente e logo (vortice dorato con serratura): nelle variabili CSS `--vault`, `--portal`, `--deckbox`, `--binder`, `--binders`, `--decks` e nel titolo.
- Tutto deve essere navigabile: toccando un elemento si va alla pagina corrispondente. Barra in basso: Home, Collezione, Trades, Wish List, Market.

## Regole esterne da rispettare

Scryfall (https://scryfall.com/docs/api):
- Non si può far pagare l'accesso ai dati di Scryfall e il software deve creare valore aggiunto. Se l'app diventerà a pagamento, a pagamento può stare solo ciò che è proprio dell'app (sincronizzazione, amici, incroci), non la ricerca carte, i prezzi o le immagini.
- Non tagliare, deformare né alterare le immagini delle carte; non aggiungere marchi sopra.
- Rispettare i limiti di frequenza (la funzione `api()` aspetta 550 ms tra le chiamate). I prezzi si aggiornano una volta al giorno.

Wizards of the Coast (Fan Content Policy):
- Serve la dicitura che l'app è contenuto non ufficiale, non approvato né sostenuto da Wizards (il testo esatto è nella pagina della policy). **Non è ancora presente nell'app: aggiungerla è un lavoro da fare.**
- Prima di far pagare qualcuno, verificare con Wizards o con un consulente se la monetizzazione è consentita.

Da verificare: i prezzi usati sono quelli in euro di Scryfall, che l'utente ritiene corrispondere al trend Cardmarket. Controllare e dirlo chiaramente nell'interfaccia.

## Da verificare sul campo (non provato)

Scansione dal vivo con la fotocamera, dettatura a elenco, pressione prolungata e uscita dalla selezione, aspetto delle tessere con le immagini, importazione di un CSV vero di ManaBox, set completi con lingue diverse, controllo di legalità con carte reali. Il sideboard dei mazzi non è gestito; la regola Companion non è controllata.

## Come provare le modifiche

- Dopo ogni modifica estrai lo `<script>` principale e verifica la sintassi con `node --check`.
- Fai prove con dati inventati (`db` finto) e un ambiente minimo di DOM. Se hai un browser headless, guarda la pagina disegnata e controlla i colori.
- Non aggiungere dipendenze esterne se non servono. Le uniche librerie caricate da rete sono quella di riconoscimento testo (scansione) e i dati di Scryfall e Frankfurter.

## Pubblicazione

Il sito si aggiorna da `main`. Lavora su un ramo, poi l'utente unisce (merge) la richiesta di modifica in `main`. Dopo qualche minuto la pagina si aggiorna. Ricordagli sempre di controllare il numero di versione in fondo alla pagina e di fare "Salva backup" prima di aggiornare.

## Lavori da fare (in ordine di dipendenza)

1. Dicitura Wizards e credito a Scryfall nell'app.
2. Icona dell'app sulla schermata Home di Android (manifesto e icone, serve più di un file).
3. Traduzione inglese completa delle schermate nuove.
4. Fase 2: account (accesso con Google), sincronizzazione tra tablet e telefono, QR personale casuale e rigenerabile, richiesta d'amicizia da accettare, lista amici personale, visibilità privato/amici/community. Strumento previsto: Firebase, con regole di sicurezza. Account da creare insieme all'utente, un passaggio alla volta.
5. Fase 3: Smart Match tra amici (carte che io ho e loro cercano e viceversa), offerte ricevute/inviate/in corso e storico, "Disponibili" e conteggio corrispondenze nella Wish List.
6. Fase 4: Market (Esplora, Giocatori, Community) e ricerca per zona scelta dall'utente (es. Aarhus).
7. Amico di prova locale per vedere lo Smart Match prima degli account.
8. Nome definitivo: controllare marchi (TMview), store e dominio prima di impegnarsi.
