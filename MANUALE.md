# Guida operativa per il docente: laboratorio Docker LAMP

Questa guida descrive la preparazione delle postazioni, le istruzioni da dare
agli studenti e le procedure di chiusura e recupero. L'obiettivo è usare un
Docker Engine condiviso sulla postazione, mantenendo separati i progetti Compose
e i dati dei diversi account Windows.

## 1. Modello di funzionamento e regole essenziali

- Ogni studente accede con il proprio account AD e lavora nella propria copia
  del progetto, collocata nella propria home.
- Compose ricava il nome del progetto dall'account Windows (`USERNAME`). Non
  serve chiedere agli studenti di impostare una variabile o usare `-p`.
- Container, reti e volumi Compose hanno nomi distinti per progetto/studente.
- L'immagine PHP è invece condivisa: `lamp-stack-web:8.5`. Sullo stesso Docker
  Engine si costruisce una volta e viene riutilizzata dagli altri account.
- Il Docker Engine resta condiviso: Docker Desktop può mostrare le risorse di
  tutti gli studenti. La separazione dei nomi non è un controllo di accesso.
  Gli studenti devono gestire il proprio progetto dal terminale e non fermare
  container sconosciuti dall'interfaccia di Docker Desktop.
- Le porte pubblicate sono fisse; sulla stessa postazione deve essere attivo un
  solo progetto alla volta. Un progetto dimenticato attivo può occupare le
  porte del successivo studente.
- `docker compose down` rimuove i container del progetto ma conserva i volumi
  dei database. `docker compose down -v` elimina anche quei dati e va usato
  solo per un azzeramento intenzionale.

I file web, Apache e gli script iniziali SQL sono nelle cartelle della copia
locale del progetto. I database usano volumi Docker nominati, separati dal nome
del progetto.

## 2. Preparazione iniziale di ogni postazione

Questa procedura va eseguita una volta per ogni PC (o Docker Engine), prima
dell'inizio del corso. Un'immagine locale non viene automaticamente condivisa
con gli altri PC.

### 2.1 Prerequisiti

Verificare che:

1. Docker Desktop sia installato e avviato in modalità Linux containers.
2. Docker Compose v2 sia disponibile (`docker compose version`).
3. La copia del repository sia accessibile agli account che la useranno.
4. Il proxy locale del PC host sia attivo su `localhost:3128`.
5. Il proxy consenta l'accesso dal motore Docker; dentro il container
   `localhost` indica il container, perciò `.env` usa
   `PROXY_HOST=host.docker.internal` e `PROXY_PORT=3128`.

Il file `.env` del progetto è già predisposto per questo proxy. Non inserire
username, password o token nei file versionati. Per i dettagli di rete vedere
[PROXY_SETUP.md](PROXY_SETUP.md).

### 2.2 Costruire e verificare l'immagine condivisa

Aprire PowerShell nella cartella del repository con un account Windows valido:

```powershell
docker compose config -q
docker compose build web
docker image inspect lamp-stack-web:8.5 --format '{{.Id}}'
```

La build installa PHP 8.5 e le librerie Composer comuni (Slim, slim/psr7 e
Plates). Non avvia i servizi del laboratorio. Una volta presente il tag
`lamp-stack-web:8.5`, i progetti degli altri account sullo stesso Engine
riutilizzano la stessa immagine senza rifare la build.

Per una verifica completa su una postazione campione, avviare lo stack,
controllare i servizi e poi arrestarlo:

```powershell
docker compose up -d
docker compose ps
docker compose down
```

Non aggiungere `-v` alla verifica: i volumi dei database vanno conservati.
Per controllare le pagine, usare gli indirizzi nella sezione [Servizi e
accessi](#6-servizi-e-accessi).

### 2.3 Aggiornamenti dell'immagine

Quando cambiano il Dockerfile o `apache-php/common-dependencies/composer.json`
e `composer.lock`, il docente aggiorna la copia del progetto e ricostruisce
l'immagine **una volta su ogni PC**:

```powershell
docker compose build web
```

Gli account che usano quel Docker Engine troveranno il nuovo tag condiviso.
Un container già avviato continua a usare l'immagine con cui è stato creato:
il relativo progetto va ricreato con `docker compose up -d --force-recreate web`.
Le modifiche ai file in `www/` non richiedono una build.

## 3. Preparazione prima di ogni lezione

### Checklist 

- [ ] Docker Desktop è avviato e il motore risulta pronto.
- [ ] Il proxy del PC è in esecuzione su `localhost:3128`.
- [ ] La copia del progetto contiene `.env` con
      `PROXY_HOST=host.docker.internal` e `PROXY_PORT=3128`.
- [ ] È stato deciso quali profili opzionali usare durante la lezione.
- [ ] Se l'immagine è stata aggiornata, `lamp-stack-web:8.5` è stata
      ricostruita sulla postazione.
- [ ] Il progetto della sessione precedente è stato arrestato; le porte
      necessarie sono libere.

### Gestione operativa dei profili

I profili attivano gruppi di servizi opzionali; il progetto LAMP base resta
sempre presente. La selezione si legge da `COMPOSE_PROFILES` nel file `.env`:

```dotenv
COMPOSE_PROFILES=
```

| Valore in `.env` | Servizi aggiunti allo stack base |
|---|---|
| vuoto (`COMPOSE_PROFILES=`) | Nessuno |
| `postgres` | PostgreSQL 19 e pgAdmin 4 |
| `mongodb` | MongoDB 8 e Mongo Express |
| `postgres,mongodb` | Entrambi i gruppi |

**Prima della lezione**

1. Scegliere i servizi richiesti dall'attività e impostare il valore desiderato
   in `COMPOSE_PROFILES` nel `.env`.
2. Poiché ogni studente ha una copia del progetto nella propria home, assicurarsi
   che il `.env` distribuito a tutti contenga la stessa selezione. Modificare
   solo la copia del docente non aggiorna automaticamente quelle degli studenti.
3. Verificare che non ci siano progetti ancora attivi. Se si sta cambiando una
   selezione già usata, eseguire prima `docker compose down` mantenendo nel file
   `.env` i profili della sessione precedente.
4. Solo dopo l'arresto, modificare `COMPOSE_PROFILES`; quindi verificare la
   configurazione e avviare lo stack:

   ```powershell
   docker compose config -q
   docker compose up -d
   docker compose ps
   ```

Gli studenti non devono cambiare autonomamente i profili: il docente prepara
il `.env` previsto per l'esercitazione. I dati dei servizi opzionali rimangono
nei rispettivi volumi nominati anche quando il profilo viene disattivato;
riattivandolo, lo stesso progetto ritrova i suoi dati. `docker compose down`
conserva i volumi, mentre `docker compose down -v` li cancella.

Non cambiare `COMPOSE_PROFILES` mentre i container sono attivi: Compose deve
ricevere la stessa configurazione usata per l'avvio per poter arrestare anche
i servizi del profilo precedente.

## 4. Istruzioni da dare agli studenti

Puoi consegnare queste istruzioni direttamente alla classe.

### Avvio

1. Accedere a Windows con il proprio account AD.
2. Aprire PowerShell nella cartella personale `docker_lamp`.
3. Avviare il proprio progetto:

   ```powershell
   docker compose up -d
   docker compose ps
   ```

4. Attendere che i servizi risultino avviati e aprire il sito:
   [http://localhost:9080](http://localhost:9080).

Gli studenti non devono impostare il nome del progetto, modificare
`USERNAME`, eseguire `docker compose build` o fermare container da Docker
Desktop. Se Compose segnala una porta occupata o un'immagine mancante, devono
avvisare il docente.

### Lavoro durante la lezione

- Salvare i file dell'esercizio nella cartella `www/` della propria copia.
- Le modifiche a PHP, HTML, CSS e JavaScript diventano visibili senza
  ricostruire l'immagine.
- Il PHP raggiunge MariaDB con hostname `database` (non `localhost`).
- Slim, slim/psr7 e Plates sono già disponibili e caricati automaticamente.
- Accedere solo ai servizi richiesti per l'esercizio; i servizi opzionali
  devono essere stati attivati dal docente in `.env`.

### Fine della lezione

Prima di uscire dall'account:

```powershell
docker compose down
```

Questo comando ferma e rimuove solo i container del progetto corrente e
conserva i dati dei database. **Non usare `docker compose down -v`** salvo
istruzione esplicita del docente: elimina i volumi e i dati associati.

## 5. Procedura di chiusura e gestione dei dati

### Cosa viene conservato

| Dato | Dove si trova | Effetto di `docker compose down` |
|---|---|---|
| Codice in `www/` | Cartella del progetto nella home dello studente | Rimane |
| Configurazione Apache e script SQL | Cartelle locali del progetto | Rimangono |
| Dati MariaDB | Volume nominato del progetto | Rimangono |
| Dati PostgreSQL/MongoDB e configurazione pgAdmin | Volumi nominati del progetto | Rimangono |
| Container e reti | Docker Engine condiviso | Vengono rimossi per quel progetto |

Il nome distinto dei volumi evita che un normale `down` di uno studente rimuova
i volumi di un altro progetto. I volumi sono però risorse del Docker Engine,
non cartelle nella home: definire una politica di backup e cancellazione a fine
corso.

### Azzeramento intenzionale di un progetto

Solo dopo aver verificato l'account e il progetto corretti, e dopo aver
salvato ciò che serve:

```powershell
docker compose down -v
```

Il comando elimina i volumi del progetto corrente. Non usare `docker system
prune --volumes` per la pulizia ordinaria del laboratorio: può rimuovere dati
di altri progetti.

### Controllo a fine sessione

Chiedere agli studenti di eseguire `docker compose down` prima di uscire.
Se qualcuno lo dimentica, farlo rientrare con il proprio account e lanciare il
comando dalla propria cartella del progetto. Non selezionare container a caso
in Docker Desktop: il motore è condiviso e i nomi possono non essere familiari.

## 6. Servizi e accessi

| Servizio | Indirizzo sul PC | Attivo |
|---|---|---|
| Sito PHP/Apache | [http://localhost:9080](http://localhost:9080) | Sempre |
| Apache HTTPS | [https://localhost:9443](https://localhost:9443) | Sempre; certificato autofirmato |
| phpMyAdmin | [http://localhost:8080](http://localhost:8080) | Sempre |
| MariaDB | `localhost:3306` | Sempre |
| pgAdmin 4 | [http://localhost:5050](http://localhost:5050) | Profilo `postgres` |
| PostgreSQL | `localhost:5432` | Profilo `postgres` |
| Mongo Express | [http://localhost:8081](http://localhost:8081) | Profilo `mongodb` |
| MongoDB | `localhost:27017` | Profilo `mongodb` |

Credenziali didattiche definite in `.env`:

| Servizio | Utente | Password | Database |
|---|---|---|---|
| MariaDB applicativo | `lamp_user` | `lamp_password` | `lamp_db` |
| MariaDB amministratore | `root` | `rootpassword` | — |
| pgAdmin | `admin@example.local` | `pgadmin_password` | — |
| PostgreSQL | `school_user` | `school_password` | `school_db` |
| MongoDB | `mongo_admin` | `mongo_password` | `admin` |
| Mongo Express | `admin` | `mongoexpress_password` | MongoDB |

Sono password di esempio per un laboratorio locale, non adatte a sistemi
esposti. Le variabili iniziali dei database hanno effetto solo alla creazione
del volume: modificarle in `.env` non cambia le credenziali di un volume già
inizializzato.

## 7. Risoluzione rapida degli imprevisti

| Problema | Cosa fare |
|---|---|
| Docker Desktop non è pronto | Avviarlo e attendere che il motore risulti attivo, poi riprovare `docker compose up -d`. |
| `USERNAME` mancante | Verificare che PowerShell sia stato aperto dalla sessione Windows dello studente; non impostare un nome progetto a mano. |
| Porta già in uso | Non fermare container sconosciuti. Chiedere allo studente precedente di eseguire `docker compose down` dal proprio progetto. |
| Build Composer/APT fallita | Verificare che il proxy host sia attivo su `localhost:3128` e che `.env` usi `host.docker.internal:3128`; consultare [PROXY_SETUP.md](PROXY_SETUP.md). |
| Immagine `lamp-stack-web:8.5` assente | Il docente esegue `docker compose build web` una volta su quel PC. |
| Pagina modificata non visibile | Verificare che il file sia in `www/`; per i normali file del progetto non serve rebuild. |
| PHP non raggiunge il database | Usare il nome del servizio (`database`, `postgres` o `mongodb`) come host interno, non `localhost`. |
| Database opzionale non compare | Controllare `COMPOSE_PROFILES` in `.env`; se lo si cambia, fare `down` e poi `up -d`. |

Comandi diagnostici da eseguire nella cartella del progetto interessato:

```powershell
docker compose ps
docker compose logs web
docker compose logs database
docker compose ls
```

`docker compose ls` mostra i progetti attivi sul Docker Engine condiviso; usarlo
per identificare un conflitto, non per arrestare alla cieca risorse altrui.

## 8. Manutenzione del materiale didattico

### Aggiornare le librerie PHP comuni

Le versioni sono definite in
`apache-php/common-dependencies/composer.json` e
`apache-php/common-dependencies/composer.lock`. Dopo aver modificato il manifest,
rigenerare il lockfile e aggiornare l'immagine:

```powershell
$deps = (Resolve-Path .\apache-php\common-dependencies).Path
docker run --rm --mount "type=bind,source=$deps,target=/app" --workdir /app composer:2 update --no-install --no-dev --no-interaction
docker compose build web
```

Ripetere la build su ogni PC del laboratorio: il tag comune è condiviso dagli
account sullo stesso Engine, non tra macchine diverse. Per aggiornare un
progetto già in esecuzione, ricreare il servizio web da quel progetto.

### Backup dei database

Per esempio, esportare MariaDB dalla cartella del progetto:

```powershell
docker compose exec -T database mariadb-dump -u root -prootpassword lamp_db > backup.sql
```

Conservare il backup in una posizione autorizzata e non pubblica. Prima di
consegnare o riutilizzare una postazione, stabilire con la scuola se mantenere,
archiviare o eliminare i volumi degli studenti.

## 9. Checklist sintetica per la lezione

**Prima**

- [ ] Proxy locale attivo su `localhost:3128`.
- [ ] Docker Desktop avviato.
- [ ] Profili opzionali corretti in `.env`.
- [ ] Immagine `lamp-stack-web:8.5` presente sulla postazione.
- [ ] Nessun progetto precedente occupa le porte.

**Durante**

- [ ] Ogni studente usa la propria sessione AD e la propria cartella.
- [ ] In caso di conflitto, nessuno ferma container sconosciuti.
- [ ] Per modifiche a `www/` non si ricostruisce l'immagine.

**Dopo**

- [ ] Ogni studente esegue `docker compose down`.
- [ ] Nessuno usa `down -v` senza autorizzazione.
- [ ] I dati da conservare sono sottoposti a backup secondo la policy del corso.
