Vengono notificati in broadcast oggetti con struttura:

```
{
  sa:         "identificativo istanza OpenPA",
  identifier: "identificativo dell'evento",
  data:       {...}
}
```

| Identificativo | Sorgente | Data |
|---|---|---|
| show_votazione | Azione dal cruscotto | Votazione |
| show_presenze | Azione dal cruscotto | Seduta |
| show_punto | Azione dal cruscotto | Punto |
| start_punto | Azione dal cruscotto | Punto |
| stop_punto | Azione dal cruscotto | Punto |
| presenze | Inserimento di un marcatore di presenza | Presenza |
| start_seduta | Azione dal cruscotto | Seduta |
| stop_seduta | Azione dal cruscotto | Seduta |
| start_votazione | Azione dal cruscotto | Votazione |
| voto | Inserimento di un voto | Voto |