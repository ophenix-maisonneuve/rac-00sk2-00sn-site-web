---
title: Gestion du stockage
parent: Gestion de l'hôte Proxmox VE
layout: default
nav_order: 3
---

# Gestion du stockage sur un noeud Proxmox VE

Proxmox VE peut utiliser plusieurs technologies pour gérer les disques de l'hyperviseur et héberger les machines virtuelles (VM) ou les conteneurs (LXC). Parmi les solutions locales figurent **LVM**, **LVM-thin**, **ZFS** et **Btrfs**.

Il faut distinguer deux opérations : **préparer le stockage sur le noeud** (disques, volumes ou systèmes de fichiers) et **déclarer ce stockage dans Proxmox** pour y placer des disques de VM, des ISO, des modèles ou des sauvegardes.

## 1. Examiner le stockage existant

Dans l'interface Web :

1. Sélectionner le **nœud**, puis **Disks** pour examiner les périphériques physiques.
2. Consulter les sous-sections **LVM**, **LVM-Thin**, **ZFS** ou **Directory**, selon la technologie utilisée.
3. Dans **Datacenter -> Storage**, examiner les stockages déclarés et les types de contenu qu'ils acceptent.

Quelques commandes utiles :

```bash
lsblk -f
pvs
vgs
lvs
zpool status
zfs list
```

Les commandes ZFS ne donnent des résultats pertinents que si un pool ZFS existe.

{: .warning}
> L'initialisation ou le formatage d'un disque détruit potentiellement ses données. Identifier soigneusement le périphérique avant toute opération.

## 2. Comprendre les types de stockage

| Technologie | Principe | Utilisation courante |
|---|---|---|
| **LVM** | Volumes logiques créés dans un groupe de volumes | Disques virtuels sur volumes blocs |
| **LVM-thin** | Pool de volumes logiques avec allocation à la demande | Disques de VM et conteneurs, snapshots et clones |
| **ZFS** | Système de fichiers et gestionnaire de volumes intégrés | Stockage local avec contrôles d'intégrité, snapshots et redondance configurable |
| **Btrfs** | Système de fichiers *copy-on-write* | Sous-volumes, snapshots et compression; intégration Proxmox en *technology preview* |

Un stockage de type **Directory**, par exemple `local`, est différent d'un pool de volumes blocs : il utilise un répertoire sur un système de fichiers monté.

## 3. LVM et LVM-thin

### Fonctionnement

LVM repose sur trois notions :

- **PV (Physical Volume)** : disque ou partition préparé pour LVM.
- **VG (Volume Group)** : espace de stockage regroupant un ou plusieurs PV.
- **LV (Logical Volume)** : volume logique créé à partir de l'espace du VG.

Dans une installation classique de Proxmox VE utilisant LVM, le groupe `pve` contient notamment :

- `root` : système d'exploitation de l'hyperviseur;
- `swap` : espace d'échange;
- `data` : pool LVM-thin utilisé pour les disques virtuels.

La configuration exacte dépend des choix effectués lors de l'installation.

### LVM-thin

Avec LVM classique, un volume logique réserve normalement l'espace qui lui est attribué. Avec **LVM-thin**, les blocs sont alloués progressivement à mesure que les données sont écrites. Cela facilite notamment les snapshots et les clones.

Cette souplesse nécessite une surveillance de l'espace **réellement consommé** : un pool thin peut se remplir même si les tailles virtuelles des disques paraissent acceptables.

### Administration

```bash
pvs
vgs
lvs -a
```

Dans l'interface Web, on peut créer un groupe LVM ou un pool LVM-thin sur des disques disponibles, puis l'utiliser comme stockage Proxmox.

{: .highlight}
> Lors de l'agrandissement d'un pool LVM-thin, il faut également tenir compte de l'espace réservé aux **métadonnées** du pool.

## 4. ZFS

### Fonctionnement

**ZFS** combine gestion des volumes et système de fichiers. Il organise les disques dans un **pool (`zpool`)**, à l'intérieur duquel on peut créer des systèmes de fichiers (*datasets*) et des volumes blocs (*zvols*).

Ses principales fonctionnalités comprennent :

- vérification de l'intégrité par sommes de contrôle;
- snapshots et clones *copy-on-write*;
- compression;
- redondance configurable (miroirs, RAIDZ, etc.);
- détection et, avec une redondance appropriée, correction de certaines corruptions de données.

### Choisir la disposition des disques

| Configuration | Caractéristique principale |
|---|---|
| Un seul disque | Aucune redondance contre la panne du disque |
| Miroir | Plusieurs copies des données sur des disques distincts |
| RAIDZ1 | Tolérance à la panne d'un disque par groupe RAIDZ |
| RAIDZ2 | Tolérance à la panne de deux disques par groupe RAIDZ |

Le choix dépend du nombre de disques, de la capacité recherchée et des exigences de disponibilité. **La redondance ne remplace pas les sauvegardes.**

ZFS utilise de la mémoire vive pour son cache. Il faut dimensionner la RAM en tenant compte de l'hyperviseur **et** des VM. Éviter de placer ZFS au-dessus d'un RAID matériel qui masque les disques physiques.

### Administration

```bash
zpool list
zpool status
zfs list
zfs get compression
```

- `zpool status` permet notamment d'examiner l'état des disques et les erreurs du pool.
- `zfs list` affiche les datasets et volumes ZFS.

L'interface Web de Proxmox permet de créer et de gérer des pools ZFS locaux. Avant toute création, vérifier que les disques sélectionnés ne contiennent pas de données à conserver.

## 5. Btrfs

**Btrfs** est un système de fichiers Linux utilisant le principe *copy-on-write*. Il propose notamment :

- des **sous-volumes**;
- des snapshots;
- la compression;
- des sommes de contrôle pour les données et métadonnées;
- certains profils de stockage redondant.

Dans Proxmox VE, son intégration demeure présentée comme une **technology preview** dans la documentation officielle. Il est donc préférable de le considérer comme une option d'expérimentation plutôt que comme le choix par défaut pour un environnement critique.

Les profils **RAID5/RAID6 de Btrfs** sont signalés comme expérimentaux et dangereux dans la documentation. Ne pas les choisir pour des données importantes.

### Administration

```bash
btrfs filesystem show
btrfs filesystem usage /
btrfs subvolume list /
```

Ces commandes permettent d'examiner les systèmes de fichiers Btrfs, leur utilisation et leurs sous-volumes. Elles ne sont pertinentes que pour les systèmes de fichiers Btrfs présents sur le nœud.

## 6. Déclarer et utiliser le stockage dans Proxmox

Après avoir préparé un disque, un volume ou un système de fichiers, il faut vérifier son intégration à Proxmox :

1. Ouvrir **Datacenter -> Storage**.
2. Examiner les stockages existants ou ajouter un stockage compatible.
3. Définir un **identifiant**, le **noeud** concerné et les **types de contenu** autorisés.
4. Vérifier que le stockage apparaît comme disponible.
5. Lors de la création d'une VM, sélectionner le stockage souhaité pour son disque virtuel.

Exemples de contenus :

- **Disk image** : disques de machines virtuelles;
- **Container** : systèmes de fichiers de conteneurs;
- **ISO image** : images d'installation;
- **VZDump backup file** : sauvegardes;
- **Container template** : modèles de conteneurs.

Tous les types de stockage n'acceptent pas tous les contenus. Par exemple, un stockage LVM-thin sert aux disques virtuels et aux conteneurs, mais pas à conserver directement des fichiers ISO ou des archives de sauvegarde.

## 7. Choisir une solution adaptée

Pour un laboratoire Proxmox avec quelques VM :

- **LVM-thin** est un choix simple et pratique, particulièrement lorsque l'installation par défaut le fournit déjà.
- **ZFS** est pertinent pour étudier les pools, l'intégrité, les snapshots et la redondance, à condition de disposer de suffisamment de RAM et de disques adaptés.
- **Btrfs** permet d'explorer une autre approche *copy-on-write*, en tenant compte du statut expérimental de son intégration Proxmox.

Dans un laboratoire **Proxmox imbriqué dans VMware Workstation**, les disques visibles par Proxmox sont eux-mêmes virtuels. Un miroir ZFS construit avec deux disques virtuels stockés sur le même disque physique ne protège donc pas contre la panne de ce disque physique.

## 8. Vérifier le résultat

Après la configuration :

- Vérifier que les disques et les pools sont reconnus et en bon état.
- Vérifier la capacité libre et l'utilisation réelle du stockage.
- Créer une VM de test sur le stockage choisi et vérifier qu'elle démarre.
- Confirmer que les contenus autorisés correspondent à l'usage prévu.
- Prévoir une **sauvegarde indépendante** du stockage local et tester sa restauration.

## À retenir

- **LVM** organise des volumes logiques; **LVM-thin** ajoute l'allocation à la demande et facilite les snapshots.
- **ZFS** intègre gestion des volumes, intégrité des données et fonctionnalités avancées.
- **Btrfs** offre des fonctionnalités similaires sur certains aspects, mais son intégration Proxmox reste en *technology preview*.
- La préparation des disques sur le nœud et leur déclaration comme stockage dans Proxmox sont deux étapes distinctes.
- **RAID, miroirs et snapshots ne remplacent pas une stratégie de sauvegarde.**

## Références

- [Documentation officielle Proxmox VE : Logical Volume Manager (LVM)](https://pve.proxmox.com/pve-docs/chapter-sysadmin.html#chapter_lvm)
- [Documentation officielle Proxmox VE : ZFS on Linux](https://pve.proxmox.com/pve-docs/chapter-sysadmin.html#chapter_zfs)
- [Documentation officielle Proxmox VE : BTRFS](https://pve.proxmox.com/pve-docs/chapter-sysadmin.html#chapter_btrfs)
