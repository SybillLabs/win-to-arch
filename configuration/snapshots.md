<h1 align="center">
    🛠️ Installation et configuration : Snapshots (Snapper, Timeshift, Grub-Btrfs)
</h1>

## `> ./snapshots-installation.sh`

- **Prérequis : système de fichiers racine en Btrfs**, posé dès `endeavouros-installation.sh`. Sans Btrfs, aucun des outils ci-dessous ne fonctionne, ils reposent tous sur le copy-on-write natif de ce système de fichiers.

**Architecture retenue : deux systèmes de snapshots complémentaires, pas un seul.**
- **Snapper**, piloté automatiquement par `snap-pac` à chaque transaction pacman (install, suppression, update), rollback fin par paquet, accessible même si le système ne boote plus (via GRUB).
- **Timeshift**, piloté manuellement via l'alias `FullUpdate`, filet hebdomadaire plus large, consultable et restaurable une fois le système démarré.

- **Installation de Snapper, Timeshift, snap-pac, grub-btrfs et sa dépendance inotify-tools**
```bash
sudo pacman -S snapper timeshift snap-pac grub-btrfs inotify-tools
```
> **Rôle de chaque outil :**
> - `snapper` : gestion des snapshots automatiques, requis par `snap-pac`.
> - `snap-pac` : déclenche un snapshot Snapper avant et après chaque transaction `pacman`/`yay`.
> - `timeshift` : création et gestion manuelle de snapshots, restauration.
> - `grub-btrfs` : expose les snapshots Snapper dans le menu GRUB au démarrage.
> - `inotify-tools` : dépendance requise par `grub-btrfsd` pour surveiller `/.snapshots` en temps réel, sans elle le service échoue au démarrage.

- **Création de la configuration Snapper pour la racine**
```bash
sudo snapper -c root create-config /
```
> Crée automatiquement le dossier `/.snapshots` et le subvolume Btrfs dédié.

- **Activation des quotas Btrfs**, recommandé par Timeshift pour un calcul précis de l'espace occupé par snapshot
```bash
sudo btrfs quota enable /
```

- **Configuration de Timeshift**
```bash
sudo timeshift --list
```
> Premier lancement : initialise `/etc/timeshift/timeshift.json` et détecte le périphérique Btrfs cible.

- **Récupération de l'UUID du périphérique**, nécessaire pour figer la configuration Timeshift de façon persistante
```bash
lsblk -f
```
> Repérer la partition racine Btrfs (généralement `/dev/sda1` sur cette installation) et copier la valeur affichée en colonne `UUID`.

- **Édition de la configuration Timeshift**
```bash
sudo nano /etc/timeshift/timeshift.json
```
```json
"backup_device_uuid" : "<UUID_récupéré>",
"parent_device_uuid" : "<UUID_récupéré>",
"do_first_run" : "false",
"btrfs_mode" : "true",
"schedule_monthly" : "false",
"schedule_weekly" : "false",
"schedule_daily" : "false",
"schedule_hourly" : "false",
"schedule_boot" : "false",
"count_monthly" : "0",
"count_weekly" : "0",
"count_daily" : "5",
"count_hourly" : "0",
"count_boot" : "0"
```
> **Explication des points clés :**
> - `backup_device_uuid` / `parent_device_uuid` : sans ces UUID renseignés explicitement, `do_first_run` à `false` empêche Timeshift de sélectionner un périphérique, provoquant une erreur `Device : Not Selected` et un crash au lancement. Renseigner l'UUID résout ce problème sans avoir à laisser `do_first_run` à `true`.
> - `btrfs_mode` : doit être `true`, sinon Timeshift bascule sur le mode RSYNC (copie de fichiers classique), incompatible avec l'architecture Btrfs/Snapper mise en place.
> - Tous les `schedule_*` à `false` : aucune planification automatique, cohérent avec la philosophie de maintenance manuelle du projet (voir `maintenance.md`), les snapshots Timeshift sont déclenchés uniquement par `FullUpdate` (tag `D`, daily).
> - `count_daily` à `5` : seul compteur actif, puisque nos snapshots utilisent le tag `D`. Limite par nombre plutôt que par âge, cohérent avec les retours communautaires pour un usage personnel, garde une marge d'environ un mois d'historique glissant sur une routine hebdomadaire.
> - Autres `count_*` à `0` : inertes tant que leurs `schedule_*` respectifs restent désactivés, mis à zéro pour éviter toute ambiguïté de lecture future.

- **Activation de `grub-btrfsd`**, pour que les snapshots Snapper apparaissent au menu GRUB
```bash
sudo systemctl enable --now grub-btrfsd
```

## `> ./snapshots-verification.sh`

- **Test Snapper : vérification qu'un snapshot automatique se déclenche bien à chaque transaction pacman**
```bash
sudo pacman -S git
sudo snapper -c root list
```
> **Résultat attendu :** deux nouvelles entrées, une `pre` juste avant la transaction, une `post` juste après. 

- **Test GRUB : vérification que les snapshots Snapper sont accessibles au démarrage**
> Redémarrer la machine, une entrée `EndeavourOS snapshots` doit apparaître dans le menu GRUB. 

- **Test Timeshift : création manuelle d'un snapshot**
```bash
sudo timeshift --create --comments "test-manuel" --tags D
sudo timeshift --list
```
> **Résultat attendu :** le snapshot apparaît dans la liste, `Status : OK`, sans message d'erreur "First run mode". 

## `> ./snapshots-restauration.sh`

- **Restauration d'un snapshot Snapper**, via le menu GRUB, entrée `EndeavourOS snapshots`, sélectionner le snapshot voulu au démarrage.

- **Restauration d'un snapshot Timeshift, système déjà démarré, en ligne de commande**
```bash
sudo timeshift --list
sudo timeshift --restore
```
> Lance un assistant interactif, demande de sélectionner le snapshot dans la liste affichée, confirmation avant exécution.

- **Restauration d'un snapshot Timeshift, via interface graphique**
```bash
sudo timeshift-gtk
```
> Ouvre une fenêtre listant tous les snapshots avec dates et tags, sélection à la souris, bouton de restauration explicite.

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