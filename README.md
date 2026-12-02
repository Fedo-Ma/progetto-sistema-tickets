# progetto-sistema-tickets
Sistema di creazione, salvataggio, ricerca, visualizzazione e chiusura dei ticket realizzato in Python e JSON

### Come funziona
Il programma è uno script Python da terminale che gestisce i ticket salvandoli in un file locale `tickets.json` sotto forma di lista di oggetti JSON.

* All'avvio prova a leggere `tickets.json`; se il file non esiste o non è leggibile, inizializza una lista vuota in memoria.
* Ogni nuovo ticket riceve un `ID` calcolato come `len(tickets) + 1` e viene salvato con i campi `ID`, `Problema`, `Assegnato` e `Stato problema`, scrivendo subito le modifiche su `tickets.json` con formattazione indentata (`indent=4`).
* Il menu principale (`strt()`) ripete la scelta in un ciclo fino all'uscita (`5`), instradando le opzioni `1–4` tramite il dizionario `options` verso le rispettive funzioni.
* La chiusura (`CloseTicket`) cerca il ticket per `ID` numerico, mostra i suoi valori e, se si conferma con `1`, imposta `Stato problema` su `"Closed"` in memoria.
* La ricerca (`SearchTicket`) cerca un ticket per `ID` numerico e stampa i valori del record trovato.

### Come utilizzarlo
* Assicurati di avere Python installato e tieni `ticket.py` (e, se vuoi partire da dati di esempio, `tickets.json`) nella stessa cartella.
* Avvia lo script da terminale con `python ticket.py`.
* Scegli un'operazione dal menu inserendo un numero da `1` a `5`:
  * `1 - Create Ticket`: inserisci descrizione del problema (`Write a problem`), stato (`Basso/Normale/Alto/Critico`) e destinatario (`A chi assegnato il problema?`).
  * `2 - Show Tickets`: visualizza l'elenco dei ticket presenti (`ID | Problema | Stato problema | Assegnato`) oppure `No tickets found` se la lista è vuota.
  * `3 - Close Ticket`: inserisci l'`ID` numerico del ticket e digita `1` per impostarne lo stato su `"Closed"`, oppure `0` per annullare.
  * `4 - Search Ticket`: inserisci l'`ID` numerico per visualizzare i valori del ticket corrispondente.
  * `5 - Exit`: stampa `Bye!` e termina il programma.