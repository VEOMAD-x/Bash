sudo nano /etc/sysctl.conf

net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1

sudo sysctl -p

sudo nano /etc/tor/torrc

VirtualAddrNetworkIPv4 10.192.0.0/10
AutomapHostsOnResolve 1
TransPort 9040 IsolateClientAddr IsolateClientProtocol IsolateDestAddr IsolateDestPort
DNSPort 5353

sudo systemctl restart tor

sudo nano /usr/local/bin/tor-lock.sh

#!/bin/bash
TOR_UID=$(id -u debian-tor)
TRANS_PORT="9040"
DNS_PORT="5353"

# مسح القواعد القديمة
iptables -F
iptables -t nat -F

# السماح بالاتصال المحلي (Loopback)
iptables -A INPUT -i lo -j ACCEPT
iptables -A OUTPUT -o lo -j ACCEPT

# السماح لحركة مرور خدمة Tor نفسها بالخروج للإنترنت
iptables -t nat -A OUTPUT -m owner --uid-owner $TOR_UID -j RETURN
iptables -A OUTPUT -m owner --uid-owner $TOR_UID -j ACCEPT

# توجيه جميع طلبات DNS إلى منفذ Tor DNS
iptables -t nat -A OUTPUT -p udp --dport 53 -j REDIRECT --to-ports $DNS_PORT
iptables -t nat -A OUTPUT -p tcp --dport 53 -j REDIRECT --to-ports $DNS_PORT

# توجيه جميع اتصالات TCP الصادرة إلى منفذ Tor الشفاف
iptables -t nat -A OUTPUT -p tcp --syn -j REDIRECT --to-ports $TRANS_PORT

# السماح للاتصالات القائمة بالاستمرار
iptables -A OUTPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Kill Switch: حظر وإسقاط أي اتصال آخر (بما في ذلك UDP و ICMP) لمنع التسرب
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT DROP

echo "[+] تم تفعيل التوجيه الشامل و Kill Switch بنجاح."


sudo chmod +x /usr/local/bin/tor-lock.sh

sudo nano /usr/local/bin/tor-unlock.sh

#!/bin/bash
iptables -F
iptables -t nat -F
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT
echo "[-] تم إيقاف التوجيه وإعادة الاتصال المباشر."

sudo chmod +x /usr/local/bin/tor-unlock.sh

sudo update-alternatives --set iptables /usr/sbin/iptables-nft
sudo update-alternatives --set ip6tables /usr/sbin/ip6tables-nft
