# Configurazione proxy per Docker LAMP Stack

Il proxy viene passato al Dockerfile durante la build dell'immagine PHP. Non
occorre modificare `docker-compose.yml`: Compose legge `PROXY_HOST` e
`PROXY_PORT` dal file `.env`.

## Configurazione nei laboratori

Il proxy in ascolto sulla macchina host alla porta `3128` va indicato così in
`.env`:

```dotenv
PROXY_HOST=host.docker.internal
PROXY_PORT=3128
```

`host.docker.internal` è il nome che permette al container di raggiungere
l'host Windows. Verificare che il proxy sia attivo prima di ricostruire
l'immagine.

## Ricostruire l'immagine

Da PowerShell, nella cartella che contiene `docker-compose.yml`:

```powershell
docker compose config -q
docker compose build --no-cache web
docker compose up -d
```

Durante la build, `apt-get` deve scaricare i pacchetti tramite il proxy.
Un errore di connessione o risoluzione del nome indica in genere un proxy non
attivo, un host/porta non corretti o una regola firewall.

## Disabilitare o cambiare il proxy

Per disabilitarlo, lasciare vuote `PROXY_HOST` e `PROXY_PORT` in `.env`; per
cambiarlo, indicare host e porta corretti. In entrambi i casi ricostruire
l'immagine con `docker compose build --no-cache web`. Non inserire credenziali
del proxy nei file condivisi o nel repository.
