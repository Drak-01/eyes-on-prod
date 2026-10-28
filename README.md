# Eyes on Prod — Centre de supervision d'infrastructure

Stack de supervision auto-hébergée, déployée avec Docker Compose, pour surveiller un serveur Linux, ses conteneurs Docker, une base PostgreSQL et la disponibilité HTTPS de sites web.

> Statut : **en cours de développement**. Les alertes sont évaluées mais aucune notification n'est encore envoyée (voir [Sécurité et limites connues](#sécurité-et-limites-connues)).

## Objectifs

- Superviser en continu les ressources d'un serveur (CPU, RAM, disque, réseau) et de ses conteneurs.
- Mesurer la santé d'une base PostgreSQL : connexions, transactions, verrous, cache.
- Vérifier la disponibilité des sites web et la validité de leurs certificats TLS, du point de vue d'un utilisateur.
- Détecter les incidents à l'aide de règles d'alerte Prometheus.

## Fonctionnalités

| Niveau | Outil | Ce qui est mesuré | Statut |
|---|---|---|---|
| Hôte | Node Exporter | CPU, RAM, disque, réseau, charge | ✅ |
| Conteneurs | cAdvisor | Ressources consommées par conteneur | ✅ |
| Base de données | postgres_exporter | Connexions, transactions, verrous, deadlocks, cache | ✅ |
| Disponibilité externe | Blackbox Exporter | Code HTTP, temps de réponse, expiration TLS | ✅ |
| Visualisation | Grafana | Tableaux de bord | ✅ |
| Alertes | Prometheus + Alertmanager | Site indisponible, certificat TLS < 14 jours | 🚧 règles actives, notifications non configurées |

## Architecture

```mermaid
flowchart LR
    U((Administrateur)) -- "HTTP :3008" --> G[Grafana]
    G -- PromQL --> P[Prometheus]
    P -- scrape --> NE[Node Exporter]
    P -- scrape --> CA[cAdvisor]
    P -- scrape --> PE[postgres_exporter]
    PE -- SQL --> DB[(PostgreSQL)]
    P -- /probe --> BB[Blackbox Exporter]
    BB -- HTTPS --> W((Sites web))
    P -- alertes --> AM[Alertmanager]
```

Prometheus interroge chaque exporteur toutes les 15 s (modèle *pull*) et conserve 30 jours de données. Seul Grafana est publié sur l'hôte ; les autres services ne sont joignables que sur le réseau Docker interne.

| Service | Image | Port interne |
|---|---|---|
| Prometheus | `prom/prometheus` (digest épinglé) | 9090 |
| Grafana | `grafana/grafana:13.2.4-ubuntu` | 3000 → publié sur 3008 |
| Alertmanager | `prom/alertmanager` | 9093 |
| Node Exporter | `prom/node-exporter` | 9100 |
| cAdvisor | `gcr.io/cadvisor/cadvisor` | 8080 |
| postgres_exporter | `quay.io/prometheuscommunity/postgres-exporter` | 9187 |
| Blackbox Exporter | `prom/blackbox-exporter` | 9115 |

## Arborescence

```
eyes-on-prod/
├── docker/                        # Contenu à déployer sur le serveur
│   ├── docker-compose.yml
│   ├── .env.example               # Modèle de variables (sans valeurs)
│   ├── prometheus/
│   │   ├── prometheus.yml
│   │   └── rules/blackbox.yml
│   ├── blackbox/blackbox.yml
│   └── alertmanager/alertmanager.yml
└── docs/                          # Documentation technique détaillée
```

## Prérequis

- Serveur Linux avec Docker Engine et le plugin Docker Compose v2.
- Pour la supervision PostgreSQL : un accès administrateur à l'instance PostgreSQL.

## Installation

```bash
git clone https://github.com/Drak-01/eyes-on-prod.git
cd eyes-on-prod/docker

cp .env.example .env
chmod 600 .env
# Renseigner les valeurs dans .env (voir ci-dessous)
```

### Variables d'environnement

| Variable | Utilisée par | Description |
|---|---|---|
| `GRAFANA_ADMIN_USER` | Grafana | Compte administrateur créé au premier démarrage |
| `GRAFANA_ADMIN_PASSWORD` | Grafana | Mot de passe de ce compte |
| `POSTGRES_MONITORING_URI` | postgres_exporter | Hôte, port et base : `<hote>:<port>/<base>?sslmode=disable` |
| `POSTGRES_MONITORING_USER` | postgres_exporter | Rôle SQL de supervision |
| `POSTGRES_MONITORING_PASSWORD` | postgres_exporter | Mot de passe du rôle SQL de supervision |

Le fichier `.env` ne doit jamais être versionné.

### Rôle PostgreSQL de supervision

Créer un rôle en lecture seule sur les statistiques (sans accès aux données métier) :

```sql
CREATE USER <role_monitoring> WITH PASSWORD '<secret>';
GRANT pg_monitor TO <role_monitoring>;
```

Renseigner ensuite `POSTGRES_MONITORING_URI` (hôte, port, base), `POSTGRES_MONITORING_USER` et `POSTGRES_MONITORING_PASSWORD` dans `.env`.

### Cibles à surveiller

- Sites sondés : liste `targets` du job `blackbox-https` dans `prometheus/prometheus.yml`.
- Instance PostgreSQL : job `postgres`.

## Utilisation

```bash
cd docker
docker compose up -d
docker compose ps
```

Grafana est accessible sur `http://<ip-serveur>:3008`. Ajouter la source de données Prometheus avec l'URL `http://prometheus:9090`, puis importer les dashboards communautaires (par exemple *Node Exporter Full*, ID `1860`).

Si PostgreSQL tourne dans un autre projet Compose, connecter l'exporteur au réseau de l'application :

```bash
docker network connect <reseau-application> postgres-exporter-hakilox
```

## Validation

Commandes de contrôle des configurations :

```bash
docker compose config --quiet
docker compose run --rm --entrypoint promtool prometheus \
  check config /etc/prometheus/prometheus.yml
docker compose run --rm --entrypoint blackbox_exporter blackbox-exporter \
  --config.file=/config/blackbox.yml --config.check
```

Vérifications de fonctionnement :

```bash
# Santé de Prometheus
docker compose exec prometheus wget -qO- http://localhost:9090/-/healthy

# Sonde HTTPS manuelle
docker compose exec prometheus wget -qO- \
  'http://blackbox-exporter:9115/probe?module=http_2xx&target=https://exemple.com/' \
  | grep ^probe_success
```

Le projet ne comporte pas de tests automatisés.

## Captures

| Hôte (Node Exporter Full) | PostgreSQL | Sondes HTTPS (Blackbox) |
|---|---|---|
| ![Node Exporter](docs/assets/10.png) | ![PostgreSQL](docs/assets/11.png) | ![Blackbox](docs/assets/12.png) |

## Documentation

| # | Document | Contenu |
|---|---|---|
| 01 | [Architecture](docs/01-architecture.md) | Composants, flux, réseau, volumes |
| 02 | [Prometheus](docs/02-prometheus.md) | Configuration, validation, vérification |
| 03 | [Grafana](docs/03-grafana.md) | Source de données, dashboards, dépannage |
| 04 | [VPN WireGuard](docs/04-vpn-wireguard.md) | Supervision de serveurs distants (planifié) |
| 05 | [Alertes](docs/05-alertes.md) | Règles Prometheus et Alertmanager |
| 06 | [Sécurité](docs/06-securite.md) | Checklist de durcissement |
| 07 | [Surveillance des services](docs/07-docker.md) | Vue d'ensemble des exporteurs |
| 08 | [PostgreSQL](docs/08-database.md) | postgres_exporter, rôle `pg_monitor` |
| 09 | [Blackbox Exporter](docs/09-blackbox.md) | Sondes HTTPS, expiration TLS |

## Sécurité et limites connues

- Les règles d'alerte sont évaluées, mais Alertmanager n'a pas encore de récepteur : aucune notification n'est envoyée.
- Grafana est publié en HTTP, sur toutes les interfaces. À placer derrière un reverse proxy HTTPS, un VPN ou un tunnel avant toute exposition.
- Plusieurs images utilisent le tag `latest`. Les épingler pour des déploiements reproductibles.
- La connexion de l'exporteur PostgreSQL au réseau de l'application est manuelle ; elle est perdue si le conteneur est recréé.
- Le projet n'est pas présenté comme prêt pour la production.

## Pistes d'amélioration

- Notifications d'alerte (e-mail, Telegram, Slack) via Alertmanager.
- Supervision de serveurs distants à travers un tunnel WireGuard.
- Centralisation des logs avec Loki.
- Provisioning Grafana (sources de données et dashboards) sous forme de code.
- Règles d'alerte pour l'hôte et PostgreSQL.
