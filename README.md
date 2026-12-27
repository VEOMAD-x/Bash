sudo sed -i '/VirtualAddrNetworkIPv4/d; /AutomapHostsOnResolve/d; /TransPort/d; /DNSPort/d' /etc/tor/torrc

printf "\nVirtualAddrNetworkIPv4 10.192.0.0/10\nAutomapHostsOnResolve 1\nTransPort 127.0.0.1:9040 IsolateClientAddr IsolateClientProtocol IsolateDestAddr IsolateDestPort\nDNSPort 127.0.0.1:9053\n" | sudo tee -a /etc/tor/torrc

sudo tor --verify-config

sudo systemctl restart tor

sudo ss -tlunp | grep tor

sudo /usr/local/bin/tor-lock.sh

curl https://torproject.org
