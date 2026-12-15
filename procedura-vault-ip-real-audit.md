# Procedură – Configurarea IP-ului real al clientului în auditul HashiCorp Vault

**Versiune:** 1.0  
**Data:** 15.12.2026  
**Status:** Funcționare confirmată de administrator; testele suplimentare de failover rămân de documentat.

## 1. Scop

Înregistrarea adresei IP reale a clientului în câmpul `request.remote_address` din logurile de audit Vault, atunci când accesul se realizează prin Nginx Reverse Proxy.

## 2. Arhitectură

- Două noduri Nginx Reverse Proxy, cu VIP gestionat prin Keepalived.
- HashiCorp Vault, port TCP 8200.
- Acces clienți prin HTTPS, port 443.
- Comunicație Nginx–Vault prin HTTPS.

```text
Stație client → VIP Keepalived → Nginx 01 / Nginx 02 → Vault:8200
```

## 3. Descrierea problemei

Implicit, Vault înregistrează adresa IP a proxy-ului care intermediază conexiunea, nu adresa clientului. Acest comportament limitează identificarea sursei accesului în cadrul auditurilor de securitate.

## 4. Configurare Nginx

Pe ambele noduri, în secțiunea existentă `location /` a virtual host-ului Vault, se configurează:

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $remote_addr;
proxy_set_header X-Forwarded-Proto $scheme;
```

Utilizarea `$remote_addr` suprascrie headerul transmis de client și previne falsificarea acestuia, presupunând că Nginx este primul proxy de încredere din lanț și că adresa sursă nu este rescrisă de un echipament intermediar.

Se salvează configurația existentă înainte de modificare. Se validează și se aplică pe fiecare nod:

```bash
nginx -t && systemctl reload nginx
```

## 5. Identificarea adreselor IP autorizate

Pe serverul Vault:

```bash
tcpdump -nn -i any 'tcp dst port 8200'
```

Se identifică adresele sursă ale ambelor noduri Nginx, inclusiv prin testarea fiecărui nod activ. VIP-ul se autorizează numai dacă este utilizat efectiv ca adresă sursă către Vault. Nu se autorizează întreaga subrețea.

## 6. Configurare Vault

### 6.1. Identificarea fișierului de configurare

```bash
systemctl cat vault
```

În infrastructura existentă, serviciul utilizează:

```ini
ExecStart=/usr/bin/vault server -config=/etc/vault.d/vault.hcl
```

Nu se modifică fișierul serviciului systemd.

### 6.2. Backup

```bash
cp -a /etc/vault.d/vault.hcl \
  /etc/vault.d/vault.hcl.bak-$(date +%F-%H%M%S)
```

### 6.3. Modificarea configurației

```bash
vi /etc/vault.d/vault.hcl
```

În interiorul secțiunii existente `listener "tcp"` se adaugă:

```hcl
x_forwarded_for_authorized_addrs = "IP_NGINX1/32,IP_NGINX2/32"
x_forwarded_for_hop_skips = 0
x_forwarded_for_reject_not_authorized = true
x_forwarded_for_reject_not_present = false
```

Se înlocuiesc valorile IP_NGINX1 și IP_NGINX2 cu adresele reale.

### 6.4. Descrierea parametrilor

| Parametru | Descriere |
|---|---|
| `x_forwarded_for_authorized_addrs` | Adresele proxy-urilor autorizate să transmită IP-ul clientului. |
| `x_forwarded_for_hop_skips` | Numărul de adrese ignorate din dreapta headerului; 0 selectează ultima adresă. |
| `x_forwarded_for_reject_not_authorized` | Respinge cererile cu header provenite din surse neautorizate. |
| `x_forwarded_for_reject_not_present` | Valoarea false permite accesul direct fără header. |

## 7. Aplicarea configurației

**Atenție:** modificarea listener-ului necesită restart Vault. Se planifică într-o fereastră de mentenanță și se verifică disponibilitatea cheilor de unseal sau funcționarea auto-unseal înainte de restart.

```bash
systemctl restart vault
systemctl status vault --no-pager
journalctl -u vault -n 50 --no-pager
```

Se efectuează unseal, dacă este necesar, conform procedurii existente.

## 8. Verificarea funcționării

Se accesează Vault prin Nginx de pe o stație de lucru și se urmărește auditul:

```bash
tail -f /var/log/vault/audit.log | \
  jq -r 'select(.type=="request") | [.time, .request.remote_address, .auth.display_name, .request.path] | @tsv'
```

Se adaptează calea fișierului de audit la configurația existentă.

Înainte:

```json
{"remote_address": "IP_NGINX"}
```

După:

```json
{"remote_address": "IP_STATIE_CLIENT"}
```

## 9. Teste de acceptanță

- [ ] Autentificare Vault UI prin Keycloak.
- [ ] Autentificare Vault CLI.
- [ ] Emitere certificate SSH.
- [ ] Conectare SSH cu certificatele emise.
- [x] Înregistrarea IP-ului real în audit – confirmată de administrator.
- [ ] Funcționare prin Nginx 01.
- [ ] Funcționare prin Nginx 02.
- [ ] Funcționare după failover Keepalived.
- [ ] Acces administrativ direct la Vault.
- [ ] Protecție împotriva falsificării headerului X-Forwarded-For.

## 10. Considerații de securitate

- Se autorizează exclusiv IP-urile proxy-urilor de încredere.
- Headerul X-Forwarded-For se suprascrie la nivelul Nginx.
- Accesul direct la TCP 8200 se restricționează prin firewall la sursele necesare.
- Nu se autorizează stațiile de lucru ca proxy-uri de încredere.
- Se păstrează configurația identică pe ambele noduri Nginx.
- Se verifică funcționarea după upgrade sau modificări ale infrastructurii reverse proxy.

Configurarea IP-ului real este independentă de verificarea certificatului TLS al backendului. Certificatul expirat și activarea `proxy_ssl_verify on` rămân obiectul unei intervenții separate; până atunci, conexiunea TLS către backend nu beneficiază de verificarea identității acestuia dacă verificarea este dezactivată.

## 11. Rollback

1. Se restaurează fișierul `vault.hcl` din backup.
2. Se restartează serviciul Vault.
3. Se efectuează unseal, dacă este necesar.
4. Se restaurează configurațiile Nginx, dacă este necesar, și se aplică după `nginx -t`.
5. Se verifică funcționarea serviciului.

## 12. Referințe

- [HashiCorp Vault – TCP Listener Configuration](https://developer.hashicorp.com/vault/docs/configuration/listener/tcp)
- [Nginx – HTTP Proxy Module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)

## 13. Istoric document

| Versiune | Data | Descriere |
|---|---|---|
| 1.0 | 15.12.2026 | Configurare inițială și confirmarea funcționării. |
