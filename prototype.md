# ISP

```bash
nano /etc/apt/sources.list.d/alt.list 
rpm [p11] http://192.168.1.150 p11/branch/x86_64 classic
rpm [p11] http://192.168.1.150 p11/branch/noarch classic
```

```bash
hostnamectl set-hostname isp.au-team.irpo; exec bash
```

```bash
timedatectl set-timezone Asia/Yekaterinburg
```

```bash
mkdir -p /etc/net/ifaces/ens1 /etc/net/ifaces/ens2 /etc/net/ifaces/ens3
```

```bash
cat > /etc/net/ifaces/ens1/options << EOF
BOOTPROTO=dhcp
TYPE=eth
EOF
```

```bash
cat > /etc/net/ifaces/ens2/options << EOF
BOOTPROTO=static
TYPE=eth
EOF
```

```bash
cat > /etc/net/ifaces/ens3/options << EOF
BOOTPROTO=static
TYPE=eth
EOF
```

```bash
cat > /etc/NetworkManager/conf.d/unmanaged.conf << EOF
[keyfile]
unmanaged-devices=interface-name:ens1;interface-name:ens2;interface-name:ens3
EOF
```

```bash
echo "172.16.1.1/28" > /etc/net/ifaces/ens2/ipv4address
echo "172.16.2.1/28" > /etc/net/ifaces/ens3/ipv4address
```

```bash
vim /etc/net/sysctl.conf
sysctl -p 
systemctl restart network
reboot
```

```bash
apt-get update && apt-get install -y iptables tzdata
```

```bash
iptables -t nat -A POSTROUTING -o ens1 -s 172.16.1.0/28 -j MASQUERADE
iptables -t nat -A POSTROUTING -o ens1 -s 172.16.2.0/28 -j MASQUERADE
iptables -A FORWARD -i ens2 -o ens1 -s 172.16.1.0/28 -j ACCEPT
iptables -A FORWARD -i ens3 -o ens1 -s 172.16.2.0/28 -j ACCEPT
iptables -A FORWARD -s 172.16.0.0/16 -d 172.16.0.0/16 -j ACCEPT
iptables -A FORWARD -m state --state RELATED,ESTABLISHED -j ACCEPT
```

```bash
iptables-save > /etc/sysconfig/iptables
systemctl enable --now iptables
```

---

# HQ-RTR

```bash
nano /etc/apt/sources.list.d/alt.list 
rpm [p11] http://192.168.1.150 p11/branch/x86_64 classic
rpm [p11] http://192.168.1.150 p11/branch/noarch classic
```

```bash
hostnamectl set-hostname hq-rtr.au-team.irpo; exec bash
```

```bash
timedatectl set-timezone Asia/Yekaterinburg
```

```bash
mkdir -p /etc/net/ifaces/ens1 /etc/net/ifaces/ens2 /etc/net/ifaces/ens2.100 /etc/net/ifaces/ens2.200 /etc/net/ifaces/ens2.999 /etc/net/ifaces/gre1
```

```bash
cat > /etc/net/ifaces/ens1/options << EOF
BOOTPROTO=static
TYPE=eth
DISABLED=no
CONFIG_IPV4=yes
NM_CONTROLLED=no
EOF
```

```bash
echo "172.16.1.2/28" > /etc/net/ifaces/ens1/ipv4address
echo "default via 172.16.1.1" > /etc/net/ifaces/ens1/ipv4route
echo "nameserver 77.88.8.7" > /etc/net/ifaces/ens1/resolv.conf
```

```bash
cat > /etc/net/ifaces/ens2/options << EOF
BOOTPROTO=none
TYPE=eth
DISABLED=no
NM_CONTROLLED=no
EOF
```

```bash
cat > /etc/net/ifaces/ens2.100/options << EOF
BOOTPROTO=static
TYPE=vlan
VID=100
HOST=ens2
DISABLED=no
CONFIG_IPV4=yes
NM_CONTROLLED=no
EOF
```

```bash
echo "192.168.100.1/27" > /etc/net/ifaces/ens2.100/ipv4address
```

```bash
cat > /etc/net/ifaces/ens2.200/options << EOF
BOOTPROTO=static
TYPE=vlan
VID=200
HOST=ens2
DISABLED=no
CONFIG_IPV4=yes
NM_CONTROLLED=no
EOF
```

```bash
echo "192.168.200.1/28" > /etc/net/ifaces/ens2.200/ipv4address
```

```bash
cat > /etc/net/ifaces/ens2.999/options << EOF
BOOTPROTO=static
TYPE=vlan
VID=999
HOST=ens2
DISABLED=no
CONFIG_IPV4=yes
NM_CONTROLLED=no
EOF
```

```bash
echo "192.168.99.1/29" > /etc/net/ifaces/ens2.999/ipv4address
```

```bash
cat > /etc/net/ifaces/gre1/options << EOF
TYPE=iptun
TUNTYPE=gre
TUNLOCAL=172.16.1.2
TUNREMOTE=172.16.2.2
TUNOPTIONS='ttl 64'
DISABLED=no
CONFIG_IPV4=yes
EOF
```

```bash
echo "10.10.10.1/30" > /etc/net/ifaces/gre1/ipv4address
```

```bash
cat > /etc/NetworkManager/conf.d/unmanaged.conf << EOF
[keyfile]
unmanaged-devices=interface-name:ens1;interface-name:ens2;interface-name:ens2.100;interface-name:ens2.200;interface-name:ens2.999;interface-name:gre1
EOF
```

```bash
vim /etc/net/sysctl.conf
sysctl -p 
systemctl restart network
reboot
```

```bash
useradd -m -s /bin/bash net_admin
echo "net_admin:P@ssw0rd" | chpasswd
usermod -a -G wheel net_admin
echo "net_admin ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/net_admin
chmod 440 /etc/sudoers.d/net_admin
```

```bash
apt-get update && apt-get install -y iptables tzdata sudo frr dhcp-server nano
```

```bash
iptables -t nat -A POSTROUTING -o ens1 -s 192.168.100.0/27 -j MASQUERADE
iptables -t nat -A POSTROUTING -o ens1 -s 192.168.200.0/28 -j MASQUERADE
iptables -t nat -A POSTROUTING -o ens1 -s 192.168.99.0/29 -j MASQUERADE
iptables -A FORWARD -i ens2.100 -o ens1 -s 192.168.100.0/27 -j ACCEPT
iptables -A FORWARD -i ens2.200 -o ens1 -s 192.168.200.0/28 -j ACCEPT
iptables -A FORWARD -i ens2.999 -o ens1 -s 192.168.99.0/29 -j ACCEPT
iptables -A FORWARD -s 192.168.0.0/16 -d 192.168.0.0/16 -j ACCEPT
iptables -A FORWARD -s 192.168.0.0/16 -d 172.16.0.0/16 -j ACCEPT
iptables -A FORWARD -s 172.16.0.0/16 -d 192.168.0.0/16 -j ACCEPT
iptables -A FORWARD -s 10.10.10.0/30 -j ACCEPT
iptables -A FORWARD -d 10.10.10.0/30 -j ACCEPT
iptables -A FORWARD -m state --state RELATED,ESTABLISHED -j ACCEPT
```

```bash
iptables-save > /etc/sysconfig/iptables
systemctl enable --now iptables
```

```bash
sed -i 's/ospfd=no/ospfd=yes/' /etc/frr/daemons
sed -i 's/zebra=no/zebra=yes/' /etc/frr/daemons
systemctl enable --now frr
systemctl restart frr
```

```bash
vtysh -c "conf t" \
 -c "router ospf" \
 -c "ospf router-id 1.1.1.1" \
 -c "network 10.10.10.0/30 area 0" \
 -c "network 192.168.100.0/27 area 0" \
 -c "network 192.168.200.0/28 area 0" \
 -c "network 192.168.99.0/29 area 0" \
 -c "passive-interface default" \
 -c "no passive-interface gre1" \
 -c "exit" \
 -c "interface gre1" \
 -c "ip ospf authentication message-digest" \
 -c "ip ospf message-digest-key 1 md5 P@ssw0rd" \
 -c "exit" \
 -c "exit" \
 -c "wr"
```

```bash
cat > /etc/dhcp/dhcpd.conf << EOF
ddns-update-style none;

subnet 192.168.200.0 netmask 255.255.255.240 {
    option routers                  192.168.200.1;
    option subnet-mask              255.255.255.240;
    option domain-name              "au-team.irpo";
    option domain-name-servers      192.168.100.2;
    range dynamic-bootp 192.168.200.2 192.168.200.14;
    default-lease-time 600;
    max-lease-time 7200;
}
EOF
```

```bash
echo 'DHCPDARGS="ens2.200"' > /etc/sysconfig/dhcpd
systemctl restart dhcpd
systemctl enable --now dhcpd
```

```bash
sed -i 's/nameserver 77.88.8.7/nameserver 192.168.100.2/' /etc/net/ifaces/ens1/resolv.conf
systemctl restart network
```

---

# HQ-SRV

```bash
nano /etc/apt/sources.list.d/alt.list 
rpm [p11] http://192.168.1.150 p11/branch/x86_64 classic
rpm [p11] http://192.168.1.150 p11/branch/noarch classic
```

```bash
hostnamectl set-hostname hq-srv.au-team.irpo; exec bash
```

```bash
timedatectl set-timezone Asia/Yekaterinburg
```

```bash
mkdir -p /etc/net/ifaces/ens1
```

```bash
cat > /etc/net/ifaces/ens1/options << EOF
BOOTPROTO=static
TYPE=eth
EOF
```

```bash
echo "192.168.100.2/27" > /etc/net/ifaces/ens1/ipv4address
echo "default via 192.168.100.1" > /etc/net/ifaces/ens1/ipv4route
echo "nameserver 77.88.8.7" > /etc/net/ifaces/ens1/resolv.conf
```

```bash
cat > /etc/NetworkManager/conf.d/unmanaged.conf << EOF
[keyfile]
unmanaged-devices=interface-name:ens1
EOF
```

```bash
systemctl restart network
reboot
```

```bash
useradd sshuser -u 2027 -U -m -s /bin/bash
echo "sshuser:P@ssw0rd" | chpasswd
usermod -a -G wheel sshuser
echo "sshuser ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/sshuser
chmod 440 /etc/sudoers.d/sshuser
```

```bash
apt-get update && apt-get install -y openssh-server bind nano
```

```bash
cat > /etc/openssh/sshd_config << EOF
Port 2027
MaxAuthTries 2
Banner /etc/openssh/sshd_banner
AllowUsers sshuser
EOF
```

```bash
echo "Authorized access only" > /etc/openssh/sshd_banner
systemctl enable --now sshd
systemctl restart sshd
```

```bash
cat > /etc/bind/options.conf << EOF
options {
    directory "/etc/bind/zone";
    listen-on { 127.0.0.1; 192.168.100.2; };
    allow-query { any; };
    allow-recursion { any; };
    dnssec-validation no;
    forward first;
    forwarders { 77.88.8.7; 77.88.8.3; };
};
EOF
```

```bash
cat > /etc/bind/local.conf << EOF
zone "au-team.irpo" {
    type master;
    file "/etc/bind/zone/db.au-team.irpo";
};

zone "100.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zone/db.192.168.100";
};

zone "200.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zone/db.192.168.200";
};

zone "10.16.172.in-addr.arpa" {
    type master;
    file "/etc/bind/zone/db.172.16.10";
};

zone "20.16.172.in-addr.arpa" {
    type master;
    file "/etc/bind/zone/db.172.16.20";
};
EOF
```

```bash
cat > /etc/bind/zone/db.au-team.irpo << EOF
\$TTL 86400
@   IN  SOA hq-srv.au-team.irpo. root.au-team.irpo. (
        2026120901 ; serial
        3600       ; refresh
        1800       ; retry
        604800     ; expire
        86400 )    ; minimum

    IN  NS  hq-srv.au-team.irpo.

hq-rtr   IN  A   192.168.100.1
hq-srv   IN  A   192.168.100.2
hq-cli   IN  A   192.168.200.2
br-rtr   IN  A   172.16.10.1
br-fw    IN  A   172.16.20.1
br-srv   IN  A   172.16.20.2
EOF
```

```bash
cat > /etc/bind/zone/db.192.168.100 << EOF
\$TTL 86400
@   IN  SOA hq-srv.au-team.irpo. root.au-team.irpo. (
        2026120901 3600 1800 604800 86400 )
    IN  NS  hq-srv.au-team.irpo.

1   IN  PTR  hq-rtr.au-team.irpo.
2   IN  PTR  hq-srv.au-team.irpo.
EOF
```

```bash
cat > /etc/bind/zone/db.192.168.200 << EOF
\$TTL 86400
@   IN  SOA hq-srv.au-team.irpo. root.au-team.irpo. (
        2026120901 3600 1800 604800 86400 )
    IN  NS  hq-srv.au-team.irpo.

2   IN  PTR  hq-cli.au-team.irpo.
EOF
```

```bash
cat > /etc/bind/zone/db.172.16.10 << EOF
\$TTL 86400
@   IN  SOA hq-srv.au-team.irpo. root.au-team.irpo. (
        2026120901 3600 1800 604800 86400 )
    IN  NS  hq-srv.au-team.irpo.

1   IN  PTR  br-rtr.au-team.irpo.
EOF
```

```bash
cat > /etc/bind/zone/db.172.16.20 << EOF
\$TTL 86400
@   IN  SOA hq-srv.au-team.irpo. root.au-team.irpo. (
        2026120901 3600 1800 604800 86400 )
    IN  NS  hq-srv.au-team.irpo.

1   IN  PTR  br-fw.au-team.irpo.
2   IN  PTR  br-srv.au-team.irpo.
EOF
```

```bash
chown -R root:named /etc/bind/zone
named-checkconf -z
```

```bash
systemctl enable --now bind
systemctl restart bind
```

```bash
rm -f /etc/net/ifaces/ens1/resolv.conf
echo "name_servers=127.0.0.1" > /etc/resolvconf.conf
resolvconf -u
systemctl restart network
```
# HQ-CLI

```bash
hostnamectl set-hostname hq-cli.au-team.irpo; exec bash
```

```bash
timedatectl set-timezone Asia/Yekaterinburg
```

# BR-RTR

```bash
hostnamectl set-hostname br-rtr.au-team.irpo; exec bash
```

```bash
timedatectl set-timezone Asia/Yekaterinburg
```

```bash
mkdir -p /etc/net/ifaces/ens1 /etc/net/ifaces/ens4 /etc/net/ifaces/gre1
```

```bash
cat > /etc/NetworkManager/conf.d/unmanaged.conf << EOF
[keyfile]
unmanaged-devices=interface-name:ens1;interface-name:ens4;interface-name:gre1
EOF
```

```bash
cat > /etc/net/ifaces/ens1/options << EOF
BOOTPROTO=static
TYPE=eth
DISABLED=no
CONFIG_IPV4=yes
NM_CONTROLLED=no
EOF
```

```bash
echo "172.16.2.2/28" > /etc/net/ifaces/ens1/ipv4address
echo "default via 172.16.2.1" > /etc/net/ifaces/ens1/ipv4route
echo "nameserver 77.88.8.7" > /etc/net/ifaces/ens1/resolv.conf
```

```bash
cat > /etc/net/ifaces/ens4/options << EOF
BOOTPROTO=static
TYPE=eth
DISABLED=no
CONFIG_IPV4=yes
NM_CONTROLLED=no
EOF
```

```bash
echo "172.16.10.1/30" > /etc/net/ifaces/ens4/ipv4address
```

```bash
cat > /etc/net/ifaces/gre1/options << EOF
TYPE=iptun
TUNTYPE=gre
TUNLOCAL=172.16.2.2
TUNREMOTE=172.16.1.2
TUNOPTIONS='ttl 64'
DISABLED=no
CONFIG_IPV4=yes
EOF
```

```bash
echo "10.10.10.2/30" > /etc/net/ifaces/gre1/ipv4address
```

```bash
vim /etc/net/sysctl.conf
sysctl -p 
systemctl restart network
reboot
```

```bash
useradd -m -s /bin/bash net_admin
echo "net_admin:P@ssw0rd" | chpasswd
usermod -a -G wheel net_admin
echo "net_admin ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/net_admin
chmod 440 /etc/sudoers.d/net_admin
```

```bash
apt-get update && apt-get install -y tzdata iptables sudo frr nano
```

```bash
iptables -t nat -A POSTROUTING -o ens1 -s 172.16.10.0/30 -j MASQUERADE
iptables -t nat -A POSTROUTING -o ens1 -s 172.16.20.0/28 -j MASQUERADE
iptables -A FORWARD -i ens4 -o ens1 -s 172.16.10.0/30 -j ACCEPT
iptables -A FORWARD -i ens4 -o ens1 -s 172.16.20.0/28 -j ACCEPT
iptables -A FORWARD -s 172.16.0.0/16 -d 192.168.0.0/16 -j ACCEPT
iptables -A FORWARD -s 192.168.0.0/16 -d 172.16.0.0/16 -j ACCEPT
iptables -A FORWARD -s 10.10.10.0/30 -j ACCEPT
iptables -A FORWARD -d 10.10.10.0/30 -j ACCEPT
iptables -A FORWARD -m state --state RELATED,ESTABLISHED -j ACCEPT
```

```bash
iptables-save > /etc/sysconfig/iptables
systemctl enable --now iptables
```

```bash
sed -i 's/ospfd=no/ospfd=yes/' /etc/frr/daemons
sed -i 's/zebra=no/zebra=yes/' /etc/frr/daemons
systemctl enable --now frr
systemctl restart frr
```

```bash
vtysh -c "conf t" \
 -c "router ospf" \
 -c "ospf router-id 2.2.2.2" \
 -c "network 10.10.10.0/30 area 0" \
 -c "network 172.16.10.0/30 area 0" \
 -c "passive-interface default" \
 -c "no passive-interface gre1" \
 -c "no passive-interface ens4" \
 -c "exit" \
 -c "interface gre1" \
 -c "ip ospf authentication message-digest" \
 -c "ip ospf message-digest-key 1 md5 P@ssw0rd" \
 -c "exit" \
 -c "exit" \
 -c "wr"
```

```bash
sed -i 's/nameserver 77.88.8.7/nameserver 192.168.100.2/' /etc/net/ifaces/ens1/resolv.conf
systemctl restart network
```
# BR-FW

```bash
hostnamectl set-hostname br-fw.au-team.irpo; exec bash
```

```bash
timedatectl set-timezone Asia/Yekaterinburg
```

```bash
mkdir -p /etc/net/ifaces/ens1 /etc/net/ifaces/ens5
```

```bash
cat > /etc/NetworkManager/conf.d/unmanaged.conf << EOF
[keyfile]
unmanaged-devices=interface-name:ens1;interface-name:ens5
EOF
```

```bash
cat > /etc/net/ifaces/ens1/options << EOF
BOOTPROTO=static
TYPE=eth
DISABLED=no
CONFIG_IPV4=yes
NM_CONTROLLED=no
EOF
```

```bash
echo "172.16.10.2/30" > /etc/net/ifaces/ens1/ipv4address
echo "default via 172.16.10.1" > /etc/net/ifaces/ens1/ipv4route
echo "nameserver 77.88.8.7" > /etc/net/ifaces/ens1/resolv.conf
```

```bash
cat > /etc/net/ifaces/ens5/options << EOF
BOOTPROTO=static
TYPE=eth
DISABLED=no
CONFIG_IPV4=yes
NM_CONTROLLED=no
EOF
```

```bash
echo "172.16.20.1/28" > /etc/net/ifaces/ens5/ipv4address
```

```bash
vim /etc/net/sysctl.conf
sysctl -p 
systemctl restart network
reboot
```

```bash
apt-get update && apt-get install -y iptables tzdata frr nano
```

```bash
iptables -A FORWARD -i ens5 -o ens1 -j ACCEPT
iptables -A FORWARD -i ens1 -o ens5 -j ACCEPT
iptables -A FORWARD -m state --state RELATED,ESTABLISHED -j ACCEPT
iptables-save > /etc/sysconfig/iptables
systemctl enable --now iptables
```

```bash
sed -i 's/ospfd=no/ospfd=yes/' /etc/frr/daemons
sed -i 's/zebra=no/zebra=yes/' /etc/frr/daemons
systemctl enable --now frr
systemctl restart frr
```

```bash
vtysh -c "conf t" \
 -c "router ospf" \
 -c "ospf router-id 3.3.3.3" \
 -c "network 172.16.10.0/30 area 0" \
 -c "network 172.16.20.0/28 area 0" \
 -c "passive-interface default" \
 -c "no passive-interface ens1" \
 -c "exit" \
 -c "exit" \
 -c "wr"
```

```bash
sed -i 's/nameserver 77.88.8.7/nameserver 192.168.100.2/' /etc/net/ifaces/ens1/resolv.conf
systemctl restart network
```
# BR-SRV

```bash
hostnamectl set-hostname br-srv.au-team.irpo; exec bash
```

```bash
timedatectl set-timezone Asia/Yekaterinburg
```

```bash
mkdir -p /etc/net/ifaces/ens5
```

```bash
cat > /etc/NetworkManager/conf.d/unmanaged.conf << EOF
[keyfile]
unmanaged-devices=interface-name:ens5
EOF
```

```bash
cat > /etc/net/ifaces/ens5/options << EOF
BOOTPROTO=static
TYPE=eth
DISABLED=no
CONFIG_IPV4=yes
NM_CONTROLLED=no
EOF
```

```bash
echo "172.16.20.2/28" > /etc/net/ifaces/ens5/ipv4address
echo "default via 172.16.20.1" > /etc/net/ifaces/ens5/ipv4route
echo "nameserver 77.88.8.7" > /etc/net/ifaces/ens5/resolv.conf
```

```bash
systemctl restart network
reboot
```

```bash
useradd sshuser -u 2027 -U -m -s /bin/bash
echo "sshuser:P@ssw0rd" | chpasswd
usermod -a -G wheel sshuser
echo "sshuser ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/sshuser
chmod 440 /etc/sudoers.d/sshuser
```

```bash
apt-get update && apt-get install -y openssh-server tzdata nano
```

```bash
cat > /etc/openssh/sshd_config << EOF
Port 2027
MaxAuthTries 2
Banner /etc/openssh/sshd_banner
AllowUsers sshuser
EOF
```

```bash
echo "Authorized access only" > /etc/openssh/sshd_banner
systemctl enable --now sshd
systemctl restart sshd
```

```bash
sed -i 's/nameserver 77.88.8.7/nameserver 192.168.100.2/' /etc/net/ifaces/ens5/resolv.conf
systemctl restart network
```
