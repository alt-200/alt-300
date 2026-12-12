# Настройка мониторинга atop и защиты SSH fail2ban на HQ-SRV (Модуль 3, Задания 5 и 8)

## Задание № 5: Настройка непрерывного мониторинга `atop` (интервал 7 минут)

```bash
apt-get update && apt-get install -y atop
```
```bash
cat > /etc/sysconfig/atop << EOF
LOGOPTS=""
LOGINTERVAL=420
LOGGENERATIONS=28
LOGPATH=/var/log/atop
EOF

cp /etc/sysconfig/atop /etc/default/atop
```
```bash
systemctl enable --now atop
systemctl restart atop
```
## Задание № 8: Настройка защиты SSH с помощью `fail2ban`
```bash
apt-get update && apt-get install -y fail2ban python3-module-systemd
```
```bash
cat > /etc/fail2ban/jail.local << EOF
[DEFAULT]
bantime = 60
findtime = 600
maxretry = 3
backend = systemd

[sshd]
enabled = true
port = 2027
logpath = %(sshd_log)s
maxretry = 3
bantime = 60
EOF
```
```bash
systemctl enable --now fail2ban
systemctl restart fail2ban
fail2ban-client status sshd
```
# Инвентаризация машин HQ-SRV и HQ-CLI через Ansible (Модуль 3, Задание 7)

## 1. Подготовка директории для отчётов и копирование шаблона из `Additional.iso` на BR-SRV

```bash
mkdir -p /mnt/iso /etc/ansible/PC-INFO
mount /dev/sr0 /mnt/iso 2>/dev/null
cp /mnt/iso/playbook/* /etc/ansible/
```
```bash
cat > /etc/ansible/pc_info.yml << 'EOF'
---
- name: Сбор информации о рабочих местах HQ-SRV и HQ-CLI
  hosts: hq-srv,hq-cli
  gather_facts: yes
  tasks:
    - name: Сохранение отчёта в формате .yml на управляющем узле
      delegate_to: localhost
      copy:
        dest: "/etc/ansible/PC-INFO/{{ ansible_hostname }}.yml"
        content: |
          Hostname: {{ ansible_hostname }}
          IP_Address: {{ ansible_default_ipv4.address }}
EOF
```
```bash
ansible-playbook /etc/ansible/pc_info.yml
ls -la /etc/ansible/PC-INFO/
cat /etc/ansible/PC-INFO/*
```
# Массовый импорт пользователей из Users.csv в домен au-team.irpo (Модуль 3, Задание 1)

## 1. Копирование файла `Users.csv` из образа `Additional.iso` на BR-SRV

Монтирование образа `Additional.iso` и копирование файла с данными пользователей в рабочую директорию `/root/import`:

```bash
mkdir -p /mnt/iso /root/import
mount /dev/sr0 /mnt/iso 2>/dev/null
find /mnt/iso -iname "users.csv" -exec cp {} /root/import/users.csv \;
```
```bash
cat > /root/import/import.sh << 'EOF'
#!/bin/bash
CSV_FILE="${1:-/root/import/users.csv}"

tail -n +2 "$CSV_FILE" | tr -d '\r' | while IFS=';' read -r fname lname role phone ou street zip city country password; do
  [ -z "$fname" ] && continue

  first_char=$(echo "${fname:0:1}" | tr '[:upper:]' '[:lower:]')
  last_clean=$(echo "$lname" | tr '[:upper:]' '[:lower:]' | tr -cd 'a-z0-9')
  username="${first_char}${last_clean}"

  if samba-tool user show "$username" >/dev/null 2>&1; then
    continue
  fi

  if [ -n "$ou" ]; then
    samba-tool ou create "OU=$ou" >/dev/null 2>&1
    samba-tool user create "$username" "$password" \
      --given-name="$fname" \
      --surname="$lname" \
      --job-title="$role" \
      --department="$ou" \
      --telephone-number="$phone" \
      --userou="OU=$ou"
  else
    samba-tool user create "$username" "$password" \
      --given-name="$fname" \
      --surname="$lname" \
      --job-title="$role" \
      --telephone-number="$phone"
  fi

  user_dn=$(samba-tool user show "$username" 2>/dev/null | grep "^dn:" | cut -d' ' -f2-)
  if [ -n "$user_dn" ]; then
    ldbmodify -H /var/lib/samba/private/sam.ldb << LDIF >/dev/null 2>&1
dn: $user_dn
changetype: modify
replace: streetAddress
streetAddress: $street
-
replace: postalCode
postalCode: $zip
-
replace: l
l: $city
-
replace: co
co: $country
LDIF
  fi

  echo "Импортирован: $username ($fname $lname) -> OU=$ou"
done
EOF

chmod +x /root/import/import.sh
```
```bash
cd /root/import
./import.sh users.csv
```
```bash
samba-tool user list | wc -l
samba-tool user show malexander
samba-tool user show mgilliam
```
## 4. Проверка входа импортированных пользователей на HQ-CLI

На **HQ-CLI** проверьте видимость пользователей в домене и вход по паролю (`P@ssw0rd1`):

```bash
id malexander@au-team.irpo
id mgilliam@au-team.irpo
ssh malexander@au-team.irpo@localhost
```
# Настройка принт-сервера CUPS и виртуального PDF-принтера (Модуль 3, Задание 6)

## 1. Установка и настройка сервера печати CUPS на HQ-SRV 

Установка службы печати `cups` и модуля виртуального PDF-принтера `cups-pdf`:

```bash
apt-get update && apt-get install -y cups cups-pdf
```

Настройка сетевого доступа в `/etc/cups/cupsd.conf` для приёма заданий печати из сети центрального офиса:

```bash
cp /etc/cups/cupsd.conf /etc/cups/cupsd.conf.bak

cat > /etc/cups/cupsd.conf << 'EOF'
LogLevel warn
MaxLogSize 0
Port 631
Listen /var/run/cups/cups.sock
Browsing Yes
BrowseLocalProtocols dnssd
DefaultAuthType Basic
WebInterface Yes
ServerAlias *

<Location />
  Order allow,deny
  Allow all
</Location>

<Location /admin>
  Order allow,deny
  Allow all
</Location>

<Location /admin/conf>
  AuthType Default
  Require user @SYSTEM
  Order allow,deny
  Allow all
</Location>
EOF
```
```bash
systemctl enable --now cups
systemctl restart cups
```
```bash
PDF_PPD=\$(lpinfo -m | grep -i "cups-pdf" | head -n 1 | awk '{print \$1}')
lpadmin -p PDF-Printer -E -v cups-pdf:/ -m "\$PDF_PPD" -o printer-is-shared=true
lpoptions -d PDF-Printer
```
## 2. Подключение виртуального PDF-принтера на клиенте HQ-CLI 

Установка пакета `cups` и запуск службы печати на клиенте:

```bash
apt-get update && apt-get install -y cups
systemctl enable --now cups
```
```bash
lpadmin -p PDF-Printer -E -v ipp://192.168.100.2:631/printers/PDF-Printer
lpoptions -d PDF-Printer
```
# Настройка резервного копирования директории `/etc` с помощью UrBackup (Модуль 3, Задание 9)

## 1. Подготовка директории `/backup` на узле хранения HQ-CLI (`192.168.200.2`)

Создание каталога `/backup`, установка `nfs-server` и публикация директории для сервера управления **HQ-SRV** 

```bash
mkdir -p /backup
chmod 777 /backup

apt-get update && apt-get install -y nfs-server
echo "/backup 192.168.100.2(rw,sync,no_subtree_check,no_root_squash)" >> /etc/exports
exportfs -ra
systemctl enable --now nfs-server
```

---

## 2. Установка сервера управления и агента UrBackup на HQ-SRV 

Установка пакетов `urbackup-server`, `urbackup-client` и утилит `nfs-utils`:

```bash
apt-get update && apt-get install -y urbackup-server urbackup-client nfs-utils
```

Подключение сетевого хранилища `/backup` с узла **HQ-CLI** (`192.168.200.2:/backup`) с параметрами `vers=4,nolock` и передача прав системному пользователю `urbackup`:

```bash
mkdir -p /backup
echo "192.168.200.2:/backup /backup nfs defaults,_netdev,vers=4,nolock 0 0" >> /etc/fstab
mount -a
chown -R urbackup:urbackup /backup
```
```bash
systemctl enable --now urbackup-server urbackup-client
urbackupclientctl add-backupdir -d /etc
ss -tulpn | grep 55414
```

---

## 3. Настройка параметров, пользователей и плана бэкапа в веб-интерфейсе

Открыть веб-консоль управления по адресу `http://192.168.100.2:55414` (с клиента **HQ-CLI**):

1. **Настройка устройства хранения и защиты от вирусов-шифровальщиков:**
   * Перейти в **Настройки -> Общие -> Сервер** и указать в поле **«Путь хранения резервных копий»** значение `/backup`, затем нажать **Сохранить**.
   * В разделе **Настройки -> Права доступа** убедиться, что клиентам запрещено удалять и останавливать резервные копии.
<img width="388" height="526" alt="изображение" src="https://github.com/user-attachments/assets/5bb53d9c-0f08-4395-9153-629a9d37205c" />

2. **Создание подразделения `irpo`:**
   * В разделе **Настройки -> Группы** создать группу **`irpo`**.
   * В настройках клиента `hq-srv.au-team.irpo` выбрать группу **`irpo`** (`Member of group`) и сохранить.

3. **Создание учётной записи администратора `irpoadmin`:**
   * В разделе **Настройки -> Пользователи** нажать **Создать**.
   * Указать имя пользователя **`irpoadmin`**, пароль **`P@ssw0rd`**, права **Администратор** и сохранить.

4. **Настройка плана и запуск резервного копирования `/etc`:**
   * В разделе **Настройки -> Файловые бэкапы** (для клиента `hq-srv.au-team.irpo`) разблокировать и заполнить поле **«Каталоги по умолчанию для бэкапа»**: `/etc`, затем нажать **Сохранить**.
   * Перейти на вкладку **Статус**, нажать на `hq-srv.au-team.irpo` и выбрать **Полный файловый бэкап**.
# Настройка обратного прокси Nginx, web-аутентификации, центра сертификации и HTTPS (Модуль 3, Задания 2, 3 и 4)

## 1. Настройка DNS-записей и центра сертификации на HQ-SRV (`192.168.100.2`)

Добавление A-записей для сайтов `web.au-team.irpo` и `docker.au-team.irpo`, указывающих на внешний интерфейс маршрутизатора **ISP** (`172.16.1.1`):

```bash
cat >> /etc/bind/zone/db.au-team.irpo << EOF

; Записи для обратного прокси на ISP
web.au-team.irpo.       IN A    172.16.1.1
docker.au-team.irpo.    IN A    172.16.1.1
EOF

systemctl restart bind
```
```bash
mkdir -p /root/ca_tls && cd /root/ca_tls

# Корневой сертификат ЦС
openssl ecparam -genkey -name prime256v1 -out ca.key
openssl req -x509 -new -key ca.key -sha256 -days 365 -out ca.crt \
  -subj "/C=RU/ST=Yamalo-Nenets/L=Novy Urengoy/O=AU-TEAM/OU=IT/CN=AU-TEAM-CA"

# Сертификат для web.au-team.irpo (30 дней)
openssl ecparam -genkey -name prime256v1 -out web.key
cat > web.ext << 'EOF'
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[alt_names]
DNS.1 = web.au-team.irpo
EOF
openssl req -new -key web.key -sha256 -out web.csr \
  -subj "/C=RU/ST=Yamalo-Nenets/L=Novy Urengoy/O=AU-TEAM/CN=web.au-team.irpo"
openssl x509 -req -in web.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out web.crt -days 30 -sha256 -extfile web.ext

# Сертификат для docker.au-team.irpo (30 дней)
openssl ecparam -genkey -name prime256v1 -out docker.key
cat > docker.ext << 'EOF'
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[alt_names]
DNS.1 = docker.au-team.irpo
EOF
openssl req -new -key docker.key -sha256 -out docker.csr \
  -subj "/C=RU/ST=Yamalo-Nenets/L=Novy Urengoy/O=AU-TEAM/CN=docker.au-team.irpo"
openssl x509 -req -in docker.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out docker.crt -days 30 -sha256 -extfile docker.ext
```
```bash
scp /root/ca_tls/ca.crt root@192.168.200.2:/tmp/ca.crt
scp /root/ca_tls/ca.crt /root/ca_tls/web.crt /root/ca_tls/web.key /root/ca_tls/docker.crt /root/ca_tls/docker.key root@172.16.1.1:/tmp/
```

---

## 2. Обеспечение доверия сертификату на клиенте HQ-CLI (`192.168.200.2`)

Установка утилит управления сертификатами и импорт `ca.crt` в системное хранилище ALT Linux и базы профилей браузеров (`cert9.db`):

```bash
apt-get update && apt-get install -y ca-certificates nss-utils
cp /tmp/ca.crt /etc/pki/ca-trust/source/anchors/au-team-ca.crt
update-ca-trust

find /home /root -name "cert9.db" 2>/dev/null | while read db; do
  dir=(dirname "db")
  certutil -D -n "AU-TEAM-CA" -d "sql:\$dir" 2>/dev/null
  certutil -A -n "AU-TEAM-CA" -t "TC,C,T" -i /tmp/ca.crt -d "sql:\$dir"
done
```

---

## 3. Настройка обратного прокси Nginx, web-аутентификации и HTTPS на ISP (`172.16.1.1`)

Установка веб-сервера `nginx`, утилиты генерации паролей `apache2-htpasswd` и создание учётной записи `WEB` с паролем `P@ssw0rd`:

```bash
apt-get update && apt-get install -y nginx apache2-htpasswd
htpasswd -bc /etc/nginx/.htpasswd WEB 'P@ssw0rd'
chmod 640 /etc/nginx/.htpasswd
chown root:_nginx /etc/nginx/.htpasswd
```
```bash
mkdir -p /etc/nginx/ssl /etc/nginx/sites-enabled.d
mv -f /tmp/ca.crt /tmp/web.crt /tmp/web.key /tmp/docker.crt /tmp/docker.key /etc/nginx/ssl/
chmod 600 /etc/nginx/ssl/*.key
```
```bash
cat > /etc/nginx/sites-enabled.d/proxy.conf << 'EOF'
server {
    listen 80;
    server_name web.au-team.irpo docker.au-team.irpo;
    return 301 https://hostrequest_uri;
}

server {
    listen 443 ssl;
    server_name web.au-team.irpo;

    ssl_certificate /etc/nginx/ssl/web.crt;
    ssl_certificate_key /etc/nginx/ssl/web.key;

    location / {
        auth_basic "Restricted Content";
        auth_basic_user_file /etc/nginx/.htpasswd;

        proxy_pass http://172.16.1.2:8080;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}

server {
    listen 443 ssl;
    server_name docker.au-team.irpo;

    ssl_certificate /etc/nginx/ssl/docker.crt;
    ssl_certificate_key /etc/nginx/ssl/docker.key;

    location / {
        proxy_pass http://172.16.2.2:8080;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}
EOF

grep -q "sites-enabled.d" /etc/nginx/nginx.conf || sed -i '/http {/a \    include /etc/nginx/sites-enabled.d/*.conf;' /etc/nginx/nginx.conf
nginx -t && systemctl enable --now nginx && systemctl restart nginx
```
# Настройка обратного прокси-сервера и web-аутентификации на ISP (Модуль 3, Задания 2 и 3)

## 1. Добавление DNS-записей для сайтов на HQ-SRV (`192.168.100.2`)

Добавление A-записей для `web.au-team.irpo` и `docker.au-team.irpo`, указывающих на внешний интерфейс маршрутизатора **ISP** (`172.16.1.1`):

```bash
cat >> /etc/bind/zone/db.au-team.irpo << EOF

; Записи для обратного прокси на ISP
web.au-team.irpo.       IN A    172.16.1.1
docker.au-team.irpo.    IN A    172.16.1.1
EOF

systemctl restart bind
```

---

## 2. Установка Nginx и создание учётной записи для web-аутентификации на ISP (`172.16.1.1`)

Установка веб-сервера `nginx` и утилиты генерации паролей `apache2-htpasswd`:

```bash
apt-get update && apt-get install -y nginx apache2-htpasswd
```

Создание файла паролей `/etc/nginx/.htpasswd` для пользователя `WEB` с паролем `P@ssw0rd` и назначение прав для системной группы `_nginx`:

```bash
htpasswd -bc /etc/nginx/.htpasswd WEB 'P@ssw0rd'
chmod 640 /etc/nginx/.htpasswd
chown root:_nginx /etc/nginx/.htpasswd
```

---

## 3. Настройка виртуальных хостов обратного прокси на ISP

Создание конфигурации `/etc/nginx/sites-enabled.d/proxy.conf` для проксирования запросов к веб-приложению на **HQ-SRV** (`http://172.16.1.2:8080`, с обязательной базовой аутентификацией) и приложению `testapp` на **BR-SRV** (`http://172.16.2.2:8080`):

```bash
mkdir -p /etc/nginx/sites-enabled.d

cat > /etc/nginx/sites-enabled.d/proxy.conf << 'EOF'
server {
    listen 80;
    server_name web.au-team.irpo;

    location / {
        auth_basic "Restricted Content";
        auth_basic_user_file /etc/nginx/.htpasswd;

        proxy_pass http://172.16.1.2:8080;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
    }
}

server {
    listen 80;
    server_name docker.au-team.irpo;

    location / {
        proxy_pass http://172.16.2.2:8080;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
    }
}
EOF
```

Подключение директории `sites-enabled.d` в основной файл `/etc/nginx/nginx.conf`, проверка синтаксиса и запуск службы:

```bash
grep -q "sites-enabled.d" /etc/nginx/nginx.conf || sed -i '/http {/a \    include /etc/nginx/sites-enabled.d/*.conf;' /etc/nginx/nginx.conf
nginx -t
systemctl enable --now nginx
systemctl restart nginx
```

---

## 4. Проверка работы на клиенте HQ-CLI

Проверка запроса без аутентификации (код `401 Unauthorized`), входа с логином `WEB` и паролем `P@ssw0rd` (код `200 OK`) и доступа к приложению `testapp`:

```bash
DOM="au-team.irpo"

curl -I "http://web.\$DOM"
curl -I -u WEB:P@ssw0rd "http://web.\$DOM"
curl -s "http://docker.\$DOM" | head -n 5
```










