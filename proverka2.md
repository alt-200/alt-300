# Чек-лист проверки выполнения Модуля 2

---

## Задание № 1: Контроллер домена Samba DC, группа `hq`, пользователи `hquser1..5` и права `sudo`

На **BR-SRV** (проверка домена, политики паролей и состава группы `hq`):

```bash
systemctl status samba --no-pager
samba-tool domain info 127.0.0.1
samba-tool domain passwordsettings show
samba-tool group listmembers hq
```

На **HQ-CLI** (проверка видимости доменного пользователя, входа и разрешённых команд `sudo`):

```bash
id hquser1@au-team.irpo
ssh hquser1@au-team.irpo@localhost
```

Внутри сессии `hquser1@au-team.irpo` (команды `id`, `cat`, `grep` должны работать без пароля, а `ls /root` — отклоняться):

```bash
sudo -l
sudo id
sudo cat /etc/hostname
sudo grep root /etc/passwd
sudo ls /root
```

---

## Задание № 2: Дисковый массив RAID 0 на HQ-SRV

На **HQ-SRV** (проверка статуса массива `/dev/md0` и примонтированного раздела `/raid` объёмом `2 ГБ`):

```bash
cat /proc/mdstat
mdadm --detail /dev/md0
df -h /raid
grep "/raid" /etc/fstab
```

---

## Задание № 3: Сетевая файловая система NFS

На **HQ-SRV** (проверка службы `nfs-server` и опубликованного каталога `/raid/nfs` для подсети `192.168.200.0/28`):

```bash
systemctl status nfs-server --no-pager
exportfs -v
```

На **HQ-CLI** (проверка автомонтирования в `/mnt/nfs` и прав записи):

```bash
df -h /mnt/nfs
grep "/mnt/nfs" /etc/fstab
touch /mnt/nfs/check_nfs && ls -l /mnt/nfs/check_nfs && rm -f /mnt/nfs/check_nfs
```

---

## Задание № 4: Служба точного времени Chrony

На **HQ-RTR** и **BR-RTR** (проверка работы сервера времени и клиентов):

```bash
systemctl status chronyd --no-pager
chronyc sources -v
chronyc clients
```

На **HQ-SRV**, **BR-SRV** и **HQ-CLI** (проверка синхронизации с маршрутизаторами):

```bash
chronyc sources -v
chronyc tracking
```

---

## Задание № 5: Система управления конфигурациями Ansible

На **BR-SRV** (проверка конфигурации и ответа `pong` без предупреждений от всех 4 управляемых узлов):

```bash
ls -la /etc/ansible
ansible all -m ping
```

---

## Задание № 6: Веб-приложение `testapp` в Docker на BR-SRV

На **BR-SRV** (проверка запущенных контейнеров `testapp-web` и `testapp-db` с автозапуском):

```bash
docker ps
curl -I http://172.16.20.2:8080
```

На **HQ-CLI** (проверка открытия сайта в браузере и сохранности данных после перезагрузки `BR-SRV`):

```bash
curl -I http://172.16.20.2:8080
```

---

## Задание № 7: Веб-приложение на Apache и MariaDB на HQ-SRV

На **HQ-SRV** (проверка служб `httpd2`, `mariadb` и базы данных `webdb`):

```bash
systemctl status httpd2 mariadb --no-pager
mysql -u web -pP@ssw0rd -e "SHOW DATABASES;"
curl -I http://192.168.100.2
```

На **HQ-CLI** (проверка доступности сайта по HTTP):

```bash
curl -I http://192.168.100.2
```

---

## Задание № 8: Проброс портов (DNAT) на маршрутизаторах

На **HQ-RTR** и **BR-RTR** (проверка правил `PREROUTING` в таблице `nat`):

```bash
iptables -t nat -L PREROUTING -n -v
```

На **ISP** (проверка доступности обоих веб-приложений из внешней сети через порт `8080`):

```bash
curl -I http://172.16.1.2:8080
curl -I http://172.16.2.2:8080
```
