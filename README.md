# 🚀 LAMP Stack con Docker

Questo progetto configura un ambiente di sviluppo con Apache, PHP e MariaDB. PostgreSQL 19 con pgAdmin 4 e MongoDB 8 sono disponibili come servizi opzionali, attivabili tramite profili in `.env`.

Docenti: per preparare le postazioni e organizzare la lezione, seguire la
[guida operativa](MANUALE.md).

## 📋 Componenti

- **Apache 2.4** con PHP 8.5
- **Slim 4.16**, **slim/psr7 1.8.1** e **Plates 3.6** condivisi tra i progetti PHP
- **MariaDB 10.11** (compatibile MySQL)
- **phpMyAdmin** per MariaDB
- **PostgreSQL 19** e **pgAdmin 4** (profilo opzionale `postgres`)
- **MongoDB 8** e **Mongo Express** (profilo opzionale `mongodb`)
- **Volumi persistenti**, separati per progetto/studente

## 🛠️ Requisiti

- Docker Desktop installato e in esecuzione
- Docker Compose

Se Docker non fosse ancora installato andare al sito [www.docker.com](https://www.docker.com/) e scaricare la versione di Docker Desktop per il proprio sistema operativo, contiene anche Docker Compose.

**Attenzione**: l'installazione di Docker Desktop con alcune configurazioni di Windows, in particolare Windows 11 Pro, potrebbe creare problemi ([Docker Installer stuck on Verifyng Packages](https://github.com/docker/for-win/issues/13958)). La soluzione testata è quella di disabilitare la "Protezione dell'autorità di protezione locale" in Isolamento Core. Si consiglia inoltre di installare Docker Desktop con un profilo amministrativo.

## 🌐 Configurazione Proxy

La prima build richiede il proxy in esecuzione sul PC host alla porta `3128`.
Nel file `.env` è indicato come `host.docker.internal:3128` (da un container,
`localhost` indicherebbe il container stesso). Consulta
[PROXY_SETUP.md](PROXY_SETUP.md).

## 🚀 Avvio Rapido

1. **Clona o scarica questo progetto**
2. **Naviga nella cartella del progetto:**

   supponendo che la cartella sia stata scaricata sul desktop, apri un terminale sul desktop ed esegui il comando
   ```powershell
   cd docker_lamp
   ```

3. **Avvia tutti i servizi:**
   ```powershell
   docker compose up -d
   ```

   Compose usa automaticamente l'account Windows corrente per creare un progetto
   distinto per ogni studente; non serve impostare una variabile o passare `-p`.

4. **Verifica che i servizi siano attivi:**
   ```powershell
   docker compose ps
   ```

La prima esecuzione su ogni PC costruisce l'immagine condivisa
`lamp-stack-web:8.5` e scarica le dipendenze. Gli account e i progetti successivi
sullo stesso Docker Engine riutilizzano quell'immagine: container, reti e volumi
restano comunque separati per progetto. Per aggiornare l'immagine, il docente
esegue `docker compose build web`; gli studenti non devono ricostruirla a ogni
nuovo progetto.

### Librerie PHP condivise

Slim, slim/psr7 e Plates sono installate nell'immagine, fuori dalla cartella
`www/`, e il loro autoloader Composer è caricato automaticamente da PHP. Gli
studenti possono usare direttamente le classi senza `composer require` o un
`require` dell'autoloader nei singoli script:

```php
$app = Slim\Factory\AppFactory::create();
$templates = new League\Plates\Engine(__DIR__ . '/templates');
```

Le versioni per tutti sono definite in
`apache-php/common-dependencies/composer.json` e bloccate in
`apache-php/common-dependencies/composer.lock`.
Per aggiornare il bundle, il docente modifica i manifest e ricostruisce
l'immagine con `docker compose build web`.

### Attivare i database opzionali

Modifica `COMPOSE_PROFILES` nel file `.env` prima dell'avvio:

- Vuoto: solo lo stack LAMP.
- `postgres`: PostgreSQL e pgAdmin 4.
- `mongodb`: MongoDB e Mongo Express.
- `postgres,mongodb`: tutti i servizi.

Poi avvia con `docker compose up -d`. Per fermare lo stack, mantieni invariato
`COMPOSE_PROFILES` fino a dopo `docker compose down`; successivamente puoi
modificare i profili per l'avvio successivo.
Per la procedura del docente e il coordinamento dei profili tra le copie degli
studenti, consulta [MANUALE.md](MANUALE.md).

### Fine della lezione e conflitti

- Alla fine della lezione, dalla cartella del progetto, esegui `docker compose down`.
  Ferma e rimuove i container del tuo progetto, ma conserva i dati dei database
  MariaDB, PostgreSQL e MongoDB attivati.
- Non fermare container da Docker Desktop se non sei certo che siano tuoi: Docker
  Desktop può mostrare anche risorse appartenenti ad altri studenti.
- Se `docker compose up -d` segnala che una porta è già in uso, non arrestare
  container sconosciuti. Avvisa il docente: potrebbe essere rimasto attivo lo
  stack di una sessione precedente.
- Usa `docker compose down -v` solo quando vuoi davvero cancellare i dati dei
  database e le impostazioni pgAdmin del tuo progetto.

## 🌐 Accesso ai Servizi

| Servizio | URL                                | Descrizione |
|----------|------------------------------------|-------------|
| **Sito Web** | http://localhost:9080/welcome.html | Pagina principale |
| **PHP Test** | http://localhost:9080              | Test dello stack |
| **phpMyAdmin** | http://localhost:8080              | Gestione MariaDB |
| **HTTPS** | https://localhost:9443             | Versione sicura (certificato self-signed) |
| **pgAdmin 4** | http://localhost:5050 | Solo con profilo `postgres` |
| **PostgreSQL** | `localhost:5432` | Solo con profilo `postgres` |
| **MongoDB** | `localhost:27017` | Solo con profilo `mongodb` |
| **Mongo Express** | http://localhost:8081 | Solo con profilo `mongodb` |

## 🗄️ Credenziali Database

### MariaDB
- **Host:** `database` (interno) / `localhost:3306` (esterno)
- **Database:** `lamp_db`
- **Root Password:** `rootpassword`
- **User:** `lamp_user`
- **Password:** `lamp_password`

### phpMyAdmin
- **Username:** `lamp_user`
- **Password:** `lamp_password`

### PostgreSQL e pgAdmin 4
Attiva il profilo `postgres` in `.env`.

- **Host interno Compose:** `postgres:5432`
- **Database:** `school_db`
- **Utente:** `school_user`
- **Password:** `school_password`
- **pgAdmin URL:** http://localhost:5050
- **Login pgAdmin:** `admin@example.local` / `pgadmin_password`

In pgAdmin, aggiungi un server usando `postgres` come hostname e la porta `5432`.
Il dominio `.local` è autorizzato per questo ambiente didattico tramite la
configurazione `ALLOW_SPECIAL_EMAIL_DOMAINS` del container; non è un indirizzo
email da usare per la posta reale.

### MongoDB
Attiva il profilo `mongodb` in `.env`.

- **Host interno Compose:** `mongodb:27017`
- **Database da usare negli esercizi:** `school_db`
- **Utente amministratore:** `mongo_admin`
- **Password:** `mongo_password`
- **Autenticazione:** database `admin`
- **URI:** `mongodb://mongo_admin:mongo_password@localhost:27017/school_db?authSource=admin`
- **Mongo Express URL:** http://localhost:8081
- **Login Mongo Express:** `admin` / `mongoexpress_password`

Le credenziali riportate sono valori didattici locali, non adatti alla produzione.
Le variabili di inizializzazione vengono applicate quando il volume è creato per
la prima volta; modificarle in `.env` non cambia le credenziali di un database
già inizializzato.

## 📁 Struttura dei File

```
docker-for-school/
├── docker-compose.yml          # Configurazione principale
├── apache-php/
│   ├── Dockerfile             # Immagine Apache+PHP personalizzata
│   ├── php.ini                # Configurazione PHP
│   └── common-dependencies/
│       ├── composer.json      # Pacchetti PHP condivisi
│       └── composer.lock      # Versioni bloccate per tutti
├── apache-config/
│   └── 000-default.conf      # Configurazione Apache
├── www/
│   ├── index.php             # Pagina di test PHP
│   └── welcome.html          # Pagina di benvenuto
├── db-init/
│   └── 01-init.sql           # Script di inizializzazione DB
├── .env                        # Porte, credenziali e profili opzionali
├── MANUALE.md                 # Guida operativa per il docente
├── PROXY_SETUP.md             # Configurazione del proxy Docker
└── README.md                 # Questo file
```

## 🛠️ Comandi Utili

### Gestione dei Container

```powershell
# Avvia tutti i servizi
docker compose up -d

# Arresta i servizi di questo progetto (mantiene i dati dei database)
docker compose down

# Elimina i volumi, i dati dei database e la configurazione pgAdmin di questo progetto
docker compose down -v

# Visualizza i log
docker compose logs

# Visualizza i log di un servizio specifico
docker compose logs web
docker compose logs database

# Ricostruisci le immagini
docker compose build --no-cache

# Riavvia un singolo servizio
docker compose restart web
```

### Accesso ai Container

```powershell
# Accedi al container web (Apache+PHP)
docker compose exec web bash

# Accedi al container database
docker compose exec database bash

# Accedi a MariaDB come root
docker compose exec database mariadb -u root -p

# Accedi a PostgreSQL (con profilo postgres attivo)
docker compose exec postgres psql -U school_user -d school_db

# Apri la shell MongoDB (con profilo mongodb attivo)
docker compose exec mongodb mongosh -u mongo_admin -p mongo_password --authenticationDatabase admin
```

### Gestione dei Dati

```powershell
# Backup MariaDB
docker compose exec -T database mariadb-dump -u root -prootpassword lamp_db > backup.sql

# Ripristino MariaDB
Get-Content backup.sql | docker compose exec -T database mariadb -u root -prootpassword lamp_db

# Visualizza i volumi Docker
docker volume ls
```

## 📊 Sviluppo

### Aggiungere File Web
- Inserisci i tuoi file PHP/HTML nella cartella `www/`
- I cambiamenti sono immediatamente visibili (volume montato)

### Modificare la Configurazione PHP
- Modifica `apache-php/php.ini`
- Ricostruisci l'immagine: `docker compose build web`
- Riavvia: `docker compose restart web`

### Modificare la Configurazione Apache
- Modifica `apache-config/000-default.conf`
- Riavvia: `docker compose restart web`

### Database
- Gli script SQL nella cartella `db-init/` vengono eseguiti automaticamente
- I dati dei database sono conservati in volumi nominati per progetto/studente.
- `docker compose down` mantiene i volumi; `docker compose down -v` elimina
  database e configurazione pgAdmin del progetto corrente.

## 🔧 Personalizzazione

### Cambiare le Porte
Modifica i valori `WEB_PORT`, `HTTPS_PORT`, `DB_PORT`, `PHPMYADMIN_PORT`,
`POSTGRES_PORT`, `PGADMIN_PORT` e `MONGODB_PORT` nel file `.env`.
Per la UI Mongo Express, modifica anche `MONGO_EXPRESS_PORT`.

### Versioni Software
- **PHP:** Modifica `FROM php:8.5-apache` nel Dockerfile
- **MariaDB:** Modifica `image: mariadb:10.11` nel docker-compose.yml
- **PostgreSQL:** Modifica `image: postgres:19` nel docker-compose.yml
- **MongoDB:** Modifica `image: mongo:8.0` nel docker-compose.yml

### Rete Personalizzata
La rete `lamp_network` viene creata per il progetto e usa l'indirizzamento
automatico di Docker.

## 🔍 Risoluzione Problemi

### Container non si avvia
```powershell
# Controlla i log per errori
docker compose logs

# Verifica che le porte non siano occupate
netstat -an | findstr :9080
netstat -an | findstr :3306
netstat -an | findstr :5432
netstat -an | findstr :27017
```

### Errore di connessione al database
- Verifica che il profilo richiesto sia elencato in `COMPOSE_PROFILES` nel file `.env`.
- Attendi che il database sia completamente avviato.
- Controlla i log del servizio, ad esempio `docker compose logs postgres`.

### Problemi di permessi (Linux/Mac)
```bash
# Imposta i permessi corretti
sudo chown -R $USER:$USER www/
chmod -R 755 www/
```

## 📚 Risorse Utili

- [Documentazione Docker](https://docs.docker.com/)
- [Docker Compose Reference](https://docs.docker.com/compose/)
- [PHP Documentation](https://www.php.net/docs.php)
- [MariaDB Documentation](https://mariadb.org/documentation/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [MongoDB Documentation](https://www.mongodb.com/docs/)
- [pgAdmin Documentation](https://www.pgadmin.org/docs/)
- [Apache HTTP Server](https://httpd.apache.org/docs/)

## 🤝 Contribuire

Sentiti libero di aprire issue o pull request per migliorare questo setup!

---

**Buon sviluppo! 🎉**
