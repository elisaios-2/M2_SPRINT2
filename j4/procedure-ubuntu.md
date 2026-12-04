# Procédure complète d'installation : Ubuntu Server 22.04.5 et Windows Server 2022 sous VirtualBox

Ce document décrit la mise en place du laboratoire : VirtualBox, une VM Ubuntu Server, une VM Windows Server 2022, puis les vérifications et les snapshots. Les valeurs sont celles du laboratoire `srv-ubuntu-cotonou` et `srv-win-cotonou`. Si un choix fait pendant votre installation diffère, corrigez la ligne concernée.

## 1. Prérequis

| Élément | Valeur recommandée |
|---|---|
| Poste hôte | PC Windows, 8 Go de RAM minimum, virtualisation activée dans le BIOS/UEFI |
| Espace disque libre | Au moins 80 Gio (25 Gio Ubuntu + 50 Gio Windows, disques dynamiques) |
| Connexion internet | Nécessaire pour les téléchargements et l'installation d'Ubuntu |
| ISO Ubuntu | Ubuntu Server 22.04.5 LTS, fichier du type `ubuntu-22.04.5-live-server-amd64.iso` |
| ISO Windows | Windows Server 2022 version d'évaluation, `SERVER_EVAL_x64FRE_en-us.iso` (environ 4,7 Gio) |

> Avec 8 Go de RAM, ne démarrer **qu'une seule VM à la fois** : chacune utilise 2048 Mo, auxquels s'ajoute la mémoire de Windows et du navigateur.

## 2. Installer VirtualBox

1. Télécharger VirtualBox depuis le site officiel `virtualbox.org` (version pour Windows).
2. Lancer l'installateur, accepter les options par défaut, autoriser l'installation des pilotes réseau si Windows le demande (une coupure réseau brève est normale).
3. Ouvrir VirtualBox. Si le démarrage d'une VM échoue plus tard avec une erreur de virtualisation, vérifier que AMD-V ou Intel VT-x est activé dans le BIOS/UEFI.

## 3. Installer Ubuntu Server 22.04.5

### 3.1 Créer la machine virtuelle

1. Dans VirtualBox, cliquer sur **Nouvelle**.
2. Nom : `srv-ubuntu-cotonou`. Type : **Linux**. Version : **Ubuntu (64-bit)**. Sélectionner l'ISO d'Ubuntu.
3. Si VirtualBox propose l'installation automatique (Unattended), il est possible de la désactiver pour suivre l'installateur à la main.
4. Mémoire vive : **2048 Mo**. Processeurs : **2** (valeur conseillée, à confirmer dans Configuration → Système).
5. Disque dur virtuel : nouveau disque de **25 Gio**, format **VDI**.
6. Vérifier dans **Configuration → Réseau** que l'Adapter 1 est en mode **NAT**.
7. Terminer la création.

### 3.2 Installer le système

Démarrer la VM. Dans l'installateur : flèches pour naviguer, Entrée pour valider, Tab pour changer de champ.

| Écran | Choix |
|---|---|
| Language | Langue de l'installateur |
| Keyboard configuration | Disposition du clavier utilisée, puis *Done* |
| Choose type of install | Ubuntu Server |
| Network connections | Configuration automatique (DHCP) sur `enp0s3` |
| Configure proxy | Laisser vide |
| Mirror | Laisser l'adresse proposée |
| Guided storage configuration | *Use an entire disk*, options par défaut, *Done* puis *Continue* |
| Profile setup | Your name : `karim`. Your server's name : `karim`. Username : `karim`. Mot de passe robuste, à noter |
| SSH Setup | *Install OpenSSH server* seulement si une connexion à distance est nécessaire |
| Featured server snaps | Ne rien cocher |

1. Patienter pendant la copie des fichiers et les mises à jour automatiques de l'installateur.
2. Quand l'écran affiche *Install complete*, choisir **Reboot Now**.
3. Si le message « Please remove the installation medium » apparaît, appuyer sur Entrée. Si la VM relance l'installateur, retirer l'ISO dans Configuration → Stockage, puis redémarrer.

### 3.3 Première connexion et vérification

Se connecter avec l'utilisateur `karim`, puis :

```bash
hostnamectl
cat /etc/hostname
ip a
```

Résultats attendus :

- **Static hostname : karim**
- `/etc/hostname` contient `karim`
- adresse IPv4 **10.0.2.15** sur `enp0s3`
- système Ubuntu 22.04.5 LTS

> Ne pas lancer la mise à niveau vers 24.04 ni de mises à jour massives avant la fin des exercices : un état de référence stable facilite les comparaisons.

### 3.4 Snapshot

Dans VirtualBox (pas dans la VM) : sélectionner la VM, onglet **Instantanés**, bouton **Prendre**.

- Nom : `etat-initial-propre`
- Description : état sain, système installé, hostname `karim`.

## 4. Installer Windows Server 2022

### 4.1 Créer la machine virtuelle

1. Dans VirtualBox, cliquer sur **Nouvelle**.
2. Nom : `srv-win-cotonou`. Type : **Microsoft Windows**. Version : **Windows 2022 (64-bit)**. Sélectionner `SERVER_EVAL_x64FRE_en-us.iso`.
3. Mémoire vive : **2048 Mo**. Processeurs : **2**.
4. Disque dur virtuel : **50 Gio**, format **VDI**.
5. Vérifier dans **Configuration → Réseau** que l'Adapter 1 est en mode **NAT**.
6. Si l'installation automatique est proposée, la désactiver pour suivre l'installateur à la main.

### 4.2 Installer le système

| Écran | Choix |
|---|---|
| Windows Setup | Langue, format de l'heure et clavier, puis *Next* et *Install now* |
| Activate Windows | *I don't have a product key* (la version d'évaluation fonctionne sans clé) |
| Select the operating system | **Windows Server 2022 Standard Evaluation (Desktop Experience)**, pour avoir l'interface graphique |
| License terms | Cocher *I accept*, puis *Next* |
| Which type of installation | *Custom: Install Windows only (advanced)* |
| Where to install | Sélectionner le disque non alloué de 50 Gio, puis *Next* |
| Installing Windows | Patienter : la VM redémarre plusieurs fois |
| Customize settings | Définir le mot de passe de l'**Administrateur** : majuscule, minuscule, chiffre et caractère spécial exigés. Le noter |

### 4.3 Première connexion

1. Sur l'écran de verrouillage, envoyer Ctrl+Alt+Suppr avec le menu **Entrée → Clavier → Insérer Ctrl-Alt-Suppr** de la fenêtre de la VM (ou **Ctrl droite + Suppr**).
2. Se connecter avec le compte `Administrator` et son mot de passe.
3. Le Gestionnaire de serveur (*Server Manager*) s'ouvre. À la question sur la visibilité du PC sur le réseau, répondre **No**.
4. Au premier démarrage, fermer le message sur Windows Admin Center (cocher *Don't show this message again*).

### 4.4 Vérification

Ouvrir Windows PowerShell (clic droit sur Démarrer), puis :

```powershell
ipconfig
hostname
```

Résultat attendu : adresse IPv4 en `10.0.2.x` (10.0.2.15 dans ce laboratoire), masque `255.255.255.0`, passerelle `10.0.2.2`.

> En mode NAT, chaque VM reçoit son propre réseau privé, identique pour les deux. Les deux VM ne se voient donc pas directement entre elles, même avec la même adresse.

### 4.5 Snapshot et extinction

1. Éteindre proprement : **Démarrer → Power → Shut down**. Pour la raison demandée, choisir une option planifiée (*Other (Planned)*) et écrire un commentaire.
2. Dans VirtualBox, prendre un snapshot de la VM Windows (onglet Instantanés, bouton Prendre), par exemple `etat-initial-propre`.

## 5. Récapitulatif des deux machines

| | srv-ubuntu-cotonou | srv-win-cotonou |
|---|---|---|
| Système | Ubuntu Server 22.04.5 LTS | Windows Server 2022 Standard Evaluation |
| RAM | 2048 Mo | 2048 Mo |
| Processeurs | 2 (à confirmer) | 2 |
| Disque | 25 Gio (VDI) | 50 Gio (VDI) |
| Réseau | NAT | NAT |
| Adresse IPv4 | 10.0.2.15 | 10.0.2.15 |
| Compte | `karim` | `Administrator` |

## 6. Problèmes fréquents

| Problème | Piste |
|---|---|
| La VM refuse de démarrer (erreur de virtualisation) | Activer AMD-V ou Intel VT-x dans le BIOS/UEFI ; vérifier qu'Hyper-V n'entre pas en conflit |
| L'installateur boucle après le redémarrage | Retirer l'ISO du lecteur optique (Configuration → Stockage), puis redémarrer |
| Windows Server est très lent | Ne garder qu'une VM allumée, fermer les autres programmes, vérifier les 2048 Mo de RAM |
| Ctrl+Alt+Suppr ne fonctionne pas | Menu Entrée → Clavier → Insérer Ctrl-Alt-Suppr |
| Mot de passe Windows refusé à la création | Respecter la complexité : majuscule, minuscule, chiffre, caractère spécial |
| Le clavier ne correspond pas aux touches tapées | Corriger la disposition dans l'installateur ou dans les paramètres du système.
