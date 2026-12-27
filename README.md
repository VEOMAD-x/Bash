# Bash
nano ~/tor-killswitch-down.sh

#!/bin/bash
iptables -F
iptables -t nat -F
iptables -X

ip6tables -F
ip6tables -P OUTPUT ACCEPT
ip6tables -P INPUT ACCEPT
ip6tables -P FORWARD ACCEPT

sysctl -w net.ipv6.conf.all.disable_ipv6=0

cp /etc/resolv.conf.bak /etc/resolv.conf 2>/dev/null || echo "nameserver 1.1.1.1" > /etc/resolv.conf

echo "تم الإرجاع"

chmod +x ~/tor-killswitch-down.sh

ls -la ~/tor-killswitch-*.sh
