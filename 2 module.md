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
# Настройка Ansible на BR-SRV (Модуль 2, Задание 5)

## 1. Подготовка доступа по SSH на управляемых машинах

На **HQ-CLI** разрешить вход пользователя `root` по паролю для первичного копирования SSH-ключа:

```bash
sed -i 's/^#PermitRootLogin.*/PermitRootLogin yes/' /etc/openssh/sshd_config
sed -i 's/^PermitRootLogin.*/PermitRootLogin yes/' /etc/openssh/sshd_config
systemctl enable --now sshd
systemctl restart sshd
```
## 2. Установка Ansible и настройка SSH-ключей на BR-SRV
```bash
apt-get update && apt-get install -y ansible
```
```bash
ssh-keygen -t rsa -b 2048 -f ~/.ssh/id_rsa -N ""
```
```bash
ssh-copy-id -p 2027 sshuser@192.168.100.2
ssh-copy-id root@192.168.200.2
ssh-copy-id net_admin@192.168.100.1
ssh-copy-id net_admin@172.16.10.1
```
```bash
mkdir -p /etc/ansible

cat > /etc/ansible/ansible.cfg << EOF
[defaults]
inventory = /etc/ansible/hosts
host_key_checking = False
interpreter_python = auto_silent
deprecation_warnings = False

[ssh_connection]
transfer_method = piped
EOF
```
```bash
cat > /etc/ansible/hosts << EOF
[servers]
hq-srv ansible_host=192.168.100.2 ansible_port=2027 ansible_user=sshuser ansible_become=yes

[clients]
hq-cli ansible_host=192.168.200.2 ansible_port=22 ansible_user=root

[routers]
hq-rtr ansible_host=192.168.100.1 ansible_port=22 ansible_user=net_admin ansible_become=yes
br-rtr ansible_host=172.16.10.1 ansible_port=22 ansible_user=net_admin ansible_become=yes
EOF
```
# Развёртывание веб-приложения в Docker на BR-SRV (Модуль 2, Задание 6)

## 1. Монтирование `Additional.iso` и копирование файлов

```bash
mkdir -p /mnt/iso /opt/testapp
mount /dev/sr0 /mnt/iso
cp -r /mnt/iso/docker/* /opt/testapp/
ls -la /opt/testapp
```
```bash
apt-get update && apt-get install -y docker-engine docker-compose
```
```bash
systemctl enable --now docker
```
```bash
docker load -i /opt/testapp/mariadb_latest.tar
docker load -i /opt/testapp/site_latest.tar
docker images
```
```bash
cat > /opt/testapp/compose.yaml << EOF
services:
  db:
    image: mariadb:10.11
    container_name: testapp-db
    restart: always
    environment:
      MARIADB_DATABASE: testdb
      MARIADB_USER: testuser
      MARIADB_PASSWORD: Password123
      MARIADB_ROOT_PASSWORD: RootPassword123
    volumes:
      - db_data:/var/lib/mysql

  web:
    image: site:latest
    container_name: testapp-web
    restart: always
    depends_on:
      - db
    ports:
      - "8080:8000"
    environment:
      DB_TYPE: maria
      DB_HOST: db
      DB_NAME: testdb
      DB_PORT: 3306
      DB_USER: testuser
      DB_PASS: Password123

volumes:
  db_data:
EOF
```
```bash
cd /opt/testapp && docker compose up -d
```





















## Задание 9: Удобным способом установите приложение Яндекс Браузер на HQ-CLI.

```bash
apt-get update && apt-get install yandex-browser -y
```
