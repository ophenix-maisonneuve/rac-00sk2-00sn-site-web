---
layout: default
title: Pare-feu Proxmox
parent: Proxmox VE
nav_order: 4
---

# Gestion du pare-feu dans Proxmox VE

Proxmox VE intègre un **pare-feu distribué** permettant de contrôler les communications de l'hyperviseur, des machines virtuelles (VM) et des conteneurs (LXC). Les règles peuvent être configurées depuis l'interface Web et s'appliquer à différents niveaux de l'infrastructure.

Cette page résume les principales fonctionnalités de **Proxmox VE 9**, en distinguant le pare-feu historique `pve-firewall` (basé sur iptables) et le nouveau `proxmox-firewall` (basé sur nftables).

## 1. Comprendre les niveaux de configuration

| Niveau | Portée | Emplacement dans l'interface Web |
|---|---|---|
| **Datacenter** | Paramètres globaux et règles communes aux noeuds | **Datacenter -> Firewall** |
| **Node** | Règles propres à un hyperviseur | **noeud -> Firewall** |
| **VM / CT** | Contrôle du trafic entrant et sortant d'un invité | **VM/CT -> Firewall** |
| **VNet** | Filtrage du trafic transitant par un réseau virtuel SDN | Disponible avec le nouveau pare-feu nftables |

{: .highlight}
>Les règles d'un noeud peuvent préciser ou remplacer certaines règles globales. Les règles des VM et conteneurs concernent les communications des invités, et non directement l'accès administratif à l'hyperviseur.

## 2. Comprendre les directions du trafic

- **IN** : trafic entrant dans la zone protégée.
- **OUT** : trafic sortant de cette zone.
- **FORWARD** : trafic qui traverse une zone sans être destiné à celle-ci.

La direction est toujours interprétée **par rapport à la zone concernée**. Par exemple, une règle `IN` sur une VM contrôle les connexions qui arrivent vers cette VM.

{: .highlight}
> Les règles **FORWARD** et les règles au niveau des **VNet** nécessitent le nouveau pare-feu `proxmox-firewall` basé sur nftables. Le service historique `pve-firewall` ne les applique pas.

## 3. Activer le pare-feu

Le pare-feu est **désactivé par défaut au niveau du datacenter**. Pour le mettre en service :

1. Ouvrir **Datacenter -> Firewall -> Options**.
2. Activer le pare-feu global.
3. Vérifier les options et règles du **noeud**.
4. Pour protéger une VM, activer son pare-feu dans **VM -> Firewall -> Options** et vérifier l'option **Firewall** de son interface réseau virtuelle.
5. Ajouter les règles nécessaires, puis tester les communications.

{: .warning}
> Une configuration incorrecte peut bloquer l'accès à l'interface Web ou à SSH. Avant d'activer des politiques restrictives, prévoir un accès console et autoriser explicitement les postes d'administration.
> 
> L'activation globale ne signifie pas que toutes les interfaces de toutes les VM sont automatiquement filtrées. Les paramètres des invités et de leurs interfaces doivent également être vérifiés.

## 4. Créer des règles de filtrage

Dans la section **Firewall -> Rules** du niveau concerné, il est possible de créer des règles définissant notamment :

| Paramètre | Rôle |
|---|---|
| **Direction** | `IN` ou `OUT`, et `FORWARD` lorsque pris en charge. |
| **Action** | Autoriser (`ACCEPT`), refuser (`REJECT`) ou bloquer silencieusement (`DROP`). |
| **Source** | Adresse IP, réseau ou ensemble d'adresses d'origine. |
| **Destination** | Adresse IP ou réseau de destination. |
| **Protocol** | Protocole, par exemple TCP ou UDP. |
| **Dest. port** | Port du service concerné, par exemple 22 ou 443. |
| **Enable** | Active ou désactive la règle. |
| **Log level** | Définit le niveau de journalisation lorsque disponible. |


Une règle d'autorisation n'est utile que si elle est cohérente avec les politiques par défaut et les autres règles appliquées.

{: .highlight-title}
> Exemple
>
> Pour permettre l'administration SSH d'une VM depuis le réseau `192.168.10.0/24`, on doit créer une règle entrante autorisant le trafic **TCP vers le port 22** depuis ce réseau.


## 5. Politiques par défaut

Les options **Input Policy** et **Output Policy** déterminent le traitement des paquets qui ne correspondent à aucune règle applicable.

Les actions principales sont :

- **ACCEPT** : autoriser le trafic;
- **DROP** : bloquer sans répondre;
- **REJECT** : refuser en retournant une réponse d'erreur lorsque possible.

Une stratégie restrictive consiste à bloquer par défaut les connexions entrantes non autorisées, puis à ajouter des règles permettant uniquement les services nécessaires.

{: .warning}
> Ne pas supposer que les politiques par défaut sont identiques pour les noeuds et les VM. Vérifier les options effectives de chaque zone et les exceptions intégrées à Proxmox.

## 6. Simplifier les règles

### Security Groups

Les **groupes de sécurité** permettent de regrouper plusieurs règles réutilisables. Un groupe peut, par exemple, définir les communications autorisées pour un serveur Web et être appliqué à plusieurs VM.

### IP Aliases

Les **alias IP** associent un nom à une adresse ou à un réseau. Ils rendent les règles plus faciles à comprendre et à maintenir.

### IP Sets

Les **ensembles d'adresses IP** regroupent plusieurs adresses ou réseaux. Ils peuvent notamment servir à définir des postes d'administration autorisés ou des adresses à bloquer.

Un ensemble spécial nommé **`management`** peut être utilisé pour faciliter l'autorisation des accès administratifs aux noeuds.

### Macros

Les **macros** simplifient la création de règles pour des services courants, sans devoir préciser manuellement tous leurs paramètres.

## 7. Protéger l'accès à l'hyperviseur

Avant d'activer une politique restrictive, vérifier les accès nécessaires :

| Service | Port courant |
|---|---|
| Interface Web Proxmox | TCP **8006** |
| SSH | TCP **22** |
| Proxy SPICE | TCP **3128**, si utilisé |

Dans un cluster, d'autres communications sont indispensables au fonctionnement des noeuds. Il faut donc tenir compte des services du cluster et du stockage distribué avant de bloquer les communications internes.

Une bonne pratique consiste à limiter l'accès administratif à un réseau ou à des adresses de gestion connues plutôt qu'à autoriser toutes les sources.

## 8. Pare-feu historique et pare-feu nftables

Proxmox VE 9 documente deux implémentations :

| Implémentation | Particularités |
|---|---|
| **`pve-firewall`** | Implémentation historique fondée sur iptables. |
| **`proxmox-firewall`** | Nouvelle implémentation fondée sur nftables, offrant notamment la prise en charge des règles FORWARD et VNet. |

Les deux implémentations ne possèdent pas exactement les mêmes fonctionnalités. Avant de suivre une procédure ou d'utiliser une règle avancée, identifier le service de pare-feu effectivement utilisé sur le noeud.

Pour examiner l'état des services :

```bash
systemctl status pve-firewall
systemctl status proxmox-firewall
```

Pour consulter les règles nftables, lorsque cette implémentation est utilisée :

```bash
nft list ruleset
```

{: .warning}
> La présence d'un service ou de règles dans le système ne prouve pas à elle seule que le filtrage attendu est appliqué à la bonne interface. Il faut également effectuer des tests réseau.

## 9. Consulter les journaux et vérifier les règles

Après une modification :

1. Vérifier que le pare-feu est activé aux niveaux nécessaires.
2. Confirmer que les règles sont activées et que leur ordre est cohérent.
3. Tester une communication **autorisée**.
4. Tester une communication qui devrait être **bloquée**.
5. Examiner les journaux et les compteurs disponibles pour comprendre le résultat.

Les règles peuvent être journalisées selon les options configurées. Une journalisation trop détaillée peut toutefois générer beaucoup de messages.

## 10. Fichiers de configuration

Les configurations du pare-feu sont enregistrées dans le système de fichiers de configuration de Proxmox (`/etc/pve`), notamment :

| Fichier | Rôle |
|---|---|
| `/etc/pve/firewall/cluster.fw` | Configuration globale du datacenter. |
| `/etc/pve/nodes/NOM_DU_NOEUD/host.fw` | Configuration propre à un noeud. |
| `/etc/pve/firewall/VMID.fw` | Configuration du pare-feu d'une VM ou d'un conteneur. |

Ces fichiers sont gérés par Proxmox et peuvent être modifiés par l'interface Web. Dans un cluster, leur configuration est distribuée par le système de fichiers de cluster.

## À retenir

- Le pare-feu Proxmox peut filtrer le trafic des **noeuds** et des **VM/conteneurs**.
- Son activation doit être vérifiée à plusieurs niveaux, notamment sur les interfaces réseau des VM.
- Les règles **IN**, **OUT** et **FORWARD** s'appliquent selon la zone et l'implémentation utilisée.
- Les **Security Groups**, **IP Aliases** et **IP Sets** facilitent la gestion de règles réutilisables.
- Les fonctions avancées de filtrage **FORWARD/VNet** nécessitent l'implémentation nftables.
- Toujours tester les accès administratifs et les communications autorisées ou bloquées après une modification.

## Références

- [Documentation officielle Proxmox VE : Firewall](https://pve.proxmox.com/pve-docs/chapter-pve-firewall.html)
