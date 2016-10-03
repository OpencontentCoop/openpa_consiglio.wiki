Il gestionale è interamente prodotto in eZ Publish-OpenPA: 
* permette un crud dei contenuti informativi utilizzati da OpenPA Consiglio, attraverso le api di eZ Publish attraverso le visualizzazioni di oceditorialstuff,
* espone l'accesso web ad una area riservate ad useo dei politici, dei referenti e della segreteria per il confezionamento delle sedute e l'inserimento di allegati e osservazioni nel corso del ciclo di vita di una seduta.
* espone pubblicamente delle [API](API) in json per comunicare con le app, 
* comunica con un'istanza nodejs locale per l'aggiornamento in tempo reale del cruscotto e del monitor.

## I contenuti informativi previsti da OpenPA Consiglio.
### Seduta
La seduta è il contenitore informativo di quanto occorre all'organo politico per poter svolgere una seduta.

Il ciclo di vita di una seduta prevede 4 stati principali:
* **Non visibile** <br> la seduta è in fase di elaborazione è visibile unicamente alla segreteria e non è ancora stata calendarizzata ufficialmente. In questa fase avviene la fase istruttoria preliminare dove il presidente dell'organo politico con il segretario impostano la prima bozza dell'ordine del giorno. Quando si è definito l'odg di massima e l'ordine degli invitati la seduta passa alla fase successiva
* **Non confermata** <br> la seduta è ancora in fase di istruttoria ma è consultabile dai politici. Lo stato serve a informare i partecipanti che sta per essere calendarizzato l'ordine del giorno. Nello stato corrente sono operative le notifiche  ai consiglieri della pubblicazione e delle modifiche dei punti dell'ordine del giorno. I consiglieri possono inserire osservazioni.
* **Convocata** <br> la seduta è convocata quando è stato asseganto ad essa un numero di protocollo.
* **No email** <br> stato in cui è sospeso l'invio di notifiche relative ai punti ad eccezione di quelle riguardanti la modifica degli allegati la pubblicazione di un'osservazione e la puubblicazione nuovo punto
* **In corso** <br> la seduta si sta svolgendo, tutte le interazioni sono effettuabili dal Cruscotto del segretario e visibili nel Monitor di sala
* **Conclusa** <br> la seduta è stata celebrata. Sono acessibili in questo stato le statstiche sulle presenze e i dati dei verbali e delle votazioni

* Convocazione della seduta
* Referenti della seduta
* Punto della seduta
* Documento allegato al punto della seduta
* Osservazione sul punto della seduta
* Audizione
* Utente Politico
* Utente Tecnico
* Invito a una seduta 
* Materia del punto alla seduta
* Votazione
* Voto
* Area collaborativa

