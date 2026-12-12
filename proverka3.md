# Сводный чек-лист проверки выполнения Модуля 3

---

## Задание № 1: Массовый импорт пользователей из `Users.csv`

На **BR-SRV** (проверка количества пользователей в домене `au-team.irpo`, атрибутов пользователей и подразделения с пробелом `OU=Cloud storage`):

```bash
samba-tool user list | wc -l
samba-tool user show malexander
samba-tool user show mgilliam
```

На **HQ-CLI** (проверка видимости импортированного пользователя в домене и входа по паролю `P@ssw0rd1`):

```bash
id malexander@au-team.irpo
ssh malexander@au-team.irpo@localhost
```

---

## Задания № 2, № 3 и № 4: Обратный прокси Nginx, web-аутентификация, центр сертификации и HTTPS

На **HQ-SRV** (проверка срока действия выпущенных сертификатов — **30 дней** и наличия `DNS:` имён):

```bash
openssl x509 -in /root/ca_tls/web.crt -noout -text | grep -E "Not Before|Not After|DNS:"
openssl x509 -in /root/ca_tls/docker.crt -noout -text | grep -E "Not Before|Not After|DNS:"
```

На **ISP** (проверка синтаксиса конфигурации Nginx, файла паролей `.htpasswd` для `WEB` и статуса службы):

```bash
nginx -t
systemctl status nginx --no-pager
cat /etc/nginx/.htpasswd
```

На **HQ-CLI** (проверка редиректа `80 -> 443`, базовой аутентификации `WEB:P@ssw0rd` и доверия HTTPS-сертификатам без флага `-k`):

```bash
DOM="au-team.irpo"

curl -I "http://web.$DOM"
curl -I "https://web.$DOM"
curl -I -u WEB:P@ssw0rd "https://web.$DOM"
curl -s "https://docker.$DOM" | head -n 5
```

*(Дополнительная визуальная проверка: открытие `https://au-team.irpo` и `https://au-team.irpo` в Яндекс Браузере на **HQ-CLI** с закрытым замком без предупреждений).*

---

## Задание № 5: Непрерывный мониторинг `atop` на HQ-SRV (интервал 7 минут)

На **HQ-SRV** (проверка статуса службы `atop` и запущенного процесса с аргументом интервала **`420`** секунд):

```bash
systemctl status atop --no-pager
ps aux | grep atop
ls -lh /var/log/atop/
```

---

## Задание № 6: Принт-сервер CUPS и виртуальный PDF-принтер

На **HQ-SRV** (проверка службы `cups`, опубликованного принтера `PDF-Printer` и сохранённых PDF-файлов):

```bash
systemctl status cups --no-pager
lpstat -p -d
ls -la /var/spool/cups-pdf/ANONYMOUS/
```

На **HQ-CLI** (проверка подключённого сетевого принтера и назначения его принтером по умолчанию):

```bash
lpstat -p -d
echo "Final check PDF print" | lp -d PDF-Printer
```

---

## Задание № 7: Инвентаризация `HQ-SRV` и `HQ-CLI` через Ansible (`PC-INFO`)

На **BR-SRV** (проверка наличия директории `/etc/ansible/PC-INFO`, отчётов `.yml` и корректных IP-адресов внутри них):

```bash
ls -la /etc/ansible/PC-INFO/
cat /etc/ansible/PC-INFO/hq-srv.yml
cat /etc/ansible/PC-INFO/hq-cli.yml
```

---

## Задание № 8: Защита SSH с помощью `fail2ban` на HQ-SRV

На **HQ-SRV** (проверка активного изолятора `sshd` на порту `2027` с блокировкой после `3` попыток на `60` секунд):

```bash
systemctl status fail2ban --no-pager
fail2ban-client status sshd
grep -E "port|maxretry|bantime" /etc/fail2ban/jail.local
```

---

## Задание № 9: Резервное копирование директории `/etc` с HQ-SRV на узел хранения HQ-CLI

На **HQ-SRV** (проверка работы сервера управления `urbackup-server` и монтирования сетевого хранилища `192.168.200.2:/backup`):

```bash
systemctl status urbackup-server --no-pager
df -h /backup
```

На **HQ-CLI** (проверка наличия резервной копии каталога `/etc` и всех его поддиректорий в директории `/backup`):

```bash
ls -la /backup/
ls -la /backup/hq-srv.au-team.irpo/*/etc/ | head -n 15
```

*(В веб-консоли `http://192.168.100.2:55414`: наличие группы **`irpo`**, администратора **`irpoadmin`** с паролем **`P@ssw0rd`** и зелёного статуса **`Ok`** для клиента `hq-srv.au-team.irpo`).*
