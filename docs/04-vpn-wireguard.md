# WireGuard sécurisé entre deux serveurs

Date : 2026-12-02 · Cas d'usage : relier un serveur 1 (IP publique) et un serveur 2 (derrière NAT), par exemple pour que Prometheus récupère les métriques à travers le tunnel.

## 1. Objectif et architecture

Un tunnel WireGuard relie le serveur 1 et le serveur 2 : un seul port UDP est exposé, sur le serveur 1, et tout le trafic interne (métriques Prometheus, administration) circule dans le tunnel.

| Élément | Serveur 1 | Serveur 2 |
| --- | --- | --- |
| Rôle | Écoute les connexions | Initie la connexion |
| IP publique | `<IP_PUBLIQUE_1>` | Dynamique ou derrière NAT |
| IP dans le tunnel | `10.8.0.1/24` | `10.8.0.2/24` |
| Port | UDP 51820 ouvert | Aucun port entrant |
| Interface | `wg0` | `wg0` |

Le server 2 initie le tunnel : tu n'ouvres aucun port sur ta box, et `PersistentKeepalive` maintient la translation NAT. Adapte `10.8.0.0/24` et le port (`51820`) à ton réseau ; la plage du tunnel ne doit pas chevaucher ton LAN (par exemple `192.168.1.0/24`). Les valeurs entre `<...>` sont à remplacer.

## 2. Prérequis et installation

WireGuard est intégré au noyau Linux depuis la version 5.6 ; sur un système plus ancien il faut un module DKMS. Il suffit d'installer les outils en espace utilisateur sur **les deux serveurs**.

- Accès `root` ou `sudo` sur les deux machines, et un accès au terminal de secours avant de toucher au pare-feu.
- Heure synchronisée (NTP) : WireGuard rejette les handshakes dont l'horodatage est incohérent.
- Un port UDP libre sur le serveur 1 (`51820` par défaut).

```bash
# Debian / Ubuntu
sudo apt update && sudo apt install -y wireguard wireguard-tools

# Vérifications
uname -r                  # version du noyau (>= 5.6 conseillé)
wg --version
timedatectl status        # "System clock synchronized: yes"
```

Les noms de paquets varient selon la distribution (`dnf install wireguard-tools` sur Fedora/RHEL-like). Consulte la page d'installation officielle de WireGuard pour ta version.

## 3. Génération des clés

Chaque serveur génère sa propre paire de clés : **la clé privée ne quitte jamais sa machine**, seule la clé publique est échangée. Ajoute une clé prépartagée (PSK) pour une couche symétrique supplémentaire, utile contre une éventuelle attaque quantique future sur l'échange de clés.

```bash
# Sur CHAQUE serveur
umask 077
sudo mkdir -p /etc/wireguard && cd /etc/wireguard
wg genkey | tee privatekey | wg pubkey > publickey

# Sur UN SEUL serveur (puis copie la PSK par un canal sûr, ex. scp sur SSH)
wg genpsk > psk.key

sudo chmod 600 /etc/wireguard/privatekey /etc/wireguard/psk.key
sudo chown root:root /etc/wireguard/*
```

- Ne colle jamais une clé privée ou la PSK dans un chat, un ticket, un dépôt Git ou une capture d'écran.
- Ajoute `/etc/wireguard/` et `*.key` à ton `.gitignore` si tu versionnes tes configs ; versionne plutôt des modèles avec des `<PLACEHOLDERS>`.
- Transfère la clé **publique** par n'importe quel canal, mais vérifie son empreinte (les 44 caractères) des deux côtés.

## 4. Configuration des deux serveurs

Le principe de sécurité central : `AllowedIPs` ne liste que l'IP du pair (`/32`), ce qui limite ce que chaque côté peut envoyer dans le tunnel. N'utilise jamais `0.0.0.0/0` sauf si tu veux volontairement faire passer tout le trafic par le tunnel.

**Serveur 1** : `/etc/wireguard/wg0.conf`

```ini
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = <CLE_PRIVEE_1>        # contenu de /etc/wireguard/privatekey

[Peer]                               # serveur 2
PublicKey = <CLE_PUBLIQUE_2>
PresharedKey = <PSK>                 # contenu de psk.key
AllowedIPs = 10.8.0.2/32             # seulement ce pair, rien d'autre
```

**Serveur 2** : `/etc/wireguard/wg0.conf`

```ini
[Interface]
Address = 10.8.0.2/24
PrivateKey = <CLE_PRIVEE_2>

[Peer]                               # serveur 1
PublicKey = <CLE_PUBLIQUE_1>
PresharedKey = <PSK>
Endpoint = <IP_PUBLIQUE_1>:51820
AllowedIPs = 10.8.0.1/32             # n'envoyer dans le tunnel que le trafic vers serveur 1
PersistentKeepalive = 25             # maintient le NAT ouvert (serveur 1 uniquement)
```

```bash
# Sur les deux serveurs : le fichier contient des secrets
sudo chmod 600 /etc/wireguard/wg0.conf
```

- Pas de `DNS =` ni de `PostUp` inutiles : moins de commandes exécutées en root à chaque démarrage.
- `PersistentKeepalive` n'est nécessaire que côté serveur 2 (derrière NAT), pas côté du serveur 1.

## 5. Pare-feu et durcissement

WireGuard ne répond pas aux paquets non authentifiés, donc le port UDP est discret ; le pare-feu sert surtout à s'assurer que les services internes ne sont joignables que par le tunnel.

**Serveur 1** (ufw ; à faire depuis une session SSH ouverte, avec la console du serveur 1 en secours)

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp                  # SSH : à restreindre (voir plus bas)
sudo ufw allow 51820/udp               # WireGuard
# Service réservé au tunnel, exemple node_exporter :
sudo ufw allow in on wg0 to any port 9100 proto tcp
sudo ufw enable
sudo ufw status verbose
```

**Serveur 2** : aucun port entrant pour WireGuard ; garde `default deny incoming` et autorise le LAN ou le tunnel selon tes services.

| Mesure | Pourquoi |
| --- | --- |
| Lier les services à l'IP du tunnel (`10.8.0.1`, pas `0.0.0.0`) | Un service n'écoute que dans le tunnel, même si le pare-feu est mal réglé |
| Ne pas activer `net.ipv4.ip_forward` | Le serveur ne fait que se joindre lui-même ; pas de routage vers d'autres réseaux |
| `AllowedIPs` en `/32` | Chaque pair ne peut usurper que sa propre adresse |
| Docker : publier les ports sur `10.8.0.1:9100:9100` | Les ports publiés par Docker contournent ufw |
| Pare-feu réseau serveur 1 (si activé) | Il doit aussi autoriser UDP 51820 ; sinon le handshake échoue |
| SSH : une fois le tunnel validé, écouter sur `10.8.0.1` ou n'autoriser que `10.8.0.2` | Retire l'administration de l'Internet public |

Attention : ne ferme le SSH public qu'après avoir vérifié que tu te connectes par le tunnel, sinon tu perds l'accès à distance.

## 6. Démarrage, vérification et tests

Le tunnel est valide quand le handshake date de moins de deux minutes et que le ping passe dans les deux sens.

```bash
# Démarrer et activer au boot (sur les deux serveurs)
sudo systemctl enable --now wg-quick@wg0

# État du tunnel
sudo wg show

# Connectivité (depuis le serveur 2, puis depuis serveur 1)
ping -c 3 10.8.0.1
ping -c 3 10.8.0.2
```

Dans `wg show`, cherche `latest handshake: ... seconds ago` et des compteurs `transfer` non nuls. Si le champ `latest handshake` est absent, voir la section Dépannage.

**Tests de sécurité** (depuis une machine tierce, jamais sur un système qui n'est pas le tien)

```bash
# Le service interne ne doit PAS être joignable depuis Internet
nmap -Pn -p 9100,22 <IP_PUBLIQUE_1>

# Le port WireGuard (UDP) ne répond pas aux sondes : résultat "open|filtered" attendu
sudo nmap -Pn -sU -p 51820 <IP_PUBLIQUE_2>
```

### Critères de validation

- [ ] `wg show` affiche un handshake récent sur les deux serveurs
- [ ] Ping réussi entre `10.8.0.1` et `10.8.0.2`
- [ ] Le port 9100 (ou tout service interne) n'est pas accessible depuis l'extérieur
- [ ] `systemctl is-enabled wg-quick@wg0` renvoie `enabled`
- [ ] Les fichiers de clés et `wg0.conf` sont en `600`, propriétaire `root`
- [ ] Le tunnel remonte après un redémarrage des deux serveurs

## 7. Dépannage

La cause la plus fréquente d'un tunnel muet est un port UDP bloqué ou une clé mal copiée.

| Symptôme | Cause probable | Vérification / correction |
| --- | --- | --- |
| Pas de `latest handshake` | Port UDP 51820 bloqué (ufw, pare-feu le serveur 1) | `sudo ufw status` ; vérifier le pare-feu réseau serveur 1 ; `sudo tcpdump -ni any udp port 51820` sur le serveur 1 pendant que le serveur 2 se connecte |
| Pas de handshake, port ouvert | Clé publique ou PSK mal copiée, ou inversée | Comparer `cat publickey` d'un côté avec `PublicKey` de l'autre ; la PSK doit être identique des deux côtés |
| Handshake OK mais ping KO | `AllowedIPs` incorrect ou pare-feu sur `wg0` | Vérifier les `/32` et `ufw allow in on wg0` |
| Tunnel qui tombe après quelques minutes | NAT qui expire | Garder `PersistentKeepalive = 25` côté du serveur 2 |
| Gros transferts qui bloquent | MTU trop élevée | Ajouter `MTU = 1380` dans `[Interface]` puis redémarrer le tunnel |
| Handshake refusé | Horloge désynchronisée | `timedatectl` ; activer NTP |
| IP serveur 1 changée ou DNS | `Endpoint` obsolète | Mettre à jour `Endpoint` côté  du serveur 2 |

```bash
sudo journalctl -u wg-quick@wg0 -n 50      # logs du service
sudo wg show wg0 latest-handshakes          # horodatage par pair
sudo systemctl restart wg-quick@wg0
```

## 8. Maintenance

WireGuard n'a pas de rotation automatique des clés : c'est à toi de la planifier, par exemple une fois par an ou après tout soupçon de fuite.

**Rotation des clés**

1. Génère une nouvelle paire (et une nouvelle PSK) sur le serveur concerné.
2. Mets à jour `PrivateKey` localement et `PublicKey` / `PresharedKey` chez le pair.
3. `sudo systemctl restart wg-quick@wg0` des deux côtés, puis vérifie le handshake.
4. Supprime l'ancienne clé et toute copie.

**Ajouter un pair** : nouvelle IP `/32` (ex. `10.8.0.3`), un bloc `[Peer]` sur le serveur 1, et une paire de clés propre au nouveau pair. Ne réutilise jamais la même clé privée sur deux machines.

**Perte ou vol d'un serveur** : retire immédiatement son bloc `[Peer]` de l'autre côté et fais pivoter la PSK.

**Mises à jour** : `sudo apt update && sudo apt upgrade` régulièrement (noyau et `wireguard-tools`) ; redémarre si le noyau change.

**Sauvegarde** : sauvegarde `/etc/wireguard/` chiffré (hors dépôt Git public), et note la procédure de restauration.

**Surveillance** : alerte si `latest handshake` dépasse quelques minutes, ou si la cible Prometheus passe en `up == 0` ; un tunnel coupé produit un silence, pas une erreur visible.

## 9. Checklist de sécurité et limites

- [ ] Clés privées générées sur chaque serveur, jamais transmises
- [ ] PSK en place et identique des deux côtés
- [ ] `wg0.conf`, `privatekey`, `psk.key` en `600`, propriétaire `root`
- [ ] `AllowedIPs` en `/32` uniquement
- [ ] Un seul port ouvert sur le serveur 1 : UDP 51820 (plus SSH tant qu'il n'est pas migré)
- [ ] Services internes liés à `10.8.0.x`, test `nmap` extérieur négatif
- [ ] IP forwarding désactivé
- [ ] Aucune clé dans Git, chat ou capture d'écran
- [ ] Rotation des clés planifiée et sauvegarde chiffrée
- [ ] Alerte sur handshake absent

**Limites.** WireGuard protège le transport entre les deux machines, pas les machines elles-mêmes : un serveur compromis reste un pair de confiance. Les commandes et configurations de ce document sont issues de la connaissance générale de WireGuard et n'ont pas été exécutées ici ; teste-les d'abord sur des machines de laboratoire et compare avec la documentation officielle (wireguard.com) pour ta distribution.

### Sources

- [WireGuard : site officiel et Quick Start](https://www.wireguard.com/quickstart/) (référence, non rouverte pour ce document)