Le api a disposizione del gestionale sono interrogabili via REST e resituiscono oggetti in JSON:

|Endpoint | Descrizione  | Parametri accettati  | Valori restituiti  |
|---|---|---|---|
| `GET api/consiglio/v1/auth`  | Esegue il login in base ai parametri inviati | `login` string nome utente <br> `password` string password in chiaro | LoginResult |
| `GET api/consiglio/v1/seduta/list`  | Restituisce la lista delle sedute presenti  |  `limit` integer limite della query <br>`offset` integer offset della query <br>`interval` string php DateInterval spec (vedi http://php.net/manual/en/dateinterval.construct.php) filtro per intervallo temporale rispetto alla data corrente <br> `state` integer o string  filtro per stato della seduta: <br> **sent**: Convocazione inviata  <br> **in_progress**: Seduta in corso  <br> **closed**: Seduta conclusa <br> `query` string filtro per query string | array di Seduta  |
| `GET api/consiglio/v1/seduta/:Id`  |  Restituisce la seduta di cui all’Id richiesto | `:Id `integer Id Seduta  | Seduta  |
|  GET api/consiglio/v1/seduta/:Id/odg | Restituisce l'ordine del giorno della seduta di cui all’Id richiesto |  `:Id` integer Id Seduta | array di Punto  |
|  GET /seduta/:Id/documenti |  Restituisce i documenti allegati alla seduta di cui all’Id richiesto | `:Id` integer Id Seduta  |  array di Allegato |
|   |   |   |   |
|   |   |   |   |

LoginResult
Seduta