<h1 align="center">
    🛠️ Journal d'installation et de configuration
</h1>

## `> ./endeavouros-installation.sh`
ISO récupérée depuis [`endeavouros.com/latest-release`](https://endeavouros.com/latest-release/).

**Environnement de bureau** : KDE Plasma, retenu pour sa légèreté et son niveau de personnalisation. Le reste du guide reste applicable avec un autre DE supporté par EndeavourOS, seule cette étape en dépend.

**Choix faits pendant l'installation :**
- Mise à jour des miroirs via `reflector-simple` dès le menu d'installation, avant même de lancer l'installeur, cohérent avec la démarche appliquée ensuite en post-install (`mirrors-installation.sh`).
- Installeur en mode `Online`, pour disposer du choix complet des environnements de bureau.
- Partitionnement : `Effacer le disque`, système de fichiers racine en **Btrfs** (prérequis pour `snapshots-installation.sh`, voir ce chapitre), swap dimensionné à un minimum de 6 Go sans hibernation, identique sur VM et PC.
- Chargeur de démarrage : GRUB.
- Mots de passe root et utilisateur volontairement distincts, le mot de passe utilisateur sert de base à `sudo` (voir `Décisions d'architecture` dans le README).
- Aucune sélection de paquets additionnels à l'installation, le reste de la stack est géré explicitement chapitre par chapitre dans ce guide, pas au moment de l'installeur.

**Remarque :**
- Pour la machine virtuelle, une fois l'installation terminée : extinction de la VM, retrait de l'ISO, snapshot VirtualBox de l'état post-install avant de poursuivre.
- Pour le poste physique, une fois l'installation terminée : redémarrage, retrait de la clé USB d'installation, puis passage à la configuration post-installation.
- Hostname : `wintoarch` en VM, `cypher-nyx` sur le poste physique.

Pour afficher le **Welcome EndeavourOS** : `eos-welcome --enable` (permanent) ou `eos-welcome --once` (ponctuel).

## `> ./terminal-installation.sh`
- Pour cette configuration, le terminal principal retenu est **Kitty**, pour sa légèreté et sa capacité de personnalisation avancée. Il est complété par le prompt **Starship** et l'outil d'affichage système **fastfetch**.
- Détail de l'installation et de la configuration : [terminal-config.md](configuration/terminal-config.md).

## `> ./navigator-installation.sh`
Firefox, **retenu comme navigateur principal** car il est :
- Open source de bout en bout, contrairement à Chromium et Google Chrome.
- Wireshark et tcpdump s'intègrent plus proprement avec Firefox pour l'analyse réseau.
- Dépôt officiels de Firefox sur Arch Linux.
- **Installation de Firefox** : 
```bash
sudo pacman -S firefox
```

## `> ./mirrors-installation.sh`
- Pourquoi les miroirs sont importants : sur une rolling release, un miroir en retard peut faire échouer les mises à jour.
- Pour cette configuration, les miroirs principaux retenus sont situés en France, Allemagne et Pays-Bas, zones réputées pour leur stabilité et leur proximité réseau.
- Utilisation de l'alias `UpdateMirrors` pour mettre à jour la liste des miroirs. A utiliser avant toute mise à jour complète du système (`FullUpdate`), pour éviter les erreurs de synchronisation avec des miroirs obsolètes.
- Détail de l'installation et de la configuration : [mirrors.md](/configuration/mirrors.md).

## `> ./zram-installation.sh`
- Pourquoi utiliser `zram` : repousse le seuil de déclenchement d'un `OOM-kill` (Out of Memory kill) en offrant un espace de swap compressé, plus rapide qu'un swap classique sur disque. Filet de sécurité supplémentaire, pas une garantie absolue si la pression mémoire dépasse aussi cette marge.
- Détail de l'installation et de la configuration : [zram.md](/configuration/zram.md).

## `> ./snapshots-installation.sh`
- Installation de Snapper, Timeshift, snap-pac, grub-btrfs et sa dépendance inotify-tools pour la gestion des snapshots Btrfs.
- Snapper : filet de sécurité principal, déclenché automatiquement par `snap-pac` à chaque transaction pacman (install, suppression, update).
- Timeshift : filet de sécurité secondaire, déclenché manuellement via l'alias `FullUpdate`.
- Détail de l'installation et de la configuration : [snapshots.md](/configuration/snapshots.md).

## `> ./maintenance.sh`
- Trois alias mis en place pour encadrer la maintenance active requise par une rolling release : `FullUpdate` (snapshot pré-update, vérification des annonces critiques Arch, mise à jour complète, contrôle DKMS en sortie), `CheckDKMS` (vérification manuelle et ponctuelle de l'état des modules DKMS), `Clean` (purge du cache et des dépendances orphelines).
- Détail de l'installation et de la configuration : [maintenance.md](/configuration/maintenance.md).

## `> ./ssh-installation.sh`
> **Remarque VM vs PC :** le test de connexion SSH depuis une autre machine du réseau nécessite que la VM soit en mode réseau **Bridged** plutôt que NAT, pour être joignable depuis l'extérieur. Sur poste physique, aucune configuration réseau spécifique n'est requise, la machine est déjà nativement sur le réseau local.

## `> ./firewall-installation.sh`
> **Remarque VM vs PC :** comme pour le test SSH, la vérification `ufw`/`nmap` depuis une autre machine du LAN suppose que la VM soit en mode **Bridged**. Sur poste physique, cette étape ne nécessite aucun ajustement réseau particulier.

## `> ./docker-k3s-installation.sh`

## `> ./vscode-installation.sh`

## `> ./virtualbox-installation.sh`

## `> ./nmap-installation.sh`

## `> ./wireshark-installation.sh`

## `> ./git-installation.sh`

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a2e,100:0d0d0d&fontColor=FF003C&fontSize=50&height=100&width=900&text=%5BEOF%5D&section=footer"/>
</p>

---

<p align="center">  
    <i>➡️ Back to :<a href="/README.md"> README</a></i>
</p>