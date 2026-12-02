#  
Avant il faut installe le export node : 

sudo apt update
sudo apt install prometheus-node-exporter

configuration : 
configurez l’écoute sur l’adresse WireGuard

sudoedit /etc/default/prometheus-node-exporter

ajouter pour exporter : 
ARGS="--web.listen-address=10.8.0.1:9100"

sudo systemctl enable prometheus-node-exporter
sudo systemctl restart prometheus-node-exporter
sudo ss -lntp 'sport = :9100'


Ajouter une nouvelle regle pour autorise le port 9100 sur la VPS

sudo ufw allow in on wg0 from 10.8.0.2 to 10.8.0.1 port 9100 proto tcp

test d'export : 

curl -fsS --max-time 5 -o /dev/null -w 'HTTP %{http_code}\n' http://10.8.0.1:9100/metrics


# ajoute au serveur prometheuse: 

- job_name: wireguard-vps
  scrape_interval: 15s
  static_configs:
    - targets: ['10.8.0.1:9100']

