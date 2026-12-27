---
layout: default
title: Sauvegarde et restauration
parent: Proxmox VE
nav_order: 6
---

# Sauvegarde et restauration dans Proxmox VE

Proxmox VE intègre un mécanisme de sauvegarde et de restauration des **machines virtuelles (VM)** et des **conteneurs LXC**. Il permet de créer des sauvegardes manuelles ou planifiées, puis de restaurer un invité après une panne, une erreur de configuration ou une perte de données.

Cette page résume les principales opérations de **Proxmox VE 9**. L'outil de sauvegarde intégré s'appelle **`vzdump`**.

## 1. Comprendre les sauvegardes Proxmox

Une sauvegarde Proxmox contient la **configuration de l'invité** ainsi que les **données incluses dans la sauvegarde**. Elle permet de reconstruire une VM ou un conteneur à partir d'une archive ou d'une sauvegarde stockée dans Proxmox Backup Server.

Il faut distinguer :

| Mécanisme | Utilité |
|---|---|
| **Snapshot** | Revenir rapidement à un état antérieur, généralement sur le stockage d'origine. |
| **Clone** | Créer un nouvel invité à partir d'un invité existant. |
| **Sauvegarde** | Conserver une copie restaurable des données et de la configuration. |
| **Restauration** | Reconstruire un invité à partir d'une sauvegarde. |

> **Un snapshot n'est pas une sauvegarde indépendante.** Si le stockage d'origine est perdu, les snapshots qui y résident peuvent également être perdus.

## 2. Choisir une destination de sauvegarde

Avant d'effectuer une sauvegarde, Proxmox doit disposer d'un stockage acceptant le contenu **VZDump backup file** (`backup`).

Les destinations courantes comprennent :

- **Directory** : répertoire local ou espace de stockage monté;
- **NFS ou SMB/CIFS** : partage réseau;
- **Proxmox Backup Server (PBS)** : solution dédiée proposant notamment déduplication, vérification et fonctionnalités avancées de restauration.

Pour ajouter un stockage, utiliser **Datacenter -> Storage -> Add** et choisir le type approprié.

Un stockage de sauvegarde situé sur le même disque physique que les VM ne protège pas contre la panne de ce disque. En production, privilégier une destination indépendante, idéalement avec une copie hors site.

## 3. Comprendre les modes de sauvegarde

Proxmox propose plusieurs modes, dont le comportement varie selon le type d'invité.

### Machines virtuelles

| Mode | Fonctionnement | Compromis |
|---|---|---|
| **Snapshot** | Copie les données pendant que la VM fonctionne. | Interruption minimale, mais risque limité d'incohérence. |
| **Stop** | Arrête proprement la VM pour commencer la sauvegarde, puis peut la redémarrer pendant la copie. | Meilleure cohérence, avec interruption temporaire. |
| **Suspend** | Suspend la VM avant d'utiliser le mécanisme de sauvegarde. | Généralement moins intéressant que le mode Snapshot. |

Le mode **Snapshot** est généralement adapté aux VM qui doivent demeurer disponibles. Il ne nécessite pas que le stockage sous-jacent prenne lui-même en charge les snapshots.

Lorsque le **QEMU Guest Agent** est installé et activé, Proxmox peut utiliser les fonctions de gel et de dégel du système de fichiers (*fsfreeze/fsthaw*) pour améliorer la cohérence d'une sauvegarde à chaud.

{: .warning}
> Une sauvegarde cohérente au niveau du système de fichiers n'assure pas nécessairement la cohérence transactionnelle de toutes les applications, notamment des bases de données. Les services critiques peuvent nécessiter des mécanismes de sauvegarde applicatifs complémentaires.

### Conteneurs LXC

Pour les conteneurs, les modes ont un fonctionnement différent :

- **Stop** : arrête le conteneur pendant la sauvegarde.
- **Suspend** : utilise `rsync` pour réduire la durée d'interruption.
- **Snapshot** : s'appuie sur les capacités de snapshot du stockage sous-jacent.

Certains points de montage supplémentaires des conteneurs ne sont pas sauvegardés automatiquement. Il faut vérifier les options **Backup** des volumes concernés.

## 4. Effectuer une sauvegarde manuelle

Depuis l'interface Web :

1. Sélectionner la **VM** ou le **conteneur**.
2. Ouvrir **Backup**.
3. Cliquer sur **Backup now**.
4. Sélectionner le stockage de destination.
5. Choisir le mode de sauvegarde et les options proposées.
6. Démarrer l'opération.
7. Vérifier son résultat dans le **journal des tâches**.

{: .warning}
> La présence d'une archive dans la liste ne suffit pas à confirmer que la sauvegarde est utilisable. Il faut vérifier l'absence d'erreurs et, périodiquement, effectuer une restauration de test.

## 5. Planifier les sauvegardes

Les sauvegardes automatiques se configurent dans **Datacenter -> Backup**.

1. Cliquer sur **Add**.
2. Sélectionner les nœuds et les VM/conteneurs concernés.
3. Choisir le stockage de destination.
4. Définir la fréquence et l'horaire d'exécution.
5. Choisir le mode et les options de sauvegarde.
6. Définir une politique de rétention.
7. Enregistrer la tâche et surveiller ses premières exécutions.

Une tâche planifiée peut cibler certains invités ou l'ensemble des invités selon la sélection retenue.

Les tâches sont enregistrées dans la configuration du cluster et exécutées par le planificateur Proxmox (`pvescheduler`).

## 6. Configurer la rétention

La **rétention** détermine quelles sauvegardes conserver et lesquelles supprimer automatiquement afin de maîtriser l'utilisation de l'espace.

Proxmox propose notamment :

| Option | Signification |
|---|---|
| `keep-last` | Conserver les dernières sauvegardes. |
| `keep-hourly` | Conserver des points horaires. |
| `keep-daily` | Conserver des points quotidiens. |
| `keep-weekly` | Conserver des points hebdomadaires. |
| `keep-monthly` | Conserver des points mensuels. |
| `keep-yearly` | Conserver des points annuels. |
| `keep-all` | Tout conserver. |


La durée de conservation doit correspondre aux besoins de récupération et à la capacité du stockage.

{: .highlight-title}
> Exemple de politique
> 
> Conserver les 7 derniers points quotidiens, 4 hebdomadaires et 3 mensuels. Les règles de rétention sélectionnent les sauvegardes à garder selon les périodes; elles ne créent pas elles-mêmes de nouvelles sauvegardes.


## 7. Compression et options avancées

Pour les sauvegardes sous forme de fichiers, Proxmox peut utiliser plusieurs algorithmes de compression :

- **Zstandard (`zstd`)** : rapide et multithread;
- **gzip** : largement compatible;
- **lzo** : autre option prise en charge.

La compression réduit généralement l'espace consommé, mais utilise des ressources CPU.

Proxmox propose également des options avancées, notamment :

- limitation de la bande passante utilisée;
- réglage des ressources consacrées aux sauvegardes;
- **backup fleecing** pour réduire certains impacts des sauvegardes à chaud sur les entrées/sorties des VM;
- chiffrement côté client pour les sauvegardes utilisant **Proxmox Backup Server**.

## 8. Restaurer une VM ou un conteneur

Depuis l'interface Web :

1. Sélectionner le **stockage** contenant les sauvegardes.
2. Ouvrir **Backups** et choisir l'archive souhaitée.
3. Cliquer sur **Restore**.
4. Vérifier l'identifiant de l'invité et le stockage de destination.
5. Examiner les options de restauration, notamment en cas de conflit avec une VM existante.
6. Lancer la restauration et attendre la fin de l'opération.
7. Démarrer l'invité restauré et vérifier son fonctionnement.

Pour éviter d'écraser une VM de production lors d'un test, il est préférable de restaurer vers un **nouvel identifiant de VM**, si l'environnement le permet.

### Vérifications après restauration

- La VM ou le conteneur démarre correctement.
- Les disques et systèmes de fichiers sont accessibles.
- Le réseau et les accès administratifs fonctionnent.
- Les services attendus démarrent.
- Les données nécessaires sont présentes et cohérentes.

Si la VM restaurée fonctionne simultanément avec la VM d'origine, attention aux conflits d'adresse IP, de nom d'hôte et d'identité système.

## 9. Utiliser la ligne de commande

### Sauvegarder une VM

Exemple : sauvegarder la VM **100** sur le stockage **`local`** en mode snapshot :

```bash
vzdump 100 --storage local --mode snapshot
```

### Restaurer une VM

La commande **`qmrestore`** permet de restaurer une sauvegarde de VM depuis une archive. Exemple de syntaxe :

```bash
qmrestore /chemin/vers/sauvegarde.vma.zst 200 --storage local-lvm
```

Le chemin représente une archive existante et `200` est l'identifiant attribué à la VM restaurée.

Pour les conteneurs, la restauration utilise **`pct restore`**.

{: .warning}
> Vérifier les identifiants et les destinations avant toute restauration, particulièrement lorsqu'un invité portant le même identifiant existe déjà.

## 10. Vérifier une stratégie de sauvegarde

Une stratégie de sauvegarde ne se limite pas à programmer une tâche. Elle doit répondre à plusieurs questions :

- **Quoi ?** Quelles VM et quelles données doivent être sauvegardées ?
- **Quand ?** À quelle fréquence les sauvegardes doivent-elles être effectuées ?
- **Où ?** Sur quel stockage, et avec quelle indépendance par rapport à l'infrastructure source ?
- **Combien de temps ?** Quelle rétention appliquer ?
- **Comment restaurer ?** Quelles étapes permettent de reprendre le service ?
- **Comment valider ?** Quels tests démontrent que la restauration fonctionne ?

Deux notions aident à définir les besoins :

- **RPO (Recovery Point Objective)** : perte maximale de données acceptable, exprimée en durée.
- **RTO (Recovery Time Objective)** : délai maximal acceptable pour rétablir le service.

{: .highlight-title}
> Exemple
>
> Une sauvegarde quotidienne peut entraîner jusqu'à environ 24 heures de perte de données si aucun autre mécanisme de protection n'est prévu. Le temps de restauration dépend notamment de la taille de la VM, du stockage et du réseau.

## À retenir

- **`vzdump`** est l'outil intégré de sauvegarde des VM et conteneurs Proxmox.
- Les sauvegardes peuvent être **manuelles ou planifiées**.
- Le mode **Snapshot** minimise généralement l'interruption des VM, mais la cohérence des applications doit être prise en compte.
- La **rétention** contrôle l'espace utilisé et l'historique disponible.
- Une sauvegarde sur le même support physique que les VM n'offre pas une protection suffisante contre une panne de ce support.
- **Une sauvegarde n'est réellement utile que si sa restauration a été testée.**

## Références

- [Documentation officielle Proxmox VE : Backup and Restore](https://pve.proxmox.com/pve-docs/chapter-vzdump.html)
