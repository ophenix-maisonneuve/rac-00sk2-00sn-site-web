---
title: Gestion du réseau
parent: Gestion de l'hôte Proxmox VE
layout: default
nav_order: 2
---

# Gestion du réseau dans Proxmox VE

Proxmox VE s'appuie sur les mécanismes réseau de Linux pour connecter l'hyperviseur, les machines virtuelles (VM) et les conteneurs (LXC). La configuration la plus courante repose sur un **bridge Linux**, qui agit comme un commutateur virtuel (*virtual switch*)

Cette page présente les principaux concepts et opérations de gestion du réseau sous Proxmox VE 9.

## 1. Comprendre les interfaces réseau

| Élément | Rôle |
|---|---|
| Interface physique (`eno1`, `enp3s0`, etc.) | Connecte le serveur au réseau physique. |
| Bridge (`vmbr0`, `vmbr1`, etc.) | Relie des interfaces virtuelles entre elles et, éventuellement, au réseau physique. |
| Interface virtuelle d'une VM | Carte réseau émulée ou paravirtualisée, connectée à un bridge. |
| VLAN | Sépare logiquement plusieurs réseaux sur une même infrastructure physique. |
| Bond | Regroupe plusieurs interfaces physiques pour la redondance ou certaines formes de répartition du trafic. |

Un bridge **sans interface physique** peut servir à créer un réseau interne entre des VM. Un bridge associé à une carte physique permet généralement aux VM d'accéder au réseau auquel cette carte est connectée.

## 2. Configuration réseau par défaut

Lors de l'installation, Proxmox VE configure généralement un bridge `vmbr0` relié à une interface physique. L'adresse IP de gestion de l'hyperviseur est alors attribuée au **bridge**, plutôt qu'à la carte physique elle-même.

Exemple simplifié de `/etc/network/interfaces` :

```text
iface eno1 inet manual

auto vmbr0
iface vmbr0 inet static
    address 192.168.10.10/24
    gateway 192.168.10.1
    bridge-ports eno1
    bridge-stp off
    bridge-fd 0
```

Dans cet exemple :

- `eno1` est l'interface physique reliée au réseau.
- `vmbr0` est le bridge utilisé pour la gestion et, potentiellement, les VM.
- `bridge-ports eno1` associe la carte physique au bridge.
- `bridge-stp off` désactive le protocole Spanning Tree sur ce bridge.
- `bridge-fd 0` configure le délai de transfert du bridge à zéro.

Les adresses sont fictives et doivent être adaptées à l'environnement.

## 3. Configurer le réseau depuis l'interface Web

1. Sélectionner le **nœud Proxmox**.
2. Ouvrir **System -> Network**.
3. Examiner les interfaces physiques et les bridges existants.
4. Utiliser **Create -> Linux Bridge** pour ajouter un bridge, au besoin.
5. Définir son nom, ses ports physiques éventuels et ses paramètres IP si nécessaire.
6. Enregistrer les modifications, puis utiliser **Apply Configuration** pour les appliquer.

> **Attention :** une erreur dans l'adresse IP, la passerelle ou le bridge de gestion peut couper l'accès à l'interface Web et à SSH. Pour les modifications importantes, conserver un accès à la console locale ou à la console de l'hyperviseur sous-jacent.

## 4. Créer un réseau interne pour les VM

Un réseau isolé peut être créé en ajoutant un bridge **sans port physique**.

Exemple :

```text
auto vmbr1
iface vmbr1 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0
```

Les VM connectées à `vmbr1` peuvent communiquer entre elles si leurs paramètres IP sont compatibles. Elles n'ont pas automatiquement accès au réseau physique ou à Internet.

Pour fournir cet accès, il faut prévoir une solution de routage ou de NAT, par exemple à l'aide d'une VM routeur ou d'une configuration adaptée sur l'hôte.

## 5. Associer une VM à un réseau

1. Sélectionner la VM dans l'interface Web.
2. Ouvrir **Hardware**.
3. Ajouter ou modifier une interface **Network Device**.
4. Choisir le **Bridge** approprié (`vmbr0`, `vmbr1`, etc.).
5. Privilégier le modèle **VirtIO (paravirtualized)** lorsque le système invité le prend en charge.
6. Configurer l'adressage IP à l'intérieur du système invité, sauf si un service DHCP est disponible.

Le choix du bridge détermine le réseau auquel la VM est connectée. Il ne configure pas automatiquement son adresse IP.

## 6. Comprendre les VLAN

Les **VLAN (IEEE 802.1Q)** permettent de transporter plusieurs réseaux logiques sur une infrastructure physique commune.

Deux approches courantes sont possibles :

- **Bridge compatible VLAN (VLAN-aware)** : un même bridge transporte plusieurs VLAN, et un identifiant VLAN peut être défini sur la carte réseau de chaque VM.
- **Interfaces VLAN dédiées** : une interface VLAN Linux est créée pour un VLAN précis et peut être associée à un bridge distinct.

Dans l'interface Web, on peut activer **VLAN aware** sur un bridge, puis définir le champ **VLAN Tag** sur l'interface réseau d'une VM.

> Le commutateur physique doit également être configuré pour transporter les VLAN concernés. Activer les VLAN dans Proxmox ne suffit pas si le port réseau physique ne les autorise pas.

## 7. Autres configurations possibles

### Routage

Dans une configuration routée, les VM utilisent un réseau IP distinct, et un routeur assure le transfert entre ce réseau et les autres. Cela peut être utile lorsque les VM ne doivent pas partager directement le domaine de diffusion du réseau physique.

### NAT (masquerading)

Le NAT permet à des VM utilisant des adresses privées de communiquer vers d'autres réseaux en utilisant une adresse de sortie, souvent celle de l'hyperviseur ou d'un routeur. Il nécessite une configuration du routage IP et de règles de traduction d'adresses.

### Bonding

Un **Linux Bond** combine plusieurs interfaces physiques. Selon le mode choisi, il peut améliorer la disponibilité du lien ou répartir certains flux. Des modes comme **802.3ad (LACP)** nécessitent une configuration compatible sur le commutateur.

## 8. Vérifier la configuration réseau

Depuis le terminal de Proxmox :

```bash
ip address
ip link
ip route
```

Ces commandes permettent de vérifier les adresses, l'état des interfaces et les routes.

Pour examiner les bridges :

```bash
bridge link
bridge vlan show
```

Pour tester la connectivité :

```bash
ping -c 4 192.168.10.1
```

Il est aussi pertinent de vérifier :

- L'accès à l'interface Web de Proxmox depuis le poste d'administration.
- La communication entre les VM qui doivent se joindre.
- L'accès à la passerelle et, si nécessaire, à Internet.
- La résolution DNS depuis l'hyperviseur et les VM.
- L'isolation des réseaux qui ne doivent pas communiquer.

## À retenir

- Les **bridges Linux** constituent la base du réseau des VM sous Proxmox.
- L'adresse de gestion est généralement configurée sur `vmbr0`.
- Un bridge sans interface physique permet de créer un réseau interne.
- Les **VLAN** servent à segmenter les réseaux; leur configuration doit être cohérente avec les commutateurs physiques.
- Le **routage** et le **NAT** sont des mécanismes distincts du bridging.
- Toute modification du réseau de gestion doit être effectuée avec prudence pour éviter de perdre l'accès à l'hyperviseur.

## Références

- [Documentation officielle Proxmox VE : Network Configuration](https://pve.proxmox.com/pve-docs/chapter-sysadmin.html#sysadmin_network_configuration)
