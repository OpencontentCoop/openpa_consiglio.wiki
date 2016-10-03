##Logica di rilevazione delle presenza per tipo e attore

 Il sistema salva distintamente tutte le rilevazioni che gli arrivano:

* dal partecipante, attraverso il bottone checkin/checkout
* dai beacons, che aiutano il segretario a rendicontare le presenze in aula
* dal segretario, che - de visu - controlla l'effettiva presenza dei partecipanti 

Il sistema considera il partecipante presente o assente in base all'ultima rilevazione ricevuta: tuttavia le rilevazioni effettuate dal segretario hanno priorità sulle rilevazioni dei beacons secondo lo schema di seguito esposto: 

![Schema di rilevazione presenza](https://github.com/OpencontentCoop/openpa_consiglio/raw/master/docs/logica_rilevazione_presenza.png)

Possiamo perciò dire che **l'intervento del segretario sulla presenza di un partecipante di fatto esclude la considerazione dei beacons**

###Visualizzare il dettaglio di rilevazione

Cliccando sul nome di un partecipante viene visualizzata la finestra di dettaglio rilevazioni che espone in maniera più dettagliata la timeline visibile nel su-descritto pannello presenze:

L'immagine seguente mostra un esempio di dettaglio:

* Il colore verde indica presenza, l'arancione assenza.
* Le icone sono colorate in base alla rilevazione che indicano (verde presente, arancio assente)
* La barra verticale del tempo viene colorata in base alla logica di rilevazione (verde presente, arancio assente)
* La tabella espone tutte le rilevazioni che il sistema ha ricevuto per il partecipante durante la seduta 