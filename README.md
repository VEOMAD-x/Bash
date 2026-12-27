echo "nameserver 127.0.0.1" | sudo tee /etc/resolv.conf
sudo systemctl restart tor
sudo /usr/local/bin/tor-lock.sh
