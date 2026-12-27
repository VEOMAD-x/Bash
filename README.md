printf '#!/bin/bash\nTOR_UID=$(id -u debian-tor)\nTRANS_PORT="9040"\nDNS_PORT="9053"\niptables -F\niptables -X\niptables -t nat -F\niptables -t nat -X\niptables -P INPUT DROP\niptables -P FORWARD DROP\niptables -P OUTPUT DROP\niptables -A INPUT -i lo -j ACCEPT\niptables -A OUTPUT -o lo -j ACCEPT\niptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT\niptables -A OUTPUT -m state --state ESTABLISHED,RELATED -j ACCEPT\niptables -t nat -A OUTPUT -m owner --uid-owner $TOR_UID -j RETURN\niptables -A OUTPUT -m owner --uid-owner $TOR_UID -j ACCEPT\niptables -t nat -A OUTPUT -p udp --dport 53 -j REDIRECT --to-ports $DNS_PORT\niptables -t nat -A OUTPUT -p tcp --dport 53 -j REDIRECT --to-ports $DNS_PORT\niptables -t nat -A OUTPUT -p tcp -j REDIRECT --to-ports $TRANS_PORT\necho "[+] Done"\n' | sudo tee /usr/local/bin/tor-lock.sh > /dev/null && sudo chmod +x /usr/local/bin/tor-lock.sh


sudo /usr/local/bin/tor-lock.sh

curl ifconfig.me
