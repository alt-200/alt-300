# Настройка службы точного времени Chrony (Модуль 2, Задание 4)
## 1. Настройка NTP-сервера на ISP (Stratum 5)
```bash
apt-get update && apt-get install -y chrony
```
```bash
cat > /etc/chrony.conf << EOF
driftfile /var/lib/chrony/drift
makestep 1.0 3
rtcsync
allow 172.16.0.0/16
allow 192.168.0.0/16
local stratum 5
logdir /var/log/chrony
EOF
```
```bash
systemctl enable --now chronyd
systemctl restart chronyd
```
---
Выполнить на каждой из четырёх машин (`HQ-SRV`, `HQ-CLI`, `BR-RTR`, `BR-SRV`):

```bash
apt-get update && apt-get install -y chrony
```

```bash
cat > /etc/chrony.conf << EOF
server 172.16.1.1 iburst
driftfile /var/lib/chrony/drift
makestep 1.0 3
rtcsync
logdir /var/log/chrony
EOF
```

```bash
systemctl enable --now chronyd
systemctl restart chronyd
```
# Статическая трансляция портов DNAT (Модуль 2, Задание 8)
## 1. Настройка на маршрутизаторе HQ-RTR
```bash
iptables -t nat -A PREROUTING -i ens1 -p tcp --dport 8080 -j DNAT --to-destination 192.168.100.2:80
iptables -t nat -A PREROUTING -i ens1 -p tcp --dport 2027 -j DNAT --to-destination 192.168.100.2:2027
iptables -A FORWARD -p tcp -d 192.168.100.2 --dport 80 -j ACCEPT
iptables -A FORWARD -p tcp -d 192.168.100.2 --dport 2027 -j ACCEPT
iptables-save > /etc/sysconfig/iptables
```

---

## 2. Настройка на маршрутизаторе BR-RTR
```bash
iptables -t nat -A PREROUTING -i ens1 -p tcp --dport 8080 -j DNAT --to-destination 172.16.20.2:8080
iptables -t nat -A PREROUTING -i ens1 -p tcp --dport 2027 -j DNAT --to-destination 172.16.20.2:2027
iptables -A FORWARD -p tcp -d 172.16.20.2 --dport 8080 -j ACCEPT
iptables -A FORWARD -p tcp -d 172.16.20.2 --dport 2027 -j ACCEPT
iptables-save > /etc/sysconfig/iptables
```
# Настройка дискового массива RAID 0 на HQ-SRV (Модуль 2, Задание 2)
Убедитесь, что два дополнительных диска по 1 ГБ (`sdb` и `sdc`) отображаются в системе:
```bash
apt-get update && apt-get install -y mdadm
```
```bash
mdadm --create /dev/md0 --level=0 --raid-devices=2 /dev/sdb /dev/sdc
```
```bash
mkdir -p /etc/mdadm
mdadm --detail --scan > /etc/mdadm.conf
```
```bash
mkfs.ext4 /dev/md0
```
```bash
mkdir -p /raid
echo "/dev/md0 /raid ext4 defaults 0 0" >> /etc/fstab
mount -a
```
# Настройка сетевой файловой системы NFS (Модуль 2, Задание 3)

## 1. Настройка NFS-сервера на HQ-SRV
```bash
apt-get update && apt-get install -y nfs-server
```
```bash
mkdir -p /raid/nfs
chmod 777 /raid/nfs
```
```bash
echo "/raid/nfs 192.168.200.0/28(rw,sync,no_subtree_check,no_root_squash)" > /etc/exports
```
```bash
exportfs -ra
systemctl enable --now nfs-server
```
---

## 2. Настройка NFS-клиента на HQ-CLI

```bash
apt-get update && apt-get install -y nfs-utils
```
```bash
mkdir -p /mnt/nfs
echo "192.168.100.2:/raid/nfs /mnt/nfs nfs defaults,_netdev 0 0" >> /etc/fstab
mount -a
```




















## Задание 9: Удобным способом установите приложение Яндекс Браузер на HQ-CLI.

```bash
apt-get update && apt-get install yandex-browser -y
```
