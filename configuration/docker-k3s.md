<h1 align="center">
    🛠️ Installation et configuration : Docker & K3D
</h1>

## `> ./docker-installation.sh`

- **Installation de Docker sur Arch Linux**
```bash
sudo pacman -Syu docker
```
- **Activation et démarrage automatique du service Docker**
```bash
sudo systemctl enable --now docker
```
- **Ajout de l'utilisateur au groupe Docker pour exécuter les commandes sans sudo**
```bash
sudo usermod -aG docker $USER
```
> **Remarque :** Après avoir ajouté l'utilisateur au groupe Docker, il est nécessaire de se déconnecter et de se reconnecter pour que les changements prennent effet.
- **Vérification de l'installation de Docker**
```bash
groups $USER            # pour s'assurer que l'utilisateur est bien dans le groupe docker
docker --version
docker run hello-world
```
- **Installation de docker-compose**
```bash
sudo pacman -Syu docker-compose
```
- **Vérification de l'installation de docker-compose**
```bash
docker-compose --version
```

## `> ./k3d-installation.sh`

> **Pourquoi k3d et pas k3s :** k3d empaquette k3s dans des containers Docker au lieu de l'installer comme service systemd sur l'hôte. Sur un laptop qui s'éteint dès qu'il n'est plus utilisé, un cluster qu'on monte à la demande et qu'on détruit ensuite est plus cohérent qu'un service qui tourne en continu. Ce choix démontre aussi une maîtrise combinée de Docker et Kubernetes dans le même workflow, ce qui correspond mieux à l'objectif de ce portfolio qu'une installation bare metal masquant Docker.

- **Installation de k3d sur Arch Linux (AUR, absent des dépôts officiels)**
```bash
yay -S k3d-bin
```
- **Installation de kubectl (dépôts officiels)**
```bash
sudo pacman -Syu kubectl
```
- **Vérification de l'installation de k3d**
```bash
k3d version
```
- **Création d'un cluster k3d**
```bash
k3d cluster create lab-cluster
```
> **Remarque :** Cette commande télécharge (si nécessaire) l'image k3s conteneurisée, crée un réseau Docker dédié, démarre un container faisant office de nœud serveur (control-plane) et un container faisant office de load balancer, puis fusionne automatiquement le kubeconfig généré dans `~/.kube/config` et bascule le contexte courant dessus.
- **Vérification de l'installation et du bon fonctionnement du cluster**
```bash
kubectl config current-context
kubectl get nodes
```
> **Résultat attendu :** le contexte courant doit être `k3d-lab-cluster`, et le nœud doit apparaître avec le statut `Ready`.
- **Arrêt du cluster quand il n'est pas utilisé, pour ne consommer aucune ressource**
```bash
k3d cluster stop lab-cluster
```
> **Remarque :** contrairement à k3s en service systemd, il n'y a rien à désactiver au boot : un cluster stoppé ne redémarre pas tout seul. Redémarrage manuel ponctuel à la demande, au moment des labs concernés :
```bash
k3d cluster start lab-cluster
```
- **Suppression complète du cluster (containers, réseau Docker dédié, volumes)**
```bash
k3d cluster delete lab-cluster
```

### ⚠️ Sécurité : kubeconfig

Le fichier `~/.kube/config` généré et fusionné automatiquement par k3d contient un certificat client et une **clé privée** (`client-key-data`), encodés en Base64, pas chiffrés. N'importe qui en possession de ce fichier peut le décoder instantanément et s'authentifier auprès du cluster comme s'il était l'utilisateur légitime.

**Ne jamais coller le contenu de ce fichier en clair** : dans une conversation, un ticket, une issue GitHub, un README, ou tout autre support versionné ou partagé, même dans le cadre d'un lab local non exposé. C'est un réflexe à construire dès l'apprentissage, avant de manipuler un cluster réel où l'exposition aurait un impact concret. Sur ce lab précis (serveur exposé uniquement sur `127.0.0.1` via le port publié par le container load balancer, cluster local non exposé au réseau), le risque immédiat est nul, mais l'habitude prise maintenant est celle qui compte en production.

Si un extrait doit être partagé pour du debug, ne montrer que la structure (présence ou non de `clusters:`, `contexts:`, `current-context:`) en supprimant ou masquant tout champ se terminant par `-data`.

## `> ./docker-k3d-cohabitation.sh`

> **Ce qui change par rapport à k3s :** avec k3s installé en bare metal, la question était de vérifier que le bridge `docker0` (Docker) et le bridge `cni0` (Flannel/k3s) ne se chevauchent pas sur l'hôte. Avec k3d, cette question n'existe plus : il n'y a pas de second bridge sur l'hôte, parce que le nœud k3s tourne entièrement à l'intérieur d'un container Docker, sur son propre réseau Docker dédié. Flannel s'exécute dans le namespace réseau de ce container et n'est jamais visible via `ip addr show` sur l'hôte. La vraie question de cohabitation ici n'est pas un conflit d'adressage, c'est : est-ce que le réseau Docker dédié au cluster k3d coexiste sans problème avec les autres containers Docker "classiques" du poste.

- **Lister les réseaux Docker, dont celui créé automatiquement par k3d**
```bash
docker network ls
```
> **Résultat attendu :** un réseau nommé `k3d-lab-cluster` (ou équivalent selon le nom donné au cluster) apparaît aux côtés du réseau `bridge` par défaut utilisé par les containers Docker classiques.

- **Inspecter le réseau dédié au cluster et repérer sa plage d'adresses**
```bash
docker network inspect k3d-lab-cluster
```
> **Vérification :** la plage d'adresses (`Subnet`) attribuée à `k3d-lab-cluster` ne doit pas chevaucher celle du réseau `bridge` par défaut (visible via `docker network inspect bridge`). Docker gère normalement cette allocation automatiquement et évite les conflits, cette vérification sert à s'en assurer explicitement plutôt qu'à le supposer.

- **Lister les containers Docker actifs, dont ceux formant le cluster k3d**
```bash
docker ps
```
> **Résultat attendu :** au moins deux containers liés au cluster apparaissent (le nœud serveur `k3d-lab-cluster-server-0` et le load balancer `k3d-lab-cluster-serverlb`), aux côtés de tout autre container Docker lancé indépendamment.

- **Test fonctionnel réel : un container Docker classique et un pod k3d doivent tous deux avoir accès réseau sortant, en parallèle**
```bash
docker run --rm alpine ping -c 3 8.8.8.8

kubectl run test-pod --image=alpine --restart=Never -- ping -c 3 8.8.8.8
kubectl logs test-pod
kubectl delete pod test-pod
```
> **Résultat attendu :** les deux commandes `ping` doivent réussir (3 paquets transmis et reçus dans les logs), confirmant que le container Docker classique et le pod exécuté dans le cluster k3d (lui-même un process dans le container du nœud) disposent chacun d'un accès réseau sortant fonctionnel, sans interférence entre les deux réseaux Docker impliqués.

- **Nettoyage : arrêter le cluster après le test, pour ne rien laisser tourner inutilement**
```bash
k3d cluster stop lab-cluster
docker ps
```
> **Remarque :** contrairement à k3s où un `systemctl stop` pouvait laisser des process `containerd-shim` orphelins, arrêter un cluster k3d arrête directement les containers concernés. `docker ps` après coup permet de confirmer qu'il ne reste aucun container `k3d-lab-cluster-*` actif.

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a2e,100:0d0d0d&fontColor=FF003C&fontSize=50&height=100&width=900&text=%5BEOF%5D&section=footer"/>
</p>

---

<p align="center">  
    <i>➡️ Back to :<a href="/install-log.md"> Journal d'installation</a></i>
</p>

<p align="center">  
    <i>➡️ Back to :<a href="/README.md"> README</a></i>
</p>