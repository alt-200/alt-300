# Чек-лист проверки Модуля 1

## 1. Базовая настройка и IP-адресация (на всех устройствах)

Проверка полного доменного имени (FQDN), часового пояса и IP-адресов на интерфейсах:

```bash
hostnamectl
timedatectl
ip -c -br a
```

---

## 2. Доступ в Интернет и NAT (ISP, HQ-RTR, BR-RTR)

На **ISP**, **HQ-RTR** и **BR-RTR** проверить маршруты, правила NAT и доступность глобальной сети:

```bash
ip r
iptables -t nat -L -n -v
ping -c 2 77.88.8.8
```

---

## 3. Учётные записи и права sudo

На **HQ-SRV** и **BR-SRV** проверить `sshuser` (UID должен быть `2027`, без пароля для `sudo`):

```bash
id sshuser
su - sshuser -c "sudo whoami"
```

На **HQ-RTR** и **BR-RTR** проверить `net_admin`:

```bash
id net_admin
su - net_admin -c "sudo whoami"
```

---

## 4. Коммутация VLAN (HQ-RTR, HQ-SRV, HQ-CLI)

На **HQ-RTR** проверить подинтерфейсы VLAN 100, 200, 999 и доступность шлюзов:

```bash
ip -d link show ens2.100
ip -d link show ens2.200
ip -d link show ens2.999
```

С **HQ-SRV** и **HQ-CLI** проверить пинг до своих шлюзов:

```bash
ping -c 2 192.168.100.1
ping -c 2 192.168.200.1
```

---

## 5. Безопасный удалённый доступ SSH (HQ-SRV, BR-SRV)

Проверка параметров конфигурации (порт `2027`, `MaxAuthTries 2`, баннер, `AllowUsers sshuser`) и статуса службы:

```bash
sshd -T | grep -E "port|maxauthtries|banner|allowusers"
cat /etc/openssh/sshd_banner
systemctl status sshd
```

Тестовое подключение (например, с **HQ-RTR** на **HQ-SRV** и **BR-SRV** — должен показаться баннер `Authorized access only`):

```bash
ssh -p 2027 sshuser@192.168.100.2
ssh -p 2027 sshuser@172.16.20.2
```

---

## 6. GRE-туннель (HQ-RTR, BR-RTR)

Проверка состояния туннеля и пинг между концами (`10.10.10.1/30` и `10.10.10.2/30`):

На **HQ-RTR**:

```bash
ip tunnel show gre1
ping -c 2 10.10.10.2
```

На **BR-RTR**:

```bash
ip tunnel show gre1
ping -c 2 10.10.10.1
```

---

## 7. Динамическая маршрутизация OSPF и MD5 (HQ-RTR, BR-RTR, BR-FW)

Проверка соседства (`Full`), маршрутов OSPF и MD5-аутентификации на туннеле:

```bash
vtysh -c "show ip ospf neighbor"
vtysh -c "show ip route ospf"
vtysh -c "show ip ospf interface gre1"
```

Сквозная проверка связи между офисами (выполнить с **HQ-CLI** до **BR-SRV** и обратно):

```bash
ping -c 2 172.16.20.2
```

С **BR-SRV** до **HQ-SRV** и **HQ-CLI**:

```bash
ping -c 2 192.168.100.2
ping -c 2 192.168.200.2
```

---

## 8. Доступ в Интернет из обоих офисов (HQ-CLI, BR-SRV)

Проверка работы NAT для внутренних клиентов центрального офиса и филиала (выполнить на **HQ-CLI** и **BR-SRV**):

```bash
ping -c 2 77.88.8.8
```

---

## 9. DHCP-сервер и клиент (HQ-RTR, HQ-CLI)

На **HQ-RTR** проверить статус службы и выданные аренды:

```bash
systemctl status dhcpd
cat /var/lib/dhcp/dhcpd/state/dhcpd.leases
```

На **HQ-CLI** проверить полученный IP, шлюз, DNS-сервер (`192.168.100.2`) и домен (`au-team.irpo`):

```bash
ip -c -br a
ip r
cat /etc/resolv.conf
```

---

## 10. Инфраструктура DNS (HQ-SRV, HQ-CLI, BR-SRV)

На **HQ-SRV** проверить синтаксис зон и статус службы:

```bash
named-checkconf -z
systemctl status bind
```

На **HQ-CLI** и **BR-SRV** проверить прямое и обратное разрешение имён и доступ во внешний интернет по домену:

```bash
nslookup hq-rtr.au-team.irpo
nslookup hq-srv.au-team.irpo
nslookup hq-cli.au-team.irpo
nslookup br-rtr.au-team.irpo
nslookup br-fw.au-team.irpo
nslookup br-srv.au-team.irpo
```

```bash
nslookup 192.168.100.1
nslookup 192.168.100.2
nslookup 192.168.200.2
nslookup 172.16.10.1
nslookup 172.16.20.1
nslookup 172.16.20.2
```

```bash
nslookup ya.ru
```
