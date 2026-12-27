---
layout: default
title: Interface web
parent: Proxmox VE
nav_order: 2
---

# Principales opérations dans l'interface Web de Proxmox VE

Proxmox VE dispose d'une interface Web permettant d'administrer les **noeuds**, les **machines virtuelles (VM)**, les **conteneurs LXC**, les **stockages** et, le cas échéant, les **clusters**. Elle est accessible depuis un navigateur, sans installer de logiciel d'administration supplémentaire.

Cette page résume les principales fonctions de l'interface de **Proxmox VE 9**, en mettant l'accent sur l'administration quotidienne d'un laboratoire de virtualisation.

## 1. Se connecter à l'interface

Ouvrir l'adresse suivante dans un navigateur :

```text
https://ADRESSE_IP_DU_PROXMOX:8006
```

Lors d'une installation standard, on peut se connecter avec le compte `root` et le domaine d'authentification **Linux PAM standard authentication** (`pam`). D'autres utilisateurs et domaines d'authentification peuvent être configurés.

L'interface utilise HTTPS. Un avertissement de certificat peut apparaître si le certificat présenté n'est pas reconnu par le navigateur.

## 2. Comprendre l'organisation de l'interface

L'interface est divisée en quatre zones principales :

| Zone | Utilité |
|---|---|
| **Barre supérieure (Header)** | Recherche, création de VM ou de conteneurs, documentation et menu utilisateur. |
| **Arborescence (Resource Tree)** | Navigation entre le datacenter, les nœuds, les VM, les conteneurs et les stockages. |
| **Panneau central (Content Panel)** | Configuration et état de l'élément sélectionné. |
| **Journal des tâches (Log Panel)** | Suivi des opérations récentes et consultation de leurs résultats. |

L'arborescence peut présenter les ressources par serveur, dossier, pool ou étiquette (*tag*).

{: .highlight}
> Une opération lancée depuis l'interface peut s'exécuter en arrière-plan. Le journal des tâches permet de vérifier si elle s'est terminée correctement ou si une erreur s'est produite.

## 3. Administrer le datacenter

Sélectionner **Datacenter** dans l'arborescence pour accéder aux paramètres globaux de l'environnement.

| Section | Principales opérations |
|---|---|
| **Summary** | Consulter l'état général et l'utilisation des ressources. |
| **Cluster** | Créer un cluster ou joindre un cluster existant. |
| **Storage** | Déclarer et gérer les stockages accessibles aux nœuds. |
| **Backup** | Planifier des sauvegardes de VM et de conteneurs. |
| **Permissions** | Gérer les utilisateurs, groupes, rôles, permissions et jetons API. |
| **Firewall** | Définir les paramètres et règles de pare-feu à l'échelle du datacenter. |
| **HA** | Administrer la haute disponibilité dans un cluster compatible. |
| **Replication** | Configurer et consulter les tâches de réplication prises en charge. |
| **Notifications** | Configurer les destinations et règles de notification. |

Les paramètres du datacenter peuvent concerner plusieurs nœuds, contrairement aux paramètres propres à un seul hyperviseur.

## 4. Administrer un noeud Proxmox

Sélectionner un **noeud** dans l'arborescence.

| Section | Principales opérations |
|---|---|
| **Summary** | Examiner l'utilisation du processeur, de la mémoire et des ressources. |
| **Shell** | Ouvrir un terminal sur l'hyperviseur. |
| **System → Network** | Consulter et modifier les interfaces, bridges et paramètres réseau. |
| **System → DNS** | Configurer les paramètres de résolution DNS. |
| **System → Time** | Consulter les paramètres liés à l'heure du système. |
| **Updates** | Examiner les dépôts et installer les mises à jour. |
| **Disks** | Examiner les disques et gérer certains stockages locaux, dont LVM, LVM-thin et ZFS. |
| **Firewall** | Configurer les règles de pare-feu propres au nœud. |
| **Task History** | Consulter l'historique des opérations. |
| **Subscription** | Examiner les informations d'abonnement et de support. |

La barre d'actions du nœud permet également de le **redémarrer**, de l'**arrêter** et d'effectuer certaines opérations groupées sur les VM et conteneurs.

{: .highlight}
> Les modifications réseau, les opérations sur les disques et l'arrêt d'un nœud peuvent interrompre les services hébergés. Il faut vérifier leurs conséquences avant de les appliquer.

## 5. Créer et administrer des machines virtuelles

### Créer une VM

Cliquer sur **Create VM** dans la barre supérieure, puis suivre l'assistant :

1. Définir l'identifiant et le nom de la VM.
2. Sélectionner une image ISO ou une autre méthode d'installation adaptée.
3. Choisir les paramètres système et le matériel virtuel.
4. Configurer le disque virtuel et son stockage.
5. Attribuer les ressources CPU et RAM.
6. Choisir le bridge et le modèle de carte réseau.
7. Vérifier le résumé et créer la VM.

### Administrer une VM existante

Après avoir sélectionné la VM, plusieurs sections sont disponibles :

| Section | Principales opérations |
|---|---|
| **Summary** | Consulter l'état et l'utilisation des ressources. |
| **Console** | Accéder à l'écran et au clavier virtuels. |
| **Hardware** | Modifier les disques, interfaces réseau, CPU, mémoire et autres périphériques. |
| **Options** | Régler le démarrage automatique, l'ordre de démarrage et d'autres options. |
| **Snapshots** | Créer et gérer des instantanés lorsque le stockage le permet. |
| **Backup** | Lancer et consulter les sauvegardes de la VM. |
| **Task History** | Examiner les opérations réalisées sur la VM. |

La barre d'actions permet notamment de **démarrer**, **arrêter**, **redémarrer**, **cloner** ou **migrer** une VM, selon son état et les possibilités de l'environnement.

Une VM peut aussi être convertie en **modèle (template)** afin de faciliter la création de nouvelles VM à partir d'une configuration de référence.

## 6. Gérer les conteneurs LXC

Le bouton **Create CT** permet de créer un conteneur Linux.

Comme pour les VM, l'interface permet notamment de :

- définir les ressources CPU et mémoire;
- configurer le stockage et le réseau;
- démarrer, arrêter et accéder à la console;
- effectuer des sauvegardes;
- créer des modèles ou des clones lorsque les conditions le permettent.

Les conteneurs partagent le noyau Linux de l'hôte. Leur fonctionnement et leurs options matérielles diffèrent donc de ceux des VM KVM.

## 7. Gérer les stockages

Dans **Datacenter -> Storage**, il est possible d'ajouter et de configurer des stockages de différents types, par exemple :

- répertoire local (*Directory*);
- LVM et LVM-thin;
- ZFS;
- NFS ou SMB/CIFS;
- autres stockages pris en charge selon l'infrastructure.

Lors de la déclaration d'un stockage, préciser notamment son identifiant, les noeuds concernés et les **types de contenu** autorisés (disques virtuels, ISO, sauvegardes, modèles de conteneurs, etc.).

En sélectionnant un stockage dans l'arborescence, on peut examiner son utilisation et les contenus disponibles. Certaines opérations, comme le téléversement d'images ISO, dépendent du type de stockage.

## 8. Effectuer des sauvegardes et restaurations

### Sauvegarder une VM

1. Sélectionner la VM.
2. Ouvrir **Backup**.
3. Cliquer sur **Backup now**.
4. Choisir le stockage de destination et les paramètres proposés.
5. Lancer la sauvegarde et vérifier le résultat dans le journal des tâches.

### Restaurer une sauvegarde

1. Sélectionner un stockage contenant des sauvegardes.
2. Ouvrir son contenu et choisir une archive compatible.
3. Utiliser **Restore**.
4. Examiner l'identifiant, le stockage cible et les autres options de restauration.
5. Effectuer la restauration, puis vérifier le démarrage et le fonctionnement de la VM restaurée.

Les sauvegardes planifiées se configurent dans **Datacenter -> Backup**.

{: .warning}
> La présence d'une archive ne prouve pas qu'une restauration fonctionnera. Une stratégie de sauvegarde doit comprendre des tests de restauration.

## 9. Gérer les accès et la sécurité

Dans **Datacenter → Permissions**, l'administrateur peut gérer :

- les comptes utilisateurs et les groupes;
- les domaines d'authentification (*realms*), dont PAM, LDAP et Active Directory;
- les rôles et permissions;
- les jetons API;
- l'authentification à deux facteurs.

{: .astuce}
Le pare-feu Proxmox peut être administré à plusieurs niveaux : **datacenter**, **noeud** et **VM/conteneur**. Les règles et leur activation doivent être cohérentes pour produire l'effet attendu. Pour plus de détails sur le pare-feu Proxmox, consulter la section [Pare-feu](./proxmox_pare-feu)

## 10. Surveiller les tâches et diagnostiquer les erreurs

Après une opération :

1. Consulter le **Log Panel** au bas de l'interface.
2. Ouvrir la tâche pour lire ses détails.
3. Vérifier son état final et les messages d'erreur éventuels.
4. Pour retrouver une opération plus ancienne, consulter **Task History** sur le nœud ou la ressource concernée.

La section **Summary** permet également de surveiller les ressources et de détecter une saturation de mémoire, de CPU ou de stockage.

## À retenir

- **Datacenter** regroupe les paramètres globaux, notamment les permissions, stockages et sauvegardes planifiées.
- **Node** permet d'administrer un hyperviseur : réseau, disques, mises à jour et système.
- **VM / CT** permet de gérer les invités : ressources, console, snapshots, sauvegardes et alimentation.
- **Storage** présente les espaces de stockage et leurs contenus.
- **Log Panel / Task History** permet de confirmer le résultat des opérations et d'analyser les erreurs.

## Références

- [Documentation officielle Proxmox VE : Graphical User Interface](https://pve.proxmox.com/pve-docs/chapter-pve-gui.html)
