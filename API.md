Le api a disposizione del gestionale sono interrogabili via REST con autenticazione base e resituiscono oggetti in JSON:

|Endpoint | Descrizione  | Parametri accettati  | Valori restituiti  |
|---|---|---|---|
| `GET api/consiglio/v1/auth`  | Esegue il login in base ai parametri inviati | `?login` string nome utente <br> `?password` string password in chiaro | LoginResult |
| `GET api/consiglio/v1//utente/:Id`  | Restituisce l'utente di cui all’Id richiesto | `:Id `integer Id Utente | Politico |
| `GET api/consiglio/v1//utente/:Id/latest_data`  | Restituisce le informazioni aggiornate dell'utente di cui all’Id richiesto nel contesto dell'utlima seduta/punto/votazione svolta | `:Id `integer Id Utente | LatestData |
| `GET api/consiglio/v1/seduta/list`  | Restituisce la lista delle sedute presenti  |  `?limit` integer limite della query <br>`?offset` integer offset della query <br>`?interval` string [DateInterval](http://php.net/manual/en/dateinterval.construct.php) filtro per intervallo temporale rispetto alla data corrente <br> `?state` integer o string  filtro per stato della seduta<br> `?query` string filtro per query string | array di Seduta  |
| `GET api/consiglio/v1/seduta/:Id`  |  Restituisce la seduta di cui all’Id richiesto | `:Id `integer Id Seduta  | Seduta  |
|  `GET api/consiglio/v1/seduta/:Id/odg` | Restituisce l'ordine del giorno della seduta di cui all’Id richiesto |  `:Id` integer Id Seduta | array di Punto  |
|  `GET /seduta/:Id/documenti `|  Restituisce i documenti allegati alla seduta di cui all’Id richiesto | `:Id` integer Id Seduta  |  array di Allegato |
|  `GET /seduta/:Id/presenze` |  Restituisce i marcatori di presenza registrati nella seduta di cui all’Id richiesto |  `start_time` integer timestamp <br>  `in_out` booelan marcatura presente/assente <br> `type` string tipo di rilevazione <br> `user_id` integer filtro per utente | array di Presenza |
|  `GET /seduta/:Id/presenze/:UserId` | Restiruisce l'ultimo marcatore di presenza per ciscun tipo per l'utente UserId  nella seduta di cui all’Id richiesto |   |   |

LoginResult
Politico
LatestData
Seduta
Allegato
Punto
Presenza