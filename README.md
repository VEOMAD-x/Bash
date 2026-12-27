echo "nameserver 1.1.1.1" | sudo tee /etc/resolv.conf

curl ifconfig.me

sudo journalctl -u tor@default -n 15 --no-pager

