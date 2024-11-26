Questa attività guida gli studenti attraverso concetti di sicurezza di rete e protezione dei dati utilizzando un Raspberry Pi. Include la configurazione di un web server, l'analisi del traffico di rete, la crittografia dei dati e l'esplorazione delle vulnerabilità di rete.

---

### **Obiettivi**
1. Configurare un server web Apache che accetti username e password tramite un form HTML.
2. Analizzare il traffico HTTP per evidenziare vulnerabilità come il passaggio di credenziali in chiaro.
3. Implementare HTTPS per proteggere i dati durante la trasmissione.
4. Utilizzare Wireshark per osservare e simulare attacchi *Man-in-the-Middle*.
5. Configurare un server FTP vulnerabile e dimostrare l'importanza della crittografia dei dati salvati.
6. Crittografare i dati delle credenziali salvate sul server con GPG.

---

### **Materiali Necessari**
- 2 o 3 Raspberry Pi con Raspberry Pi OS installato.
- Switch di rete e cavi Ethernet.
- Wireshark installato su un computer o un Raspberry Pi.

---

### **Parte 1: Configurazione del Web Server Apache**

#### **1. Installazione di Apache**
Esegui sul Raspberry Pi che fungerà da server web:
```bash
sudo apt update
sudo apt install apache2 php libapache2-mod-php
```

#### **2. Creazione del Form HTML**
Crea un form per raccogliere username e password:
```bash
sudo nano /var/www/html/index.html
```
Inserisci:
```html
<html>
<body>
    <h1>Login</h1>
    <form action="save.php" method="GET">
        Username: <input type="text" name="username"><br>
        Password: <input type="password" name="password"><br>
        <input type="submit" value="Login">
    </form>
</body>
</html>
```

#### **3. Script PHP per Salvare le Credenziali**
Crea un file PHP per salvare username e password:
```bash
sudo nano /var/www/html/save.php
```
Inserisci:
```php
<?php
$username = $_GET['username'];
$password = $_GET['password'];

// Salva i dati in un file di testo
$dati = "Username: $username, Password: $password\n";
file_put_contents('/var/www/html/credenziali.txt', $dati, FILE_APPEND);

echo "<h1>Credenziali salvate!</h1>";
?>
```

---

### **Parte 2: Analisi del Traffico HTTP con Wireshark**

#### **1. Configurazione**
- Connetti un secondo Raspberry Pi o un computer tramite switch al server web.
- Installa Wireshark:
  ```bash
  sudo apt install wireshark
  ```

#### **2. Analisi del Traffico**
1. Avvia Wireshark e seleziona l’interfaccia di rete attiva (Ethernet).
2. Filtra il traffico HTTP:
   ```
   http
   ```
3. Esegui una richiesta dal client accedendo a:
   ```
   http://<IP_RaspberryPi>/index.html
   ```
   Inserisci username e password nel form.

4. Osserva il traffico catturato:
   - Individua la richiesta HTTP `GET` contenente username e password nella sezione "Parametri URL".

---

### **Parte 3: Simulazione di un Attacco Man-in-the-Middle**

#### **1. Impostazione dell'Attacco**
Un attacco *Man-in-the-Middle* (MITM) intercetta il traffico tra client e server. Usa il terzo Raspberry Pi come attaccante:
1. Configura il forwarding IP:
   ```bash
   sudo sysctl -w net.ipv4.ip_forward=1
   ```

2. Installa *arpspoof*:
   ```bash
   sudo apt install dsniff
   ```

3. Inizia l’attacco ARP spoofing per reindirizzare il traffico:
   ```bash
   sudo arpspoof -i eth0 -t <IP_Client> <IP_Server>
   sudo arpspoof -i eth0 -t <IP_Server> <IP_Client>
   ```

#### **2. Intercettazione del Traffico**
Con Wireshark in esecuzione sul dispositivo attaccante:
1. Filtro per intercettare solo il traffico HTTP:
   ```
   http
   ```
2. Analizza i pacchetti per catturare username e password inviati in chiaro.

---

### **Parte 4: Implementazione di HTTPS con OpenSSL**

#### **1. Generazione dei Certificati**
Genera i certificati SSL:
```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/ssl/private/apache-selfsigned.key \
    -out /etc/ssl/certs/apache-selfsigned.crt
```

#### **2. Configurazione di Apache**
Abilita HTTPS:
```bash
sudo a2enmod ssl
sudo nano /etc/apache2/sites-available/default-ssl.conf
```
Aggiorna:
```apache
SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
```

Abilita il sito HTTPS e riavvia Apache:
```bash
sudo a2ensite default-ssl
sudo systemctl restart apache2
```

#### **3. Test HTTPS**
Accedi al server:
```
https://<IP_RaspberryPi>
```
Osserva su Wireshark come i dati siano crittografati (impossibili da leggere).

---

### **Parte 5: Server FTP Vulnerabile**

#### **1. Configurazione del Server FTP**
Installa e configura un server FTP vulnerabile:
```bash
sudo apt install vsftpd
sudo nano /etc/vsftpd.conf
```
Abilita l’accesso anonimo:
```ini
anonymous_enable=YES
write_enable=YES
anon_root=/var/ftp
```

Riavvia:
```bash
sudo systemctl restart vsftpd
```

#### **2. File Sensibili**
Crea un file con credenziali:
```bash
echo "Username: admin, Password: admin123" > /var/ftp/credenziali.txt
```

Connettiti tramite FTP da un client e scarica il file:
```bash
ftp <IP_RaspberryPi>
get credenziali.txt
```

---

### **Parte 6: Crittografia dei File con GPG**

#### **1. Configurazione GPG**
Genera una chiave GPG:
```bash
gpg --full-generate-key
```

#### **2. Script PHP Modificato**
Aggiorna `save.php` per crittografare le credenziali:
```php
<?php
$username = $_GET['username'];
$password = $_GET['password'];

// Salva le credenziali in un file temporaneo
$dati = "Username: $username, Password: $password\n";
file_put_contents('/tmp/credenziali.txt', $dati);

// Cripta il file
exec("gpg --encrypt --recipient '<NomeChiave>' /tmp/credenziali.txt");

// Sposta il file crittografato
rename('/tmp/credenziali.txt.gpg', '/var/www/html/credenziali.txt.gpg');

echo "<h1>Credenziali salvate e crittografate!</h1>";
?>
```

---

### **Discussione**
1. **HTTP vs HTTPS:**
   - HTTPS cripta il traffico, rendendo le credenziali sicure anche contro attacchi MITM.
2. **Vulnerabilità FTP:**
   - Dati in chiaro su FTP dimostrano l’importanza della crittografia.
3. **Crittografia GPG:**
   - Protegge i file salvati, ma l’accesso non autorizzato al server rimane un rischio.

---

Se servono ulteriori dettagli, fammi sapere!