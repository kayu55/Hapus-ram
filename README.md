````
# 1. Delok jeneng service e
systemctl status badvpn* --no-pager | head -n 20
ps aux | grep badvpn | grep -v grep
````

````
# Restart, RAM langsung mudun soko 461MB dadi 20-30MB
systemctl restart badvpn
# Nek jeneng e bedo, coba salah siji iki:
systemctl restart badvpn-udpgw
systemctl restart udpgw
# Nek gak nganggo systemctl, mateni manual + uripno maneh:
pkill badvpn-udpgw; sleep 1
# Terus run maneh nganggo max-clients cilik
/usr/bin/badvpn-udpgw --listen-addr 127.0.0.1:7300 --max-clients 200 &
````

````
journalctl --vacuum-size=50M
systemctl restart systemd-journald
free -h
````

````
ps aux --sort=-%mem | head -n 5
free -h
````

````
# 1. Pateni sing nganggo & mau disik (ben gak dobel)
pkill badvpn-udpgw; sleep 1

# 2. Uripno 3-3 ne nganggo screen, max-clients 200
screen -dmS badvpn7100 badvpn-udpgw --listen-addr 127.0.0.1:7100 --max-clients 200
screen -dmS badvpn7200 badvpn-udpgw --listen-addr 127.0.0.1:7200 --max-clients 200
screen -dmS badvpn7300 badvpn-udpgw --listen-addr 127.0.0.1:7300 --max-clients 200

# 3. Cek wes urip kabeh opo ora
ps aux | grep badvpn | grep -v grep
free -h
````
### paksa del ussr ssh
````
pkill -9 -u qq; userdel -f -r qq; systemctl restart ssh; systemctl restart ws-epro 2>/dev/null
````
