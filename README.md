# Lab Kubernetes : application fleetman + monitoring Prometheus / Grafana

Projet réalisé sur deux machines virtuelles VMware : un cluster Kubernetes (kubeadm) qui héberge une application web (fleetman) et une pile de monitoring (Prometheus, Grafana, node-exporter), avec le Dashboard Kubernetes.

**Auteur :** Chadha Fadhli, iTeam University, spécialité Cybersécurité

## 1. Architecture

| Machine | Rôle | IP | Système |
|---|---|---|---|
| `master-node` | control-plane (API server, etcd, scheduler, controller-manager) | 192.168.234.10 | Ubuntu 24.04 |
| `ubuntu` | worker : exécute les applications | 192.168.234.11 | Ubuntu 20.04 |

- Kubernetes **v1.30.14** installé avec **kubeadm**, runtime **containerd**
- Réseau des pods : **Flannel** (10.244.0.0/16)
- Monitoring installé avec **Helm** (chart `kube-prometheus-stack`)

## 2. Ce qui a été réalisé

- Création d'un cluster Kubernetes à 2 nœuds (1 master, 1 worker)
- Déploiement de l'application **fleetman** : `webapp` (2 replicas), `mongodb`, `queue`
- Installation de **Prometheus** et **Grafana** avec Helm
- Création d'un **dashboard Grafana personnalisé** de 8 cartes (CPU, RAM, disque, nœuds, pods), via l'API REST de Grafana
- Installation du **Dashboard Kubernetes** avec un compte administrateur et un jeton

## 3. Chaîne de monitoring

```
VM worker --> node-exporter --> Prometheus --> Grafana --> navigateur
              (MESURE)         (COLLECTE      (AFFICHE)
                                + CALCULE)
```

- **node-exporter** mesure le CPU, la RAM et le disque de chaque nœud (un pod par nœud, déployé par Helm)
- **kube-state-metrics** compte les objets Kubernetes (nœuds, pods)
- **Prometheus** interroge ces sources toutes les 30 secondes (scraping), stocke les valeurs et calcule les pourcentages avec PromQL
- **Grafana** interroge Prometheus et affiche les résultats

Exemples de requêtes PromQL du dashboard :

| Carte | Requête |
|---|---|
| RAM (%) | `100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)` |
| CPU (%) | `100 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100` |
| Pods Running | `sum(kube_pod_status_phase{phase="Running"})` |

## 4. Structure du dépôt

```
manifests/fleetman/   YAML de l'application (Deployment, Services, volume, pods)
manifests/            compte admin du Dashboard Kubernetes
monitoring/           config Helm, script d'installation, dashboard Grafana (JSON)
evidence/             sorties de commandes kubectl et helm
screenshots/          captures d'écran
```

## 5. Reproduire le projet

```bash
# Master : initialiser le cluster
sudo kubeadm init --apiserver-advertise-address=192.168.234.10 \
  --pod-network-cidr=10.244.0.0/16 --kubernetes-version=v1.30.14
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml

# Worker : rejoindre le cluster (commande affichée par kubeadm init)
sudo kubeadm join 192.168.234.10:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>

# Master : monitoring (adapter le mot de passe dans le script)
bash monitoring/install.sh

# Master : application fleetman
kubectl apply -f manifests/fleetman/

# Master : Dashboard Kubernetes
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml
kubectl apply -f manifests/dashboard-admin-user.yaml
kubectl -n kubernetes-dashboard create token admin-user --duration=24h
```

Interfaces (NodePort, via l'adresse du worker) : Grafana `:30300`, Prometheus `:30900`, Dashboard Kubernetes `https://...:30443`, fleetman `:30080`.

## 6. Captures d'écran

| Capture | Description |
|---|---|
| ![nodes](screenshots/01-kubectl-get-nodes.png) | Les 2 nœuds `Ready` |
| ![pods](screenshots/02-kubectl-get-pods-all.png) | Tous les pods du cluster |
| ![k8s pods](screenshots/03-k8s-dashboard-pods.png) | Dashboard Kubernetes : pods |
| ![k8s services](screenshots/04-k8s-dashboard-services.png) | Dashboard Kubernetes : services |
| ![targets](screenshots/05-prometheus-targets.png) | Prometheus : cibles collectées |
| ![vue](screenshots/06-grafana-vue-ensemble.png) | Grafana : dashboard personnalisé |
| ![node exporter](screenshots/07-grafana-node-exporter.png) | Grafana : Node Exporter / Nodes |
| ![liste](screenshots/08-grafana-liste-dashboards.png) | Grafana : dashboards installés par Helm |

## 7. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| API server inaccessible (`connection refused`) | base **etcd corrompue** après un arrêt brutal de la VM | cluster recréé avec `kubeadm reset` puis `kubeadm init`, manifests redéployés |
| Prometheus ne joignait pas le worker (`context deadline exceeded`) | le pare-feu `ufw` du worker bloquait les ports du kubelet et de node-exporter | règle ufw autorisant le réseau du cluster (192.168.234.0/24 et 10.244.0.0/16) |
| Pods expulsés (`Evicted`), Grafana qui disparaît | **DiskPressure** : disque du worker trop petit (19 Go) | disque agrandi à 35 Go (VMware + `growpart` + `resize2fs`) |
| Flannel en `CrashLoopBackOff` après un redémarrage | Flannel démarre avant kube-proxy | relance de kube-proxy puis de Flannel dans cet ordre |

## 8. Limites connues

- Le disque du master dépasse 85 %, donc Kubernetes expulse son node-exporter : les cartes CPU, RAM et disque ne décrivent que le worker.
- Grafana ne conserve pas ses données après le redémarrage de son pod : le dashboard personnalisé est sauvegardé dans `monitoring/dashboard-vue-cluster.json` et se recrée avec l'API de Grafana.
