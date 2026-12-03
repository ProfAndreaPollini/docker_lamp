# 📚 Guida utente - LAMP Stack

## 🎯 Introduzione

Questo progetto fornisce un ambiente LAMP (Linux, Apache, MySQL, PHP) completo utilizzando Docker, ideale per l'insegnamento dello sviluppo web e la gestione di database. Lo stack è pre-configurato e pronto all'uso per studenti e docenti.

## 🏗️ Architettura dello Stack

### Componenti Installati

| Componente | Versione | Descrizione | Porta |
|------------|----------|-------------|-------|
| **Apache** | 2.4.62 | Web server con SSL abilitato | 9080 (HTTP), 9443 (HTTPS) |
| **PHP** | 8.2.28 | Linguaggio di programmazione server-side | - |
| **MariaDB** | 10.11.13 | Database server (compatibile MySQL) | 3306 |
| **phpMyAdmin** | Latest | Interfaccia web per gestione database | 8080 |

### 🐳 Struttura Docker

```
docker-for-school/
├── docker-compose.yml          # Orchestrazione dei servizi
├── apache-php/
│   ├── Dockerfile             # Immagine personalizzata Apache+PHP
│   └── php.ini               # Configurazione PHP
├── apache-config/
│   ├── 000-default.conf      # Configurazione Apache (HTTP/HTTPS)
│   └── ssl-default.conf      # Template SSL (di riferimento)
├── db-init/
│   └── 01-init.sql           # Script inizializzazione database
└── www/
    ├── index.php             # Pagina di test dello stack
    └── welcome.html          # Pagina HTML di benvenuto
```

## 🚀 Come Avviare lo Stack

### Prerequisiti
- Docker Desktop installato
- PowerShell o terminale Windows

### Comandi Base

```powershell
# Verifica la configurazione Compose e i valori letti da .env
docker compose config -q

# Avvio di tutti i servizi
docker compose up -d

# Controllo stato servizi
docker compose ps

# Visualizzazione log
docker compose logs web
docker compose logs database

# Arresto servizi
docker compose down

# Ricostruzione dell'immagine dopo modifiche al Dockerfile, al proxy o al timezone
docker compose up -d --build web
```

`docker compose config -q` non stampa nulla quando la configurazione è valida;
in caso di errore, correggere `.env` o `docker-compose.yml` prima di avviare lo stack.

## Configurazione del file `.env`

Compose carica automaticamente `.env` dalla cartella del progetto. Le impostazioni
predefinite sono:

| Variabile | Valore predefinito | Utilizzo |
|---|---|---|
| `MYSQL_ROOT_PASSWORD` | `rootpassword` | Password amministratore MariaDB |
| `MYSQL_DATABASE` | `lamp_db` | Database applicativo |
| `MYSQL_USER` / `MYSQL_PASSWORD` | `lamp_user` / `lamp_password` | Credenziali PHP e phpMyAdmin |
| `WEB_PORT` / `HTTPS_PORT` | `9080` / `9443` | Porte host per HTTP e HTTPS |
| `DB_PORT` | `3306` | Porta host per MariaDB |
| `PHPMYADMIN_PORT` | `8080` | Porta host per phpMyAdmin |
| `MAILCATCHER_WEB_PORT` / `MAILCATCHER_SMTP_PORT` | `1080` / `1025` | Porte host per Mailcatcher |
| `SUBNET` | `172.20.0.0/16` | Subnet della rete Docker del progetto |
| `TZ` | `Europe/Rome` | Fuso orario dei servizi e di PHP |
| `PROXY_HOST` / `PROXY_PORT` | `host.docker.internal` / `3128` | Proxy host usato durante la build PHP |

Modifica solo i valori necessari e poi esegui `docker compose config -q`.
Le porte host devono essere libere; la subnet non deve sovrapporsi a un'altra rete
Docker della macchina.

Le variabili `MYSQL_*` inizializzano MariaDB solo quando il volume dati è vuoto.
Se si modificano dopo il primo avvio, il database esistente non cambia
automaticamente credenziali o database. Non usare `docker compose down -v` per
applicare tali modifiche: quel comando elimina il volume e tutti i dati in esso.
Se si cambia `MYSQL_DATABASE`, aggiornare anche `db-init/01-init.sql`: lo script
di esempio contiene riferimenti espliciti a `lamp_db`.

Il proxy configurato nel file `.env` deve essere attivo e raggiungibile dall'host
durante la build dell'immagine PHP. Se si cambia proxy o `TZ`, ricostruire il
servizio web con `docker compose up -d --build web`.

## 🌐 Accessi Web

| Servizio | URL | Credenziali | Descrizione |
|----------|-----|-------------|-------------|
| **Sito Web HTTP** | http://localhost:9080 | - | Pagine web degli studenti |
| **Sito Web HTTPS** | https://localhost:9443 | - | Versione sicura (certificato self-signed) |
| **phpMyAdmin** | http://localhost:8080 | `lamp_user` / `lamp_password` | Gestione database |
| **Mailcatcher** | http://localhost:1080 | - | Interfaccia per le email di test |

Per inviare email dall'applicazione PHP, usare il nome host Docker `mailcatcher`
e la porta SMTP interna `1025`.

## 📁 Dove Inserire le Pagine Web

### Directory Principale: `www/`

Tutti i file web (HTML, PHP, CSS, JS, immagini) vanno inseriti nella cartella **`www/`**:

```
www/
├── index.php              # Pagina principale (già presente)
├── welcome.html           # Template HTML
├── studenti/              # Cartella per progetti studenti
│   ├── mario/
│   │   ├── index.html
│   │   └── style.css
│   └── luigi/
│       ├── progetto1.php
│       └── assets/
├── esercizi/              # Esercitazioni guidate
│   ├── php-base/
│   ├── database/
│   └── javascript/
└── risorse/              # File condivisi (CSS, JS, immagini)
    ├── css/
    ├── js/
    └── images/
```

### Struttura Consigliata per i Progetti

```
www/
├── index.php                    # Landing page dello stack
├── classe-5a/                   # Organizzazione per classi
│   ├── studente1/
│   │   ├── index.html
│   │   ├── portfolio/
│   │   └── esercizi/
│   └── studente2/
├── progetti-comuni/             # Progetti collaborativi
├── template/                    # Template per nuovi progetti
└── esempi-docente/             # Esempi e soluzioni
```

## 🗄️ Gestione Database

### Database Pre-configurato
- **Nome Database**: `lamp_db`
- **Utente applicativo**: `lamp_user`
- **Password utente applicativo**: `lamp_password`
- **Password amministratore**: `rootpassword`
- **Porta**: `3306`

Questi valori predefiniti sono definiti in `.env`. Per un ambiente di laboratorio
modificare le credenziali prima del primo avvio.

### Tabelle inizializzate
Al primo avvio, `db-init/01-init.sql` crea le tabelle `utenti`, `post` e
`commenti`, oltre ad alcuni dati di esempio. Gli script di inizializzazione
vengono eseguiti solo quando MariaDB inizializza un volume vuoto.

```sql
CREATE TABLE esempio (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Connessione PHP al Database

```php
<?php
$servername = getenv('MYSQL_HOST') ?: 'database';
$username = getenv('MYSQL_USER') ?: 'lamp_user';
$password = getenv('MYSQL_PASSWORD') ?: 'lamp_password';
$dbname = getenv('MYSQL_DATABASE') ?: 'lamp_db';

try {
    $pdo = new PDO(
        "mysql:host=$servername;dbname=$dbname;charset=utf8mb4",
        $username,
        $password
    );
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    echo "Connessione riuscita!";
} catch(PDOException $e) {
    echo "Errore: " . $e->getMessage();
}
?>
```

## 🔧 Configurazioni Avanzate

### Modificare la Configurazione PHP

Editare il file `apache-php/php.ini`:
```ini
; Memoria massima per script
memory_limit = 128M

; Dimensione massima upload
upload_max_filesize = 64M
post_max_size = 64M

; Visualizzazione errori (solo sviluppo)
display_errors = On
error_reporting = E_ALL
```

### Aggiungere Estensioni PHP

Modificare `apache-php/Dockerfile`:
```dockerfile
# Installare nuove estensioni
RUN docker-php-ext-install gd zip

# Abilitare estensioni PECL
RUN pecl install redis && docker-php-ext-enable redis
```

### Configurazione SSL Personalizzata

Per certificati SSL personalizzati, modificare `apache-config/000-default.conf`:
```apache
SSLCertificateFile /etc/ssl/certs/your-cert.pem
SSLCertificateKeyFile /etc/ssl/private/your-key.key
```

## 📚 Esempi Didattici

### 1. Primo Script PHP
Creare `www/hello.php`:
```php
<?php
echo "<h1>Ciao dalla classe!</h1>";
echo "<p>Oggi è: " . date('d/m/Y H:i') . "</p>";
?>
```

### 2. Form con Database
Creare `www/registro.php`:
```php
<?php
$pdo = new PDO(
    'mysql:host=' . (getenv('MYSQL_HOST') ?: 'database') .
        ';dbname=' . (getenv('MYSQL_DATABASE') ?: 'lamp_db') . ';charset=utf8mb4',
    getenv('MYSQL_USER') ?: 'lamp_user',
    getenv('MYSQL_PASSWORD') ?: 'lamp_password'
);

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $stmt = $pdo->prepare(
        'INSERT INTO utenti (nome, cognome, email, password_hash) VALUES (?, ?, ?, ?)'
    );
    $stmt->execute([
        $_POST['nome'],
        $_POST['cognome'],
        $_POST['email'],
        password_hash($_POST['password'], PASSWORD_DEFAULT)
    ]);

    echo "<p>Utente registrato con successo!</p>";
}
?>

<form method="post">
    Nome: <input type="text" name="nome" required><br>
    Cognome: <input type="text" name="cognome" required><br>
    Email: <input type="email" name="email" required><br>
    Password: <input type="password" name="password" required><br>
    <button type="submit">Registra</button>
</form>
```

### 3. API JSON
Creare `www/api/studenti.php`:
```php
<?php
header('Content-Type: application/json');

$pdo = new PDO(
    'mysql:host=' . (getenv('MYSQL_HOST') ?: 'database') .
        ';dbname=' . (getenv('MYSQL_DATABASE') ?: 'lamp_db') . ';charset=utf8mb4',
    getenv('MYSQL_USER') ?: 'lamp_user',
    getenv('MYSQL_PASSWORD') ?: 'lamp_password'
);
$stmt = $pdo->query("SELECT * FROM utenti");
$users = $stmt->fetchAll(PDO::FETCH_ASSOC);

echo json_encode($users);
?>
```

## 🔒 Sicurezza e Best Practices

### Per Produzione (NON per sviluppo)
- Cambiare password database predefinite
- Disabilitare `display_errors` in PHP
- Usare certificati SSL validi
- Configurare firewall appropriato

### Per l'Aula
- Mantenere le password semplici per facilità d'uso
- Utilizzare il certificato self-signed fornito
- Monitorare l'uso delle risorse

## 🎓 Attività Didattiche Suggerite

### Livello Base
1. **HTML/CSS**: Creare pagine statiche nella cartella `www/`
2. **PHP Base**: Echo, variabili, include
3. **Form Processing**: Gestione POST/GET

### Livello Intermedio
1. **Database**: CRUD operations con phpMyAdmin
2. **Sessions**: Login/logout
3. **File Upload**: Gestione immagini

### Livello Avanzato
1. **API Development**: REST API con JSON
2. **AJAX**: Comunicazione asincrona
3. **Security**: Validazione input, prepared statements

## 🛠️ Troubleshooting

### Problemi Comuni

**Errore: "Port already in use"**
```powershell
# Verificare processi in uso
netstat -ano | findstr :9080
# Cambiare WEB_PORT (o la porta interessata) in .env e validare
docker compose config -q
```

**Database non raggiungibile**
```powershell
# Verificare che il servizio database sia in esecuzione
docker compose ps
# Riavviare se necessario
docker compose restart database
```

**Modifiche PHP non visibili**
```powershell
# Ricostruire l'immagine
docker compose up -d --build web
```

### Log Utili
```powershell
# Log Apache
docker compose logs web

# Log Database
docker compose logs database

# Log in tempo reale
docker compose logs -f web
```

## 📞 Supporto

Per problemi o domande:
1. Controllare i log con i comandi sopra
2. Verificare che Docker Desktop sia in esecuzione
3. Consultare la documentazione Docker ufficiale

## 🔄 Aggiornamenti e Backup

### Backup Database
```powershell
# Esportare il database da PowerShell tramite cmd.exe
cmd /c "docker compose exec -T database mariadb-dump -u root -prootpassword lamp_db > backup.sql"

# Importare database
cmd /c "docker compose exec -T database mariadb -u root -prootpassword lamp_db < backup.sql"
```

Nei comandi di backup, sostituire database e password con i valori effettivi di
`.env` se sono stati personalizzati. Conservare il backup prima di qualsiasi
operazione che elimini il volume.

### Backup Progetti
I file nella cartella `www/` sono automaticamente persistenti e possono essere copiati normalmente.

---

**Buon lavoro!**
