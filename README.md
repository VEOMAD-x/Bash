cat << 'EOF' | sudo tee /usr/local/bin/tor-lock.sh
#!/bin/bash
TOR_UID=$(id -u debian-tor)
TRANS_PORT="9040"
DNS_PORT="9053"

iptables -F
iptables -X
iptables -t nat -F
iptables -t nat -X

iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT DROP

iptables -A INPUT -i lo -j ACCEPT
iptables -A OUTPUT -o lo -j ACCEPT

iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A OUTPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

iptables -t nat -A OUTPUT -m owner --uid-owner $TOR_UID -j RETURN
iptables -A OUTPUT -m owner --uid-owner $TOR_UID -j ACCEPT

iptables -t nat -A OUTPUT -p udp --dport 53 -j REDIRECT --to-ports $DNS_PORT
iptables -t nat -A OUTPUT -p tcp --dport 53 -j REDIRECT --to-ports $DNS_PORT

iptables -t nat -A OUTPUT -p tcp -j REDIRECT --to-ports $TRANS_PORT

echo "[+] تم تفعيل التوجيه الصارم و Kill Switch بنجاح."
EOF
sudo chmod +x /usr/local/bin/tor-lock.sh

sudo /usr/local/bin/tor-lock.sh

curl ifconfig.me
