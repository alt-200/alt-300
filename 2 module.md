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














## Задание 9: Удобным способом установите приложение Яндекс Браузер на HQ-CLI.

```bash
apt-get update && apt-get install yandex-browser -y
```
