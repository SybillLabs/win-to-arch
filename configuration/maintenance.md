<h1 align="center">
    🛠️ Installation et configuration : Maintenance (FullUpdate, CheckDKMS, Clean)
</h1>

## `> ./maintenance-installation.sh`

- **Prérequis : installation d'`informant`** (paquet AUR, absent des dépôts officiels), requis par l'alias `FullUpdate` pour vérifier les annonces critiques Arch avant chaque mise à jour.
```bash
yay -S informant
sudo usermod -aG informant $USER
```
> **Remarque :** ajout au groupe `informant` nécessaire pour que le hook pacman associé fonctionne correctement en plus de l'usage en ligne de commande via l'alias.

Sur une rolling release, aucune mise à jour ne doit se faire à l'aveugle. Trois alias encadrent la maintenance du système, chacun avec un rôle précis, à ajouter dans `~/.bashrc`.

```bash
nano ~/.bashrc
```
```bash
alias FullUpdate='informant check && sudo timeshift --create --comments "pre-update" --tags D && yay -Syu && dkms status'
alias CheckDKMS='dkms status'
alias Clean='yay -Sc && sudo pacman -Rns $(pacman -Qtdq 2>/dev/null)'
```

- **`FullUpdate`** : enchaîne quatre actions dans un ordre précis.
  1. `informant check` : vérifie les annonces critiques de la communauté Arch avant toute mise à jour, certaines mises à jour nécessitent une intervention manuelle préalable (migration de clé, changement de config), `informant` bloque la mise à jour si une annonce non lue existe.
  2. `sudo timeshift --create --comments "pre-update" --tags D` : crée un snapshot du système avant toute modification, filet de rollback en cas de mise à jour cassée (voir `snapshots.md`).
  3. `yay -Syu` : mise à jour complète du système et des paquets AUR.
  4. `dkms status` : rapporte l'état des modules DKMS en sortie, pour détecter immédiatement un module noyau non reconstruit après mise à jour (VirtualBox notamment).

- **`CheckDKMS`** : vérification ponctuelle et manuelle de l'état des modules DKMS, indépendamment d'un `FullUpdate`, utile après un changement de noyau ou en cas de doute sur le fonctionnement de VirtualBox.
> **Remarque :** ne retourne rien tant qu'aucun module DKMS n'est installé. Test fonctionnel documenté dans `virtualbox-installation.sh`, une fois `virtualbox-host-dkms` en place.

- **`Clean`** : purge le cache des paquets obsolètes (`yay -Sc`) et supprime les dépendances devenues orphelines (`pacman -Rns` sur la liste des paquets orphelins).

- **Application des alias sans redémarrer le terminal**
```bash
source ~/.bashrc
```

## `> ./maintenance-verification.sh`

- **Vérification que les trois alias sont bien reconnus**
```bash
type FullUpdate
type CheckDKMS
type Clean
```
> **Résultat attendu :** chaque commande retourne la définition complète de l'alias correspondant.

- **Test complet de `FullUpdate`**
```bash
FullUpdate
```
> **Résultat attendu :** exécution sans interruption des quatre étapes, snapshot Timeshift visible ensuite via `sudo timeshift --list`, mise à jour du système effective. La ligne `dkms status` en sortie reste vide tant que VirtualBox n'est pas encore installé, comportement normal à ce stade.

- **Test de `Clean`, après un `FullUpdate` ayant généré des paquets orphelins ou du cache obsolète**
```bash
Clean
```
> **Résultat attendu :** libération d'espace disque visible via `df -h`, aucune erreur de dépendance cassée après suppression des orphelins.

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