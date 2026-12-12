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
CSV_FILE="\${1:-/root/import/users.csv}"

tail -n +2 "\$CSV_FILE" | tr -d \('\r' \vert{}\) while IFS=';' read -r fname lname role phone ou street zip city country password; do
  [ -z "\$fname" ] && continue

  first_char=(echo "{fname:0:1}" | tr '[:upper:]' '[:lower:]')
  last_clean=(echo "lname" | tr '[:upper:]' '[:lower:]' | tr -cd 'a-z0-9')
  username="\({first_char}\){last_clean}"

  # Пропускаем пользователя, если он уже существует в домене
  if samba-tool user show "\$username" >/dev/null 2>&1; then
    continue
  fi

  # Создаём подразделение OU (с поддержкой пробелов в названии)
  if [ -n "\$ou" ]; then
    samba-tool ou create "OU=\$ou" >/dev/null 2>&1
    samba-tool user create "username" "password" \
      --given-name="\$fname" \
      --surname="\$lname" \
      --job-title="\$role" \
      --department="\$ou" \
      --telephone-number="\$phone" \
      --userou="OU=\$ou"
  else
    samba-tool user create "username" "password" \
      --given-name="\$fname" \
      --surname="\$lname" \
      --job-title="\$role" \
      --telephone-number="\$phone"
  fi

  # Заполнение адресных атрибутов в базе Samba LDAP
  user_dn=\$(samba-tool user show "\$username" 2>/dev/null | grep "^dn:" | cut -d' ' -f2-)
  if [ -n "\$user_dn" ]; then
    ldbmodify -H /var/lib/samba/private/sam.ldb << LDIF >/dev/null 2>&1
dn: \$user_dn
changetype: modify
replace: streetAddress
streetAddress: \$street
-
replace: postalCode
postalCode: \$zip
-
replace: l
l: \$city
-
replace: co
co: \$country
LDIF
  fi

  echo "Импортирован: username (fname lname) -> OU=ou"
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

## 1. Установка и настройка сервера печати CUPS на HQ-SRV (`192.168.100.2`)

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
## 2. Подключение виртуального PDF-принтера на клиенте HQ-CLI (`192.168.200.2`)

Установка пакета `cups` и запуск службы печати на клиенте:

```bash
apt-get update && apt-get install -y cups
systemctl enable --now cups
```
```bash
lpadmin -p PDF-Printer -E -v ipp://192.168.100.2:631/printers/PDF-Printer
lpoptions -d PDF-Printer
```





