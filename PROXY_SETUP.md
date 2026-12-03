# Proxy per Docker Desktop

## Configurazione del laboratorio

Il proxy locale è in ascolto sul PC host a `localhost:3128`. Da un container,
`localhost` indica il container stesso: per raggiungere il PC host si usa
`host.docker.internal`.

Il file `.env` è già predisposto con:

```dotenv
PROXY_HOST=host.docker.internal
PROXY_PORT=3128
```

Compose passa questi valori alla build dell'immagine web. Il Dockerfile li usa
per APT e Composer, quindi la prima build richiede che il servizio proxy sia
attivo. Gli studenti non devono inserire credenziali né modificare queste
variabili.

## Verifica prima della build

Avviare il servizio proxy sul PC host e controllare che ascolti sulla porta
indicata:

```powershell
Test-NetConnection -ComputerName localhost -Port 3128
```

Poi, dalla cartella del progetto, eseguire:

```powershell
docker compose config -q
docker compose build web
```

Se il test locale riesce ma la build segnala `connection refused` o timeout,
verificare con l'amministratore che il listener accetti connessioni provenienti
da Docker Desktop. Un servizio limitato al loopback di Windows potrebbe non
essere raggiungibile dalla rete virtuale Docker. Non esporre il proxy alla rete
esterna per risolvere il problema: limitare l'accesso secondo le indicazioni IT.

## Uso durante il laboratorio

L'immagine condivisa `lamp-stack-web:8.5` viene costruita una volta per ogni
Docker Engine e riutilizzata dagli account che usano quel motore. Quando cambia
Dockerfile o il lockfile Composer, il docente riavvia il proxy e ricostruisce
l'immagine una volta su ogni PC:

```powershell
docker compose build web
```

Non usare `--no-cache` per l'avvio ordinario: forza il nuovo download di tutti
i pacchetti e rallenta la preparazione. Le credenziali proxy non vanno inserite
in `Dockerfile`, `docker-compose.yml` o nei file versionati.

Questa configurazione serve alla **build** dell'immagine. Non configura
automaticamente il proxy per le richieste HTTP in uscita effettuate da
applicazioni PHP a container già avviati.
