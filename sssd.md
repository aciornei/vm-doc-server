# Integrarea serverelor Linux în Active Directory

## 01 | Scop și arhitectură

**Versiunea 1.0 • 10 decembrie 2026 • Procedură operațională**
Stare: pilot validat funcțional pe DTI-ANSIBLE-01; acceptarea definitivă rămâne condiționată de reboot, curățarea secretelor vechi și confirmarea rotației automate.
## Obiectiv
Înlocuirea autentificării SSSD bazate pe contul LDAP comun ssh și parola stocată în configurație cu integrarea nativă AD. Fiecare server deține propriul cont computer și keytab. SSSD utilizează Kerberos pentru autentificare și acces LDAP securizat prin SASL/GSSAPI pentru identitate.
## Domeniu de aplicare
Ubuntu 20.04, 22.04 și 24.04: versiuni țintă, nu toate certificate prin pilot. Se validează separat fiecare versiune și server. Scenariul A: migrare LDAP existentă. Scenariul B: instalare nouă.
## Standard adoptat
- Domeniu sts.nest; realm STS.NEST; DC1 și DC2: dc1.sts.nest, dc2.sts.nest.
- Grup unic LinuxAdmin pentru acces AD și sudo; cont local admin pentru recuperare.
- GPO enforcing; UID/GID prin SID mapping; fără cache de parole; DNS dinamic dezactivat.
- Rotație automată a parolei computerului la 30 zile; keytab protejat root.
## Limite
Nu modificăm sshd_config, nu introducem Vault, grupuri AD noi sau redenumiri obligatorii. Nu dezactivăm contul LDAP comun până la migrarea tuturor consumatorilor. SSSD nu aplică toate politicile Windows, ci subsetul de politici de acces suportat.
## Responsabilități
Administrator Linux: inventar, backup, configurare, teste și rollback. Administrator AD: OU, delegare join, grup, GPO și audit. Administrator rețea: fluxuri DNS/Kerberos/LDAP/SMB. Proprietarul aplicației: acceptarea funcțională.

## 02 | Preflight și inventar

Executați într-o fereastră de mentenanță aprobată. Păstrați o sesiune root deschisă și acces la consola VM. Opriți procedura dacă un test critic eșuează.
```bash
cat /etc/os-release
hostname -s; hostname -f
realm list
ip route
getent hosts dc1.sts.nest dc2.sts.nest
host -t SRV _ldap._tcp.sts.nest
host -t SRV _kerberos._tcp.sts.nest
timedatectl status
grep -E '^(passwd|group):' /etc/nsswitch.conf
systemctl status sssd --no-pager
```
## Inventar conturi și dependențe
```bash
awk -F: '$7 ~ /(bash|sh)$/ {print $1,$3,$6}' /etc/passwd
sudo visudo -c
sudo journalctl -u ssh --since '30 days ago' | \
  grep -oP 'Accepted \S+ for \K\S+' | sort | uniq -c
sudo grep -rlE 'ldap_default_authtok|ldap_default_bind_dn' /etc/sssd
```
Verificați conturile de aplicații, Ansible, backup, cron și autentificările din logurile disponibile (inclusiv auth.log dacă jurnalul este incomplet). Identificați toate conturile AD autorizate și confirmați apartenența la LinuxAdmin. Nu afișați parolele din configurație.
## Nume server
Păstrați hostname-ul și FQDN-ul existente dacă sunt compatibile. Numele computerului AD trebuie să fie unic și compatibil NetBIOS (maximum 15 caractere pentru numele ales). Dacă hostname-ul este mai lung, stabiliți explicit numele computerului cu administratorul AD; redenumirea nu este automată. Verificați DNS, SPN, certificate și dependențe. FQDN-ul sts.ro poate fi diferit de domeniul AD sts.nest.

## 03 | Acces local și backup

## Cont local admin — condiție obligatorie
```bash
grep '^admin:' /etc/passwd
id admin
passwd -S admin
chage -l admin
sudo -l -U admin
```
Testați autentificarea într-o sesiune nouă și sudo -i. Verificați că există acces de recuperare prin consola VM și că identitatea admin este locală, fără coliziune AD. Dacă lipsește contul, crearea și parola se aprobă conform politicii interne; nu continuați fără acces de recuperare.
## Backup înainte de modificare (root)
```bash
umask 077
B=/root/backup-join-$(date +%Y%m%d-%H%M%S)
mkdir -m 700 "$B"
for f in /etc/sssd /etc/krb5.conf /etc/krb5.keytab \
 /etc/sudoers /etc/sudoers.d /etc/nsswitch.conf /etc/pam.d; do
  [ ! -e "$f" ] || cp -a --parents "$f" "$B/"
done
id andrei.ciornei > "$B/id-before.txt" 2>&1
realm list > "$B/realm-before.txt" 2>&1
printf '%s\n' "$B"
```
Notați calea B în tichet. Pentru scenariul A salvați id pentru toate conturile AD relevante și proprietarii fișierelor aplicației. Pentru scenariul B lipsa configurației anterioare este normală; notați fișierele absente și starea serviciilor.
Backup-ul poate conține parola bind și keytab: acces exclusiv root, fără atașare în tichete sau Outline. Nu folosiți snapshot ca unic mecanism de rollback. Nu ștergeți backup-ul până la acceptarea migrării.

## 04 | AD și conectivitate

## Pregătire în Active Directory
Pe DC, verificați grupul și OU-ul aprobat pentru servere Linux. Nu creați grupuri noi. Folosiți un cont delegat pentru join, nu Domain Admin pe server.
```powershell
Get-ADGroup LinuxAdmin | Select Name,DistinguishedName
Get-ADGroupMember LinuxAdmin -Recursive
Get-ADComputer -Filter "Name -eq 'DTI-ANSIBLE-01'" `
 -Properties DNSHostName,PasswordLastSet,ServicePrincipalName
```
Pentru un server nou verificați unicitatea numelui și SPN-urilor; dacă obiectul există, confirmați proprietarul înainte de reutilizare. OU-ul exact nu a fost confirmat; obțineți DN-ul de la administratorul AD. Verificați GPO de logare aplicabilă OU-ului și drepturile de logare remote interactive pentru LinuxAdmin (maparea implicită SSSD pentru sshd).
## Fluxuri firewall (server către infrastructură)
- TCP/UDP 53: DNS către resolverele autorizate.
- TCP/UDP 88: Kerberos; TCP/UDP 464: schimbare parolă Kerberos.
- TCP/UDP 389: LDAP și CLDAP; TCP 445: SYSVOL pentru GPO.
- UDP 123: către sursa NTP autorizată.
- 3268/3269: numai dacă este necesar Global Catalog; 636: numai pentru dependențe LDAPS existente.
```bash
for h in dc1.sts.nest dc2.sts.nest; do
 for p in 88 389 445 464; do nc -zvw3 "$h" "$p"; done
done
```
Testul nc validează numai TCP, nu UDP. Confirmați DNS prin interogări reale și Kerberos prin kinit. Nu eliminați regula 636 înainte de verificarea tuturor aplicațiilor. Politica pilot fixează DC1/DC2 în SSSD; alte servicii pot utiliza alte DC-uri.

## 05 | Pachete, Kerberos și join

## Instalare (Ubuntu, root)
```bash
apt update
apt install realmd adcli krb5-user sssd-ad sssd-tools \
 libnss-sss libpam-sss dnsutils netcat-openbsd
```
Configurația Kerberos propusă, cu DC-uri explicite (verificați înainte de înlocuire dacă există alte realm-uri utilizate):
```ini
[libdefaults]
    default_realm = STS.NEST
    dns_lookup_realm = false
    dns_lookup_kdc = false
    rdns = false
[realms]
    STS.NEST = {
        kdc = dc1.sts.nest
        kdc = dc2.sts.nest
        admin_server = dc1.sts.nest
    }
[domain_realm]
    .sts.nest = STS.NEST
    sts.nest = STS.NEST
```
Pentru servicii Kerberos cu FQDN sts.ro, evaluați maparea suplimentară .sts.ro / sts.ro; nu o aplicați global fără verificare. Configurația minimală este standard propus, nu copie certificată a fișierului pilot.
```bash
kinit UTILIZATOR_AD@STS.NEST
klist
kdestroy
realm discover sts.nest
```
Join cu cont delegat (parola la prompt; înlocuiți DN_OU_APROBAT și CONT_JOIN):
```bash
realm join --client-software=sssd --membership-software=adcli \
 --computer-ou='DN_OU_APROBAT' -U CONT_JOIN sts.nest
```
Dacă serverul este deja membru, nu repetați join-ul; validați keytab-ul. realmd poate modifica SSSD/PAM/NSS; mențineți sesiunea root. Alternativa adcli direct cu obiect precreat necesită configurarea manuală PAM/NSS și delegare adecvată; nu folosiți OTP în argumentele procesului.

## 06 | Validare join și configurare SSSD

```bash
realm list
adcli testjoin --domain=sts.nest --verbose
klist -kte /etc/krb5.keytab
stat -c '%U:%G %a %n' /etc/krb5.keytab
```
Așteptat: join valid, principal COMPUTER$@STS.NEST și principal host corespunzător; keytab root:root, 600. Nu folosiți klist -K (afișează cheile). Dacă testjoin fără domeniu caută sts.ro, utilizați explicit --domain=sts.nest.
## /etc/sssd/sssd.conf — configurație standard
Confirmați DN-ul LinuxAdmin înainte de aplicare. Păstrați listele NSS specifice serverului și setările necesare aplicațiilor; nu copiați automat filtrele altui server.
```ini
[sssd]
config_file_version = 2
services = nss, pam, ssh
domains = sts.nest

[domain/sts.nest]
id_provider = ad
auth_provider = ad
chpass_provider = ad
access_provider = ad
ad_domain = sts.nest
krb5_realm = STS.NEST
ad_server = dc1.sts.nest, dc2.sts.nest
ad_access_filter = DOM:sts.nest:(memberOf:1.2.840.113556.1.4.1941:=CN=LinuxAdmin,CN=Users,DC=sts,DC=nest)
ad_gpo_access_control = enforcing
ad_enable_gc = False
ldap_referrals = False
dyndns_update = False
ad_maximum_machine_account_password_age = 30
ldap_id_mapping = True
use_fully_qualified_names = False
fallback_homedir = /home/%u
default_shell = /bin/bash
enumerate = False
cache_credentials = False
krb5_store_password_if_offline = False
sudo_provider = none
```
Linia ad_access_filter trebuie păstrată pe o singură linie în fișier. Eliminați parametrii vechi ldap_default_bind_dn, ldap_default_authtok și ldap_uri dacă nu sunt necesari altui domeniu SSSD.

## 07 | Explicații și aplicare SSSD

- id/auth/chpass/access_provider = ad: identitate, autentificare, schimbare parolă și autorizare prin AD.
- ad_access_filter: regula LDAP recursivă 1.2.840.113556.1.4.1941 include apartenența imbricată; prefixul DOM a fost folosit în pilot.
- ad_gpo_access_control = enforcing: filtrul și GPO trebuie să permită accesul. Nu treceți automat pe permissive pentru a masca erori.
- ad_enable_gc = False și ldap_referrals = False: potrivite pentru domeniul unic; reevaluați pentru trusturi sau grupuri inter-domenii.
- dyndns_update = False: DNS gestionat separat; nu afectează actualizarea parolei computerului.
- ldap_id_mapping = True: UID/GID derivat din SID; verificați compatibilitatea cu mapping-ul anterior și intervalele configurate.
- use_fully_qualified_names = False: nume scurte; atenție la coliziuni locale.
- cache_credentials = False și krb5_store_password_if_offline = False: autentificarea AD offline prin parolă nu este disponibilă; admin local rămâne esențial.
- sudo_provider = none: sudoers local, nu reguli sudoRole din AD.
## Aplicare (root)
```bash
chown root:root /etc/sssd/sssd.conf
chmod 600 /etc/sssd/sssd.conf
sssctl config-check
# Continuați numai dacă verificarea este fără erori.
sss_cache -E
systemctl restart sssd
systemctl status sssd --no-pager
sssctl domain-status sts.nest
getent passwd andrei.ciornei
id andrei.ciornei
getent group LinuxAdmin
```
Pentru server nou verificați NSS (passwd/group cu sss) și PAM prin pam-auth-update; activați crearea home la prima logare dacă este necesară, conform politicii locale. Nu suprascrieți PAM/NSS manual fără backup. Verificați și /etc/sssd/conf.d pentru override-uri. Dacă UID/GID diferă, opriți migrarea; nu executați chown recursiv automat.

## 08 | Sudo și matrice de acceptare

## Drepturi sudo
Păstrați regula existentă LinuxAdmin dacă funcționează. Altfel, utilizați visudo și numele exact returnat de getent group LinuxAdmin:
```bash
visudo -f /etc/sudoers.d/10-linuxadmin
```
```text
%linuxadmin ALL=(ALL:ALL) ALL
```
```bash
chmod 440 /etc/sudoers.d/10-linuxadmin
visudo -c
sudo -l -U andrei.ciornei
sudo -l -U admin
```
Nu eliminați reguli ale aplicațiilor și nu introduceți NOPASSWD implicit. Testați sudo efectiv într-o sesiune nouă.
## Teste obligatorii
```bash
sssctl user-checks -a acct -s sshd andrei.ciornei
sssctl user-checks -a acct -s sshd UTILIZATOR_NEAUTORIZAT
adcli testjoin --domain=sts.nest --domain-controller=dc1.sts.nest
adcli testjoin --domain=sts.nest --domain-controller=dc2.sts.nest
systemctl is-enabled sssd
```
- Membru LinuxAdmin: identitate corectă, PAM Success, login SSH și sudo funcționale.
- Utilizator AD din afara grupului: PAM refuzat și login refuzat; faptul că id îl identifică nu înseamnă acces permis.
- admin local: login și sudo funcționale independent de AD.
- UID/GID: comparați id înainte/după și proprietarii fișierelor relevante.
- DC1/DC2: ambele testjoin valide; replicația AD poate întârzia imediat după join.
- Reboot controlat: repetați toate testele și verificați aplicațiile. Nu modificați sshd_config.
Pilot: testele funcționale și testjoin au fost confirmate de operator; reboot-ul nu este încă confirmat. Păstrați rezultatele în tichet.

## 09 | Rotație, audit și curățare

## Baseline (root)
```bash
install -d -m 700 /root/ad-baseline
klist -kte /etc/krb5.keytab > /root/ad-baseline/keytab-metadata.txt
date -Is > /root/ad-baseline/validation-date.txt
```
Pe DC salvați PasswordLastSet și msDS-KeyVersionNumber pentru obiectul computer. Nu exportați keytab-ul în documentație.
```powershell
Get-ADComputer DTI-ANSIBLE-01 -Server dc1.sts.nest `
 -Properties PasswordLastSet,msDS-KeyVersionNumber |
 Select Name,PasswordLastSet,msDS-KeyVersionNumber
```
La 11.01.2027: comparați KVNO și PasswordLastSet cu baseline, verificați ambele DC-uri și logurile SSSD/adcli. Rotația la 30 zile este prag de eligibilitate, nu garanția unui moment exact; depinde de serviciul activ, conectivitate și permisiuni. Nu forțați rotația în pilot fără aprobare. Dacă nu s-a produs, investigați înainte de rejoin.
## Curățare după acceptare
```bash
grep -rlEi 'ldap_default_authtok|ldap_default_bind_dn|CN=ssh' \
 /etc/sssd /root /etc /home /tmp 2>/dev/null
```
Analizați numai fișierele identificate, fără afișarea secretelor. Eliminați configurațiile vechi și istoricul sensibil conform politicii de retenție, după expirarea ferestrei rollback. Ștergerea locală nu garantează eliminarea din snapshot-uri sau backup-uri. Rotiți/dezactivați contul comun ssh numai după inventarierea tuturor consumatorilor și aprobarea AD.
După 1–2 zile verificați auditul AD pentru contul ssh și IP-ul serverului (evenimente 4624, 4768, 4776 unde sunt disponibile; corelați și logurile LDAP). Absența acestor evenimente nu dovedește singură lipsa bind-urilor. Evaluați eliminarea fluxului 636 și eventualele obiecte duplicate în consola antivirus; nu ștergeți agentul activ.

## 10 | Depanare și rollback

## Erori și diagnosticare
- testjoin caută sts.ro: specificați --domain=sts.nest și DC explicit; nu redenumiți serverul pentru această eroare.
- id nu identifică utilizatorul: verificați domain-status, NSS, numele scurt, DNS, cache; sss_cache -E și restart după corectare.
- PAM Permission denied: verificați DN, apartenența recursivă, GPO, SYSVOL/445 și logurile SSSD. Nu dezactivați autorizarea ca soluție permanentă.
- Kerberos: verificați sincronizarea timpului, DNS, principal, KVNO, permisiuni keytab. Dacă apar chei RC4, investigați politica AD și compatibilitatea AES separat; nu considerați RC4 eliminat doar prin configurarea krb5.conf.
```bash
journalctl -u sssd -b --no-pager | tail -100
sssctl domain-status sts.nest
sssctl config-check
adcli testjoin --domain=sts.nest --verbose
```
Debug temporar: debug_level = 6 în secțiunea domeniului, restart, analiză /var/log/sssd/sssd_sts.nest.log; eliminați setarea după diagnostic. Protejați logurile.
## Rollback scenariul A
Din sesiunea root, restaurați fișierele modificate din B (calea notată), inclusiv SSSD și eventual Kerberos/PAM/NSS/sudoers. Exemplu pentru SSSD:
```bash
cp -a "$B/etc/sssd/sssd.conf" /etc/sssd/sssd.conf
sssctl config-check
sss_cache -E
systemctl restart sssd
visudo -c
```
Restaurați separat orice fișier nou/override creat, pe baza inventarului. Testați login LDAP anterior, admin și aplicațiile. Join-ul poate rămâne temporar; nu ștergeți obiectul AD automat. Rollback necesită ca vechiul cont bind să fie încă valid.
## Scenariul B / restore VM
Pentru instalare nouă reveniți la starea PAM/NSS/SSSD anterioară și coordonați realm leave cu AD dacă se abandonează join-ul. După restore vechi, keytab-ul poate fi nealiniat cu parola computerului: testjoin, apoi reparare/rejoin autorizat dacă eșuează. Nu resetați obiecte AD fără verificarea identității.

## 11 | Checklist și evidență

## Fișă per server (se completează în tichet)
Server / FQDN: __________________________
OS / versiune SSSD și adcli: __________________________
OU / cont computer / IP: __________________________
Operator / dată / change ID: __________________________
Cale backup / baseline KVNO: __________________________
## Checklist
- [ ] Inventar aplicații, conturi și UID/GID; fereastră aprobată.
- [ ] Cont admin local și consolă VM testate.
- [ ] DNS, NTP, fluxuri către DC1/DC2 și GPO validate.
- [ ] Backup protejat; obiect AD și delegare verificate.
- [ ] Join și keytab validate; SSSD fără bind LDAP.
- [ ] LinuxAdmin permis, utilizator neautorizat refuzat.
- [ ] Sudo și UID/GID validate; aplicații funcționale.
- [ ] Testjoin DC1/DC2; reboot și retestare.
- [ ] Baseline KVNO / PasswordLastSet salvat.
- [ ] Curățare după acceptare și audit cont vechi.
- [ ] Rotație efectivă confirmată; tichet închis.
## Istoric și referințe
v1.0 – 10.12.2026: adaptare a PROCEDURA_JOIN_LINUX_AD_final.txt (pilot Go, 03–04.12.2026) și a testelor raportate pentru DTI-ANSIBLE-01. Față de sursă: grup unic LinuxAdmin, admin local, GPO enforcing, fără hardening SSH, fără Vault, fără redenumire obligatorie; flux SMB pentru GPO adăugat. Procedura include recomandări operaționale suplimentare, nu rezultate de test inventate.
Referințe locale: man sssd-ad; man sssd.conf; man adcli; man realm; man krb5.conf. Verificați opțiunile în versiunile instalate înainte de rollout. Automatizarea Ansible este un livrabil separat.