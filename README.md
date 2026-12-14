# Griglie da 100

Un'app per allenare il calcolo a mente, ispirata al metodo delle **100 caselle** di Hideo Kageyama: tanti esercizi brevi, tutti i giorni, cronometrandosi.

**Apri l'app:** https://capallimone.github.io/Griglie100/

## Cosa si può allenare

- **Griglie**: addizioni, sottrazioni e moltiplicazioni su griglie 5×5 e 10×10.
- **Tabelline**: dalla tabellina del 2 a quella del 20, poi tabelline miste fino a 20×20. Prima di iniziare puoi ripassare la tabellina.
- **Percentuali**: dai calcoli di base (10%, 5%, 1%…) alle combinazioni, agli aumenti e sconti, fino allo scorporo dell'IVA e al prezzo pieno.
- **Divisioni**: tabelline al contrario, divisioni col resto e i trucchi per dividere a mente (: 4, : 5, : 25…).

Quando sbagli, nelle percentuali e nelle divisioni l'app ti mostra il trucco per arrivare al risultato.

## Livelli

In ogni modalità all'inizio è aperto solo il primo livello. Una partita è superata se fai al massimo 1 errore e stai sotto il tempo obiettivo. Dopo alcune partite superate si sblocca il livello successivo.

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
