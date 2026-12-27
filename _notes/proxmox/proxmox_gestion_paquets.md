---
title: Gestion des dépôts et des paquets
parent: Gestion du noeud Proxmox VE
layout: default
nav_order: 1
---

# Gestion des dépôts et des paquets dans Proxmox VE

Proxmox VE repose sur **Debian GNU/Linux** et utilise **APT** pour installer et mettre à jour ses paquets. Il faut conserver des dépôts Debian valides **et** un dépôt Proxmox VE approprié pour recevoir les mises à jour de sécurité, les correctifs et les nouvelles fonctionnalités.

Les exemples ci-dessous concernent **Proxmox VE 9 / Debian 13 (Trixie)**. Les noms de distribution et certains chemins diffèrent dans les versions antérieures.

## 1. Comprendre les dépôts disponibles

| Dépôt | Rôle | Utilisation recommandée |
|---|---|---|
| **Debian** | Paquets de base et correctifs de sécurité du système | Indispensable |
| **pve-enterprise** | Paquets Proxmox davantage testés et validés | Production, avec abonnement valide |
| **pve-no-subscription** | Paquets Proxmox accessibles sans abonnement | Laboratoire, apprentissage et tests |
| **pve-test** | Versions récentes destinées aux essais | Développement et tests uniquement |
| **Ceph** | Paquets pour le stockage distribué Ceph | Si Ceph est utilisé, avec dépôt adapté à sa version |

Le dépôt **enterprise** est activé par défaut, mais nécessite un abonnement valide. Sans abonnement, il faut le désactiver et activer **pve-no-subscription**.

## 2. Consulter et modifier les dépôts

### Depuis l'interface Web

1. Sélectionner le **nœud Proxmox**.
2. Ouvrir **Updates → Repositories**.
3. Examiner les dépôts configurés et les avertissements éventuels.
4. Activer ou désactiver les dépôts appropriés selon l'abonnement et l'usage du serveur.

### Depuis le terminal

Les dépôts APT se trouvent notamment dans :

- `/etc/apt/sources.list` : ancien format, une ligne par dépôt.
- `/etc/apt/sources.list.d/*.sources` : format moderne **deb822**, recommandé avec Debian 13.
- `/etc/apt/sources.list.d/*.list` : ancien format, encore pris en charge.

Pour consulter les fichiers :

```bash
ls /etc/apt/sources.list.d/
cat /etc/apt/sources.list.d/*.sources
```

## 3. Configurer le dépôt sans abonnement

Dans un laboratoire sans abonnement Proxmox :

1. Désactiver le dépôt **pve-enterprise** dans l'interface Web, ou ajouter `Enabled: no` à son entrée dans `/etc/apt/sources.list.d/pve-enterprise.sources`.
2. Configurer le dépôt **pve-no-subscription** dans `/etc/apt/sources.list.d/proxmox.sources` :

```text
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
```

3. Vérifier que les dépôts Debian de base et de sécurité demeurent actifs.
4. Actualiser les informations sur les paquets.

{: .warning}
> Ne pas activer `pve-test` pour un hyperviseur utilisé normalement. Les paquets qu'il contient sont destinés à l'évaluation de nouvelles fonctionnalités ou de correctifs et ne sont pas encore certifiés et/ou stables.

## 4. Mettre à jour les paquets

### Depuis le terminal

Actualiser la liste des paquets disponibles :

```bash
apt update
```

Afficher les paquets pouvant être mis à jour :

```bash
apt list --upgradable
```

Installer les mises à jour, y compris celles qui nécessitent des changements de dépendances :

```bash
apt full-upgrade
```

### Depuis l'interface Web

1. Sélectionner le **noeud Proxmox**.
2. Ouvrir **Updates**.
3. Cliquer sur **Refresh** pour actualiser la liste.
4. Examiner les mises à jour et, au besoin, leur **Changelog**.
5. Utiliser **Upgrade** pour lancer la mise à jour.

> Avant une mise à jour importante, vérifier les sauvegardes des VM et prévoir une fenêtre de maintenance. Un redémarrage peut être nécessaire, notamment après une mise à jour du noyau.

## 5. Installer et examiner des paquets

APT fonctionne comme sur Debian :

```bash
apt search nom-paquet
apt show nom-paquet
apt install nom-paquet
apt remove nom-paquet
```

{: .astuce}
> Éviter d'installer inutilement des logiciels ou services supplémentaires directement sur l'hyperviseur. Pour les applications ordinaires, privilégier une **VM** ou un **conteneur LXC** afin de limiter les risques de conflits et de préserver la stabilité de l'hôte.

## 6. Vérifications et dépannage

- **Erreur d'accès à `enterprise.proxmox.com` :** vérifier l'abonnement ou désactiver le dépôt enterprise et utiliser le dépôt sans abonnement.
- **Paquets introuvables :** vérifier les dépôts configurés, la version de Debian et le résultat de `apt update`.
- **Dépôts incompatibles :** ne pas mélanger les suites de différentes versions de Debian ou de Proxmox VE.
- **Mises à jour proposées :** examiner les paquets qui seraient supprimés ou remplacés avant de confirmer une opération importante.

## À retenir

- Proxmox VE utilise **APT** et dépend des dépôts **Debian + Proxmox**.
- En laboratoire sans abonnement, utiliser **pve-no-subscription** et désactiver **pve-enterprise**.
- Sous Proxmox VE 9, privilégier les fichiers `.sources` au format **deb822**.
- Mettre régulièrement à jour l'hyperviseur, en tenant compte des interruptions possibles pour les VM.

## Références

- [Documentation officielle Proxmox VE : Package Repositories et System Software Updates](https://pve.proxmox.com/pve-docs/chapter-sysadmin.html#sysadmin_package_repositories)
