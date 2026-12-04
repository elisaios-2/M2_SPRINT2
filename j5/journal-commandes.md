# Journal des commandes : Sprint 1

Laboratoire VirtualBox : `srv-ubuntu-cotonou` (Ubuntu Server 22.04.5 LTS) et `srv-win-cotonou` (Windows Server 2022).
Date : 3 et 4 décembre 2026.

Ce journal liste les commandes réellement exécutées, leur rôle et le résultat observé. Les erreurs de frappe sont conservées : elles servent à diagnostiquer.

## 1. Ubuntu : observation du système

| Commande | Rôle | Résultat observé |
|---|---|---|
| `hostnamectl` | Affiche l'identité de la machine (nom statique et transitoire, système, noyau, Boot ID, Machine ID) | Static hostname `karim`, Ubuntu 22.04.5 LTS, virtualisation `oracle` |
| `cat /etc/hostname` | Affiche le fichier qui stocke le nom permanent | `karim` |
| `ip a` (ou `ip addr`) | Affiche les interfaces réseau et leurs adresses | `enp0s3` : `10.0.2.15/24`, adresse attribuée par DHCP (NAT) |
| `ls -l /etc/hostname*` | Liste les fichiers `hostname*` de `/etc` avec droits, propriétaire, date | Un seul fichier en état sain : `/etc/hostname` |

## 2. Ubuntu : incident volontaire (exercice 3)

| Commande | Rôle | Résultat observé |
|---|---|---|
| `sudo mv /etc/hostname /etc/hostname.casse` | Renomme le fichier du nom de la machine pour provoquer la panne | Aucun message : succès |
| `ls -l /etc/hostname*` | Vérifie que seul `/etc/hostname.casse` reste | Confirmé avant le redémarrage |
| `sudo reboot` | Redémarre pour que la panne soit prise en compte | Écran `localhost login:` ; invite `karim@localhost` |
| `hostnamectl` | Observe la panne | Static hostname `n/a`, Transient hostname `localhost`, Boot ID changé, Machine ID inchangé |

## 3. Ubuntu : réparation sans restaurer le snapshot

| Commande | Rôle | Résultat observé |
|---|---|---|
| `ls -l /etc/hostname*` | Constate que le fichier manque | Seul `/etc/hostname.casse` existe : hypothèse confirmée |
| `sudo mv /etc/hostname.casse /etc/hostname` | Remet le fichier à sa place : c'est la réparation | Aucun message : succès |
| `cat /etc/hostname` | Vérifie le contenu | `karim` |
| `sudo hostnamectl set-hostname karim` | Applique le nom immédiatement, sans redémarrage | Static hostname `karim` de nouveau |
| `hostnamectl` | Contrôle final | Boot ID inchangé : réparation à chaud |
| `logout` | Ferme la session, l'invite reprend le bon nom à la reconnexion | `karim@karim:~$` |
| `sudo poweroff` | Éteint la VM avant la restauration du snapshot | VM à l'état « Éteinte » |

## 4. Windows Server 2022

| Commande | Rôle | Résultat observé |
|---|---|---|
| `ipconfig` (PowerShell) | Affiche la configuration IP | IPv4 `10.0.2.15`, masque `255.255.255.0`, passerelle `10.0.2.2` |

## 5. Erreurs rencontrées et leçons

| Commande tapée | Message | Cause | Correction |
|---|---|---|---|
| `cat/ etc/hostname` | `bash: cat/: No such file or directory` | Espace mal placé : bash cherche une commande `cat/` | `cat /etc/hostname` |
| `cat/etc/hostname` | `bash: cat/etc/hostname: No such file or directory` | Espace manquant après `cat` | `cat /etc/hostname` |
| `sudo mv /etc/hostename ...` | `mv: cannot stat '/etc/hostename': No such file or directory` | Faute de frappe dans le chemin (`hostename`) : même message qu'un fichier réellement absent | Relire la commande, vérifier avec `ls` |
| `sudo mv /etc/hostname.casse` (un seul argument) | `mv: missing destination file operand` | Il manquait le second chemin | `sudo mv /etc/hostname /etc/hostname.casse` |
| `mv /etc/hostname.casse /etc/hostname` | `Permission denied` | `sudo` oublié : `/etc` appartient à `root` | Ajouter `sudo` |
| `ip adress` | `Object "adress" is unknown` | Faute de frappe sur le mot | `ip address`, `ip addr` ou `ip a` |

À retenir :

- `Permission denied` signale un problème de droits ; `No such file or directory` un chemin faux ou un fichier absent.
- Une commande réussie est silencieuse sous Linux : on vérifie avec `ls` ou `cat`.

## 6. Actions dans VirtualBox (hors des VM)

| Action | Rôle |
|---|---|
| Instantanés → Prendre | Crée un snapshot (`etat-initial-propre`) |
| Instantanés → Restaurer | Ramène la VM à l'état du snapshot, efface ce qui a été fait depuis |
| Clic droit sur la VM → Supprimer, case « Delete the virtual machine files and virtual hard disks » cochée | Supprime la VM et ses fichiers (reconstruction chronométrée) |
| Fichier → Outils → Gestionnaire de médias | Vérifie qu'aucun disque d'une ancienne VM ne reste enregistré |
