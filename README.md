# 🚀 LAMP Stack con Docker

> **Versione aggiornata disponibile:** questo branch `main` mantiene la configurazione
> precedente. La branch [`v2`](https://github.com/ProfAndreaPollini/docker_lamp/tree/v2)
> aggiunge PHP 8.5, Composer con Slim, slim/psr7 e Plates già disponibili,
> PostgreSQL 19 con pgAdmin 4, MongoDB con interfaccia web e documentazione aggiornata.
>
> Per installare V2 in una nuova cartella, da PowerShell:
> ```powershell
> git clone --branch v2 --single-branch https://github.com/ProfAndreaPollini/docker_lamp.git docker_lamp-v2
> cd docker_lamp-v2
> docker compose config -q
> docker compose up -d
> ```
> Prima di avviare V2, arresta lo stack `main` dalla sua cartella con
> `docker compose down`. Entrambe le branch usano lo stesso nome progetto per
> account: V2 riutilizzerà quindi il volume MariaDB `db_data` esistente. Fai un
> backup prima di passare a V2; `down -v` cancella i dati del volume.
> Consulta la [Guida utente](GUIDA_UTENTE.md) per questa configurazione `main`.

Questo progetto configura un ambiente di sviluppo completo LAMP (Linux, Apache, MySQL/MariaDB, PHP) utilizzando Docker e Docker Compose.

## 📋 Componenti

- **Apache 2.4** con PHP 8.2
- **MariaDB 10.11** (compatibile MySQL)
- **phpMyAdmin** per la gestione del database
- **Rete Docker personalizzata**
- **Volumi persistenti per i dati**

## 🛠️ Requisiti

- Docker Desktop installato e in esecuzione
- Docker Compose

Se Docker non fosse ancora installato andare al sito [www.docker.com](https://www.docker.com/) e scaricare la versione di Docker Desktop per il proprio sistema operativo, contiene anche Docker Compose.

**Attenzione**: l'installazione di Docker Desktop con alcune configurazioni di Windows, in particolare Windows 11 Pro, potrebbe creare problemi ([Docker Installer stuck on Verifyng Packages](https://github.com/docker/for-win/issues/13958)). La soluzione testata è quella di disabilitare la "Protezione dell'autorità di protezione locale" in Isolamento Core. Si consiglia inoltre di installare Docker Desktop con un profilo amministrativo.

## 🌐 Configurazione Proxy

Il file `.env` è preconfigurato per il proxy dei laboratori (`host.docker.internal:3128`).
Fuori da tale ambiente, svuota `PROXY_HOST` e `PROXY_PORT` in `.env` oppure imposta
i valori corretti. Consulta [PROXY_SETUP.md](PROXY_SETUP.md).

## 🚀 Avvio Rapido

1. **Clona o scarica questo progetto**
2. **Naviga nella cartella del progetto:**

   supponendo che la cartella sia stata scaricata sul desktop, apri un terminale sul desktop ed esegui il comando
   ```powershell
   cd docker_lamp
   ```

3. **Valida la configurazione e avvia i servizi:**
   ```powershell
   docker compose config -q
   docker compose up -d
   ```

   Il file `.env` nella cartella del progetto configura porte, credenziali, rete,
   fuso orario e proxy per la build. Compose usa l'account Windows corrente come
   nome del progetto, senza dover impostare una variabile manualmente.

4. **Verifica che i servizi siano attivi:**
   ```powershell
   docker compose ps
   ```

### Fine della lezione e conflitti

- Alla fine della lezione, dalla cartella del progetto, esegui `docker compose down`.
  Ferma e rimuove i container del tuo progetto, ma conserva i dati dei database.
- Non fermare container da Docker Desktop se non sei certo che siano tuoi: Docker
  Desktop può mostrare anche risorse appartenenti ad altri studenti.
- Se `docker compose up -d` segnala che una porta è già in uso, non arrestare
  container sconosciuti. Avvisa il docente: potrebbe essere rimasto attivo lo
  stack di una sessione precedente.
- Usa `docker compose down -v` solo quando vuoi davvero cancellare i dati dei
  database del tuo progetto.

## 🌐 Accesso ai Servizi

| Servizio | URL                                | Descrizione |
|----------|------------------------------------|-------------|
| **Sito Web** | http://localhost:9080/welcome.html | Pagina principale |
| **PHP Test** | http://localhost:9080              | Test dello stack |
| **phpMyAdmin** | http://localhost:8080              | Gestione database |
| **Mailcatcher** | http://localhost:1080             | Interfaccia per le email di test |
| **HTTPS** | https://localhost:9443             | Versione sicura (certificato self-signed) |

## 🗄️ Credenziali Database

### MariaDB
- **Host:** `database` (interno) / `localhost:3306` (esterno, porta configurabile)
- **Database:** `lamp_db`
- **Root Password:** `rootpassword`
- **User:** `lamp_user`
- **Password:** `lamp_password`

Le credenziali predefinite sono definite in `.env`; se vengono modificate, aggiorna
anche gli esempi o usa i valori configurati lì.

### phpMyAdmin
- **Username:** `lamp_user`
- **Password:** `lamp_password`

## 📁 Struttura dei File

```
docker-for-school/
├── docker-compose.yml          # Configurazione principale
├── apache-php/
│   ├── Dockerfile             # Immagine Apache+PHP personalizzata
│   └── php.ini               # Configurazione PHP
├── apache-config/
│   └── 000-default.conf      # Configurazione Apache
├── www/
│   ├── index.php             # Pagina di test PHP
│   └── welcome.html          # Pagina di benvenuto
├── db-init/
│   └── 01-init.sql           # Script di inizializzazione DB
└── README.md                 # Questo file
```

## 🛠️ Comandi Utili

### Gestione dei Container

```powershell
# Avvia tutti i servizi
docker compose up -d

# Arresta i servizi di questo progetto (mantiene i dati dei database)
docker compose down

# Elimina anche i volumi e i dati dei database di questo progetto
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
# Accedi al servizio web (Apache+PHP)
docker compose exec web bash

# Accedi al servizio database
docker compose exec database bash

# Accedi a MariaDB come root
docker compose exec database mariadb -u root -p
```

### Gestione dei Dati

```powershell
# Backup del database (cmd.exe; sostituire i valori se diversi da .env)
cmd /c "docker compose exec -T database mariadb-dump -u root -prootpassword lamp_db > backup.sql"

# Ripristino del database
cmd /c "docker compose exec -T database mariadb -u root -prootpassword lamp_db < backup.sql"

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
- I dati sono persistenti nel volume Docker `db_data` del progetto Compose corrente

## 🔧 Personalizzazione

### Cambiare porte, credenziali e rete
Modifica i valori corrispondenti nel file `.env` (per esempio `WEB_PORT`,
`DB_PORT`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` o `SUBNET`), quindi
verifica la configurazione con `docker compose config -q`. Se rinomini
`MYSQL_DATABASE`, aggiorna anche i riferimenti a `lamp_db` in
`db-init/01-init.sql`, che contiene i dati e le tabelle di esempio.

Le variabili `MYSQL_*` inizializzano il database solo quando il volume è vuoto:
modificarle non cambia automaticamente le credenziali o i database già presenti.
Per non perdere dati, non cancellare il volume come metodo per applicare una modifica.

### Versioni Software
- **PHP:** Modifica `FROM php:8.2-apache` nel Dockerfile
- **MariaDB:** Modifica `image: mariadb:10.11` nel docker-compose.yml

### Rete Personalizzata
La rete `lamp_network` usa la subnet definita da `SUBNET` in `.env` (predefinita
`172.20.0.0/16`). Scegli una rete non in conflitto con le altre reti Docker
della macchina.

## 🔍 Risoluzione Problemi

### Container non si avvia
```powershell
# Controlla i log per errori
docker compose logs

# Verifica che le porte non siano occupate
netstat -an | findstr :9080
netstat -an | findstr :3306
```

### Errore di connessione al database
- Aspetta che MariaDB sia completamente avviato
- Verifica le credenziali in `.env` e che corrispondano al volume MariaDB già inizializzato
- Controlla i log: `docker compose logs database`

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
- [Apache HTTP Server](https://httpd.apache.org/docs/)

## 🤝 Contribuire

Sentiti libero di aprire issue o pull request per migliorare questo setup!

---

**Buon sviluppo! 🎉**
