sudo /usr/local/bin/tor-unlock.sh && sudo systemctl restart NetworkManager


sudo apt update && sudo apt install -y tor

sudo nano /etc/tor/torrc

VirtualAddrNetworkIPv4 10.192.0.0/10
AutomapHostsOnResolve 1
TransPort 127.0.0.1:9040 IsolateClientAddr IsolateClientProtocol IsolateDestAddr IsolateDestPort
DNSPort 127.0.0.1:9053

sudo sed -i 's/5353/9053/g' /usr/local/bin/tor-lock.sh

sudo systemctl restart tor && sleep 10

sudo ss -tlunp | grep tor

echo "nameserver 127.0.0.1" | sudo tee /etc/resolv.conf
sudo /usr/local/bin/tor-lock.sh

curl https://torproject.org

