---
layout: default
title: Création et gestion des VM
parent: Machines virtuelles
nav_order: 2
---

# Création et gestion des machines virtuelles dans Proxmox VE

Proxmox VE utilise **QEMU/KVM** pour exécuter des machines virtuelles (VM). QEMU fournit le matériel virtuel, tandis que KVM exploite les fonctions de virtualisation matérielle du processeur pour accélérer l'exécution des systèmes invités.

Une VM possède son propre système d'exploitation, ses processeurs virtuels, sa mémoire, ses disques et ses interfaces réseau. Cette page présente les principales opérations de création et d'administration dans **Proxmox VE 9**.

## 1. Préparer la création d'une VM

Avant de commencer, vérifier :

- la disponibilité d'une **image ISO** du système d'exploitation;
- l'existence d'un stockage acceptant les **images de disques virtuels**;
- la disponibilité des ressources CPU, RAM et espace disque;
- la présence d'un **bridge réseau** auquel connecter la VM;
- les besoins particuliers du système invité (UEFI, TPM, pilotes VirtIO, etc.).

Dans l'interface Web, les ISO peuvent être téléversées sur un stockage compatible, par exemple **`local` -> ISO Images -> Upload**.

## 2. Créer une machine virtuelle

Cliquer sur **Create VM** dans la barre supérieure, puis compléter l'assistant.

| Étape | Principaux choix |
|---|---|
| **General** | Nœud, identifiant unique (*VM ID*), nom et éventuellement pool de ressources. |
| **OS** | Image ISO et type de système d'exploitation. |
| **System** | Type de machine, firmware BIOS/UEFI, contrôleur SCSI et options matérielles. |
| **Disks** | Stockage, capacité et contrôleur du disque virtuel. |
| **CPU** | Nombre de sockets, cœurs et type de processeur virtuel. |
| **Memory** | Quantité de RAM attribuée. |
| **Network** | Bridge réseau, modèle de carte et éventuellement VLAN. |
| **Confirm** | Vérification des paramètres avant création. |

Après la création, sélectionner la VM, puis **Start** et **Console** pour procéder à l'installation du système d'exploitation.

## 3. Choisir le matériel virtuel

### Processeur

Le nombre de vCPU dépend du nombre de sockets et de cœurs configurés. Il n'est pas nécessaire d'attribuer beaucoup de vCPU à une VM peu exigeante : le surdimensionnement peut compliquer la gestion des ressources.

Le type de CPU **host** expose davantage de caractéristiques du processeur physique, mais peut réduire la compatibilité lors d'une migration vers un autre nœud. Un type de CPU virtuel compatible entre nœuds est souvent préférable dans un cluster hétérogène.

### Mémoire

Définir la quantité de RAM selon les besoins du système invité. Proxmox prend aussi en charge le **memory ballooning**, qui permet, dans certaines conditions, d'ajuster la mémoire attribuée à une VM.

### Disques

Les contrôleurs **VirtIO SCSI** et **VirtIO Block** sont généralement préférables aux périphériques émulés plus anciens pour les performances. Pour une VM Linux récente, **VirtIO SCSI single** est un choix courant.

Le format du disque dépend du stockage : **raw**, **qcow2** ou volume bloc géré par LVM/ZFS, par exemple. Certaines fonctions comme les snapshots ou l'allocation dynamique dépendent de cette combinaison.

### Réseau

Associer la carte réseau à un bridge, par exemple `vmbr0`. Le modèle **VirtIO (paravirtualized)** est généralement recommandé si le système invité dispose du pilote nécessaire.

Le bridge relie la VM au réseau choisi, mais **l'adressage IP doit être configuré dans le système invité** ou fourni par DHCP.

### BIOS ou UEFI

Proxmox permet notamment d'utiliser :

- **SeaBIOS** : firmware BIOS traditionnel sur x86;
- **OVMF** : firmware UEFI, nécessaire à certains systèmes et fonctionnalités.

Le choix doit être cohérent avec le système d'exploitation et le mode d'installation. Certains invités nécessitent également un **TPM virtuel**.

## 4. Installer et configurer le système invité

Une fois la VM démarrée :

1. Ouvrir sa **Console**.
2. Installer le système d'exploitation à partir de l'ISO.
3. Configurer les partitions, le réseau, les utilisateurs et l'accès distant.
4. Installer les mises à jour du système invité.
5. Vérifier que la VM peut démarrer sans le support d'installation.

L'administration interne de Debian, Windows ou d'un autre système invité reste distincte de la configuration matérielle réalisée dans Proxmox.

## 5. Installer le QEMU Guest Agent

Le **QEMU Guest Agent** est un service exécuté dans la VM qui améliore la communication entre le système invité et Proxmox. Il peut notamment faciliter certaines opérations d'arrêt, la récupération d'informations réseau et des opérations liées aux sauvegardes.

Pour une VM Debian :

```bash
sudo apt update
sudo apt install qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent
```

Dans Proxmox, sélectionner **VM → Options → QEMU Guest Agent** et activer l'option correspondante. Un redémarrage de la VM peut être nécessaire selon la configuration.

{: .warning}
> Activer l'option dans Proxmox ne suffit pas : l'agent doit aussi être installé et fonctionnel dans le système invité.

## 6. Administrer une VM existante

Après avoir sélectionné la VM :

| Section | Opérations courantes |
|---|---|
| **Summary** | Consulter l'état et l'utilisation des ressources. |
| **Console** | Accéder à l'écran et au clavier de la VM. |
| **Hardware** | Ajouter ou modifier disques, interfaces réseau, CPU et RAM. |
| **Options** | Régler l'ordre de démarrage, le démarrage automatique et le Guest Agent. |
| **Snapshots** | Créer et restaurer des instantanés, si pris en charge. |
| **Backup** | Effectuer et consulter des sauvegardes. |
| **Task History** | Examiner les opérations et erreurs. |

La barre d'actions permet notamment de **démarrer**, **arrêter**, **redémarrer**, **cloner** ou **migrer** la VM selon les conditions applicables.

### Arrêt normal et arrêt forcé

- **Shutdown** demande au système invité de s'arrêter proprement.
- **Stop** force l'arrêt de la VM, avec un risque de perte de données non écrites.

Privilégier l'arrêt normal lorsque le système invité répond.

## 7. Modifier les ressources

Dans **VM -> Hardware**, il est possible de modifier les ressources virtuelles. Certaines modifications peuvent être appliquées à chaud, tandis que d'autres nécessitent un arrêt ou un redémarrage.

Pour agrandir un disque, utiliser l'option de redimensionnement du disque virtuel, puis **agrandir également la partition et le système de fichiers à l'intérieur de la VM**.

{: .warning}
> Réduire la taille d'un disque virtuel est une opération plus risquée que l'agrandir et n'est pas équivalente à un simple changement de capacité dans l'interface.

## 8. Snapshots, clones et modèles

### Snapshots

Un **snapshot** conserve un état de référence d'une VM afin de pouvoir y revenir. Selon la configuration, il peut inclure ou non l'état de la mémoire vive.

Les snapshots nécessitent un stockage et un format compatibles. Ils ne remplacent pas une sauvegarde indépendante.

### Clones

Le clonage crée une nouvelle VM à partir d'une VM existante :

- **Full clone** : copie indépendante des disques;
- **Linked clone** : clone dépendant de données de base partagées, lorsque le stockage et la configuration le permettent.

Après un clonage, il peut être nécessaire de modifier le nom d'hôte, les adresses IP, les identifiants système ou les clés SSH du système invité.

### Modèles (*templates*)

Un **template** est une VM préparée pour servir de modèle à de futurs déploiements. Il peut contenir un système d'exploitation préinstallé, les pilotes et des paramètres communs.

Avant de convertir une VM en modèle, la préparer afin que ses clones puissent être personnalisés sans conserver des identifiants propres à la machine source.

## 9. Cloud-Init et déploiement automatisé

**Cloud-Init** permet de personnaliser une VM au premier démarrage à partir d'une image compatible. Il peut notamment configurer :

- le nom d'hôte;
- les paramètres réseau;
- les utilisateurs;
- les clés SSH.

Une approche courante consiste à préparer un **template Cloud-Init**, puis à le cloner pour créer rapidement de nouvelles VM.

{: .astuce}
> Cloud-Init prépare le système invité, tandis qu'**Ansible** peut ensuite automatiser l'installation et la configuration des services. Les deux outils sont donc complémentaires.

## 10. Migrer une VM

Dans un cluster Proxmox, une VM peut être déplacée d'un nœud à un autre :

- **Migration à chaud (online)** : la VM continue de fonctionner pendant l'opération, sous réserve des conditions de compatibilité.
- **Migration à froid (offline)** : la VM est arrêtée pendant le déplacement.

Le stockage partagé facilite la migration à chaud, mais certaines migrations avec disques locaux sont également possibles selon les conditions et les options disponibles. La compatibilité CPU et la connectivité réseau doivent être prises en compte.

## 11. Administrer les VM en ligne de commande

Proxmox fournit la commande **`qm`** pour administrer les VM QEMU/KVM.

Lister les VM :

```bash
qm list
```

Afficher la configuration de la VM 100 :

```bash
qm config 100
```

Démarrer, arrêter proprement ou redémarrer la VM 100 :

```bash
qm start 100
qm shutdown 100
qm reboot 100
```

Consulter l'état :

```bash
qm status 100
```

Forcer l'arrêt uniquement si nécessaire :

```bash
qm stop 100
```

Les fichiers de configuration des VM sont conservés dans l'arborescence `/etc/pve/qemu-server/`.

## 12. Vérifier le fonctionnement d'une VM

Après le déploiement :

- Vérifier que la VM démarre correctement.
- Vérifier l'allocation des ressources CPU, RAM et disque.
- Confirmer la connectivité réseau et la résolution DNS.
- Tester l'accès SSH ou le protocole d'administration approprié.
- Vérifier l'état du QEMU Guest Agent, si utilisé.
- Confirmer que les services attendus fonctionnent.
- Prévoir une sauvegarde et vérifier qu'elle peut être restaurée.

## À retenir

- **QEMU/KVM** fournit la virtualisation des machines sous Proxmox VE.
- Les périphériques **VirtIO** sont généralement préférables pour les performances lorsque les pilotes sont disponibles.
- Le choix du **CPU, du stockage, du firmware et du réseau** doit correspondre aux besoins de la VM.
- Le **QEMU Guest Agent** facilite certaines opérations d'administration.
- Les **snapshots, clones, templates et sauvegardes** répondent à des besoins distincts.
- **Cloud-Init et Ansible** peuvent être combinés pour automatiser le déploiement.
- La commande **`qm`** permet d'administrer les VM depuis le terminal.

## Référence

- [Documentation officielle Proxmox VE : QEMU/KVM Virtual Machines](https://pve.proxmox.com/pve-docs/chapter-qm.html)
