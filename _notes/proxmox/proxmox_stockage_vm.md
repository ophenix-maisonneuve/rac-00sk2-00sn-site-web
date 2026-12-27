---
layout: default
title: Stockage des VM
parent: Machines virtuelles
nav_order: 1
---

# Stockage des machines virtuelles dans Proxmox VE

Proxmox VE permet d'héberger les disques des machines virtuelles (VM) sur des **stockages locaux** ou **partagés**. Le choix du stockage influence les performances, la capacité disponible, les snapshots et les possibilités de migration entre noeuds.

Cette page présente les principaux mécanismes de stockage des VM dans Proxmox VE 9. Elle complète la page consacrée à la gestion des disques et des systèmes de fichiers du noeud.

## 1. Comprendre le modèle de stockage

Il faut distinguer :

- **Stockage physique ou logique** : disque, groupe LVM, pool ZFS, partage NFS, etc.
- **Stockage déclaré dans Proxmox** : ressource possédant un identifiant et des types de contenu autorisés.
- **Disque virtuel** : volume ou fichier associé à une VM et présenté au système invité comme un disque.

Un même noeud peut utiliser plusieurs stockages, par exemple un stockage pour les fichiers ISO et un autre pour les disques des VM.

## 2. Stockages locaux et partagés

| Type | Description | Exemples |
|---|---|---|
| **Local** | Données conservées sur un noeud donné. | Directory, LVM-thin, ZFS local |
| **Partagé** | Données accessibles à plusieurs noeuds d'un cluster. | NFS, iSCSI avec configuration adaptée, Ceph RBD |

Un stockage partagé peut faciliter la migration à chaud, puisque les noeuds ont accès aux mêmes disques virtuels. D'autres conditions de migration doivent néanmoins être satisfaites.

{: .warning}
> Cocher l'option **Shared** dans Proxmox ne transforme pas un disque local en stockage partagé. Le stockage doit réellement être accessible aux noeuds concernés.

## 3. Principaux types de stockage

| Technologie | Niveau | Particularités |
|---|---|---|
| **Directory** | Fichiers | Flexible : images de VM, ISO, sauvegardes, selon la configuration. |
| **LVM** | Blocs | Volumes logiques; fonctionnalités dépendant du backend et de la version. |
| **LVM-thin** | Blocs | Allocation à la demande, snapshots et clones; stockage local. |
| **ZFS local** | Fichiers et blocs | Volumes ZFS pour VM, snapshots, clones et contrôle d'intégrité. |
| **NFS** | Fichiers | Partage réseau pouvant héberger des images de VM et d'autres contenus. |
| **SMB/CIFS** | Fichiers | Partage réseau, notamment utile pour des fichiers et sauvegardes. |
| **Ceph RBD** | Blocs | Stockage distribué, adapté aux clusters. |
| **Btrfs** | Fichiers | Snapshots; backend encore en *technology preview*. |
| **Proxmox Backup Server** | Sauvegardes | Destination dédiée aux sauvegardes, et non stockage courant des disques actifs des VM. |

Les capacités exactes de snapshots, de clones et de partage dépendent du type de stockage, du format de disque et de la configuration.

## 4. Comprendre les formats des disques virtuels

Sur les stockages basés sur des fichiers, les formats les plus courants sont :

- **raw** : représentation simple d'un disque virtuel, avec peu de fonctionnalités intégrées au format lui-même.
- **qcow2** : format QEMU prenant notamment en charge l'allocation dynamique et des mécanismes de snapshots.
- **vmdk** : format également utilisé dans l'écosystème VMware.

Sur les stockages en blocs, comme LVM-thin ou ZFS zvol, les disques virtuels sont généralement représentés par des volumes plutôt que par des fichiers `qcow2`.

Le choix du format ne suffit pas à déterminer les fonctionnalités disponibles : il faut aussi considérer le backend Proxmox.

## 5. Allocation dynamique (*thin provisioning*)

Avec l'allocation dynamique, l'espace physique est consommé progressivement lorsque la VM écrit des données.

**Exemple :** une VM possède un disque virtuel de **32 Go**, mais son système contient seulement **3 Go** de données. Un stockage thin peut ne consommer qu'environ 3 Go, plus les métadonnées et autres frais de stockage.

Cette approche permet d'utiliser efficacement l'espace, mais présente un risque de **surallocation (*overprovisioning*)** : plusieurs VM peuvent se voir attribuer une capacité virtuelle totale supérieure à la capacité physique disponible.

{: .warning}
> Si le stockage se remplit, les VM peuvent subir des erreurs d'entrée/sortie et des corruptions de données. Il faut surveiller la capacité réellement disponible.

## 6. Déclarer un stockage dans Proxmox

Depuis l'interface Web :

1. Ouvrir **Datacenter -> Storage**.
2. Cliquer sur **Add** et sélectionner le type de stockage.
3. Fournir les paramètres nécessaires : identifiant, chemin ou serveur distant, pool, etc.
4. Choisir les **types de contenu** autorisés.
5. Au besoin, limiter le stockage à certains noeuds.
6. Vérifier que le stockage apparaît comme disponible.

La configuration est conservée dans :

```text
/etc/pve/storage.cfg
```

Ce fichier est partagé entre les noeuds d'un même cluster Proxmox. Les données des stockages locaux, elles, ne deviennent pas partagées pour autant.

## 7. Types de contenu

Un stockage peut être configuré pour accepter différents contenus :

| Type dans Proxmox | Utilisation |
|---|---|
| **Disk image** (`images`) | Disques et états de VM pris en charge. |
| **Container** (`rootdir`) | Données des conteneurs LXC. |
| **ISO image** (`iso`) | Images d'installation. |
| **VZDump backup file** (`backup`) | Archives de sauvegarde. |
| **Container template** (`vztmpl`) | Modèles de conteneurs. |
| **Snippets** (`snippets`) | Petits fichiers de configuration ou scripts utilisés par Proxmox. |
| **Import** (`import`) | Images de disque ou archives OVA à importer. |

Tous les backends ne prennent pas en charge tous les types de contenu. Par exemple, un stockage **LVM-thin** n'est pas destiné à conserver directement des fichiers ISO ou des archives de sauvegarde.

## 8. Stockages créés lors de l'installation

Une installation standard utilisant LVM peut notamment proposer :

- **`local`** : stockage de type Directory, généralement situé dans `/var/lib/vz`, destiné notamment aux ISO, modèles et sauvegardes.
- **`local-lvm`** : pool LVM-thin utilisé pour les disques des VM et les volumes de conteneurs.

Une installation utilisant ZFS peut plutôt proposer **`local-zfs`** pour les disques virtuels.

Ces identifiants et leur contenu dépendent des options retenues pendant l'installation.

## 9. Créer et gérer le disque d'une VM

### À la création

Dans l'assistant **Create VM**, l'étape **Disks** permet notamment de :

1. Choisir le stockage de destination.
2. Définir la capacité du disque virtuel.
3. Sélectionner le bus ou contrôleur virtuel approprié, par exemple **SCSI avec VirtIO SCSI**.
4. Examiner les options proposées par le stockage et le format choisi.

### Après la création

Dans **VM → Hardware**, il est possible, selon le cas, de :

- ajouter un disque;
- augmenter la capacité d'un disque;
- détacher ou supprimer un disque;
- déplacer un disque vers un autre stockage.

{: .warning}
> Augmenter la taille du disque virtuel ne redimensionne pas automatiquement les partitions et systèmes de fichiers à l'intérieur de la VM.

## 10. Snapshots, clones et sauvegardes

Ces opérations ont des objectifs différents :

| Opération | Objectif |
|---|---|
| **Snapshot** | Conserver un état de référence pour revenir en arrière. |
| **Clone** | Créer une nouvelle VM à partir d'une VM ou d'un modèle. |
| **Sauvegarde** | Produire une copie restaurable, idéalement sur un stockage indépendant. |

Les snapshots dépendent des fonctionnalités du backend et du format du disque. Ils ne remplacent pas une sauvegarde indépendante, particulièrement en cas de panne ou de perte du stockage source.

## 11. Examiner les stockages en ligne de commande

Proxmox fournit l'outil **`pvesm`** pour administrer les stockages.

Afficher les stockages et leur capacité :

```bash
pvesm status
```

Lister les volumes d'un stockage, par exemple `local` :

```bash
pvesm list local
```

Afficher la configuration des stockages :

```bash
cat /etc/pve/storage.cfg
```

Pour vérifier l'espace et la santé des supports, utiliser également les outils propres au backend : `lvs`, `zpool status`, `zfs list`, etc.

## 12. Choisir un stockage pour un laboratoire

Pour un environnement pédagogique Proxmox :

- **Directory** convient bien aux ISO, modèles et sauvegardes de laboratoire.
- **LVM-thin** est un bon choix pour héberger quelques VM, particulièrement s'il est déjà configuré à l'installation.
- **ZFS** est intéressant pour expérimenter les snapshots, la gestion des pools et l'intégrité des données, avec suffisamment de ressources.
- **NFS** permet d'introduire le stockage partagé et les dépendances réseau.

Dans un laboratoire avec **Proxmox imbriqué sous VMware Workstation**, garder à l'esprit que les disques Proxmox reposent eux-mêmes sur le stockage de la machine hôte. La redondance simulée ne constitue pas nécessairement une protection contre une panne physique.

## À retenir

- Proxmox distingue les **stockages déclarés** des disques et volumes qui les soutiennent.
- Les disques des VM peuvent résider sur des stockages **locaux ou partagés**.
- Le choix du backend influence les formats, snapshots, clones et migrations possibles.
- Le **thin provisioning** économise de l'espace, mais nécessite une surveillance attentive.
- Les **snapshots ne remplacent pas les sauvegardes**.
- La commande `pvesm` permet d'examiner et d'administrer les stockages depuis le terminal.

## Références

- [Documentation officielle Proxmox VE : Storage](https://pve.proxmox.com/pve-docs/chapter-pvesm.html)
