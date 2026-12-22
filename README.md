# Griglie da 100

Un'app per allenare il calcolo a mente, ispirata al metodo delle **100 caselle** di Hideo Kageyama: tanti esercizi brevi, tutti i giorni, cronometrandosi.

**Apri l'app:** https://capallimone.github.io/Griglie100/

## Cosa si può allenare

- **Griglie da 100** (dal Menu): addizioni, sottrazioni e moltiplicazioni su griglie 5×5 e 10×10, a tempo.
- **Addizioni e sottrazioni (+ −)**: entro il 20, con lo stesso allenamento delle tabelline. Le famiglie seguono le strategie classiche: amici del 10, più 2, più 10, doppi, più 9, poi più 5, 3, 4, 8, 6 e 7. Dopo arrivano i livelli **a due cifre**: uno guidato, poi senza riporto, con riporto e prestito, compensazione (…9, …8) e misto.
- **Tabelline**: un **Allenamento** unico, con moltiplicazioni e divisioni insieme (7 × 8 e 56 : 7). Ogni partita ha 8 calcoli della famiglia nuova e 12 di ripasso, scelti tra i più deboli e quelli che non vedi da tempo. Le famiglie entrano una alla volta, in ordine di difficoltà: 2, 10, 5, 4, 3, 9, 6, 8, 7, poi dall'11 al 20. Con **Ripeti una tabellina** puoi insistere sulle moltiplicazioni di una tabellina in particolare.
- **Percentuali**: si parte da un livello guidato, in cui ogni passo spiega come ragionare, poi dai calcoli di base (10%, 5%, 1%…) alle combinazioni, agli aumenti e sconti, fino allo scorporo dell'IVA e al prezzo pieno.
- **Divisioni**: divisioni col resto e trucchi per dividere a mente (: 4, : 5, : 25…).

Quando sbagli, nelle percentuali e nelle divisioni l'app ti mostra il trucco per arrivare al risultato.

## Livelli

In ogni modalità all'inizio è aperto solo il primo livello.

- **Tabelline**: ogni calcolo è seguito uno per uno. Diventa *automatico* dopo tre risposte giuste di fila, ognuna in meno di 4 secondi (5 col pennino). Quando il 90% dei calcoli della famiglia nuova è automatico, nell'allenamento entra la famiglia successiva. Nello Storico la *Tavola dei calcoli* mostra a colori cosa è automatico, cosa è in corso e cosa è da rivedere.
- **Griglie, Percentuali e Divisioni**: una partita è superata con al massimo 1 errore e sotto il tempo obiettivo. Dopo 3 partite superate si apre il livello successivo.
- Alcuni livelli richiedono una famiglia di tabelline: per esempio Moltiplicazioni 5×5, Percentuali «Combinazioni» e Divisioni col resto si aprono dopo la Famiglia del 7, cioè tutte le tabelline fino al 10.

## Come si scrivono i risultati

- **Pennino** (tablet): scrivi il numero nel riquadro e l'app riconosce le cifre scritte a mano.
- **Tastierino a schermo** (telefono): compare da solo sugli schermi piccoli e si può attivare o disattivare dal Menu.
- **Tastiera** (computer): numeri normali o tastierino numerico. Invio fa partire una nuova partita.

Se l'app non legge bene una tua cifra, vai su **Menu → Insegna la scrittura** e scrivila 4–5 volte: imparerà la tua calligrafia.

## Installarla come app

Apri il link con Chrome sul telefono o sul tablet, poi menu ⋮ → **Installa app**. Dopo l'installazione l'app si apre a schermo intero e funziona anche senza internet.

## I tuoi dati

Storico, record, livelli sbloccati e campioni della tua scrittura restano **solo sul tuo dispositivo**: non vengono inviati da nessuna parte. Ogni dispositivo e ogni browser hanno quindi un proprio storico.

## Note tecniche

- Una sola pagina HTML, senza server e senza account.
- Il riconoscimento delle cifre usa una piccola rete neurale addestrata sul dataset MNIST (`model.json`), che gira interamente nel browser.
- `sw.js` e `manifest.webmanifest` rendono l'app installabile e utilizzabile offline.
