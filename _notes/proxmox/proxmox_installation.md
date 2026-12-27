---
layout: default
title: Installation de Proxmox VE
parent: Proxmox VE
nav_order: 1
---

# Installation de Proxmox VE

Cette page résume les principales étapes d'une installation de **Proxmox Virtual Environment (VE)** à partir de l'image ISO officielle. Cette méthode installe Debian GNU/Linux et les composants de Proxmox VE sur le serveur.

{: .warning}
> L'installation efface les données présentes sur les disques sélectionnés. Sauvegardez toute donnée importante avant de commencer.

## 1. Vérifier les prérequis

Pour un environnement de production, les paramètres matériels recommandés sont :

- Un processeur 64 bits compatible avec la virtualisation matérielle (Intel VT-x ou AMD-V sur x86).
- Au moins **2 Go de RAM pour Proxmox VE**, en plus de la mémoire nécessaire aux machines virtuelles. ZFS et Ceph demandent davantage de mémoire.
- Un stockage fiable et suffisamment rapide, idéalement sur SSD, avec une stratégie de redondance adaptée.
- Une interface réseau, idéalement avec une adresse IP de gestion fixe.
- L'accès aux paramètres BIOS/UEFI pour vérifier l'activation de la virtualisation matérielle.

{: .highlight}
> L'environnement Proxmox VE peut s'exécuter sur un serveur bien moindre et même à l'intérieur d'une autre machine virtuelle pour des environnement d'évaluation, de tests ou toute autre configuration qui n'est pas destinée à la production.

## 2. Télécharger l'image ISO

1. Accéder à la [page officielle de téléchargement de Proxmox VE](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso).
2. Télécharger l'image ISO de la version souhaitée.
3. Préparer une clé USB amorçable ou monter directement l'ISO dans le lecteur virtuel si l'installation est effectuée dans une VM.

Sous Windows, **balenaEtcher** peut écrire l'image sur une clé USB. Avec **Rufus**, choisir le mode **DD**. Sous Linux, il est possible d'utiliser `dd` après avoir identifié avec certitude le périphérique USB à l'aide de `lsblk`.

## 3. Démarrer l'installateur

1. Démarrer le serveur à partir du support d'installation.
2. Dans le menu de démarrage, choisir l'installation graphique de Proxmox VE (*Install Proxmox VE (Graphical)*), si disponible.
3. Lire et accepter la licence pour poursuivre.

## 4. Choisir le disque et le système de fichiers

1. Sélectionner le ou les disques destinés à l'installation.
2. Examiner les options de stockage proposées par l'installateur.
3. Choisir un système de fichiers adapté aux besoins : **ext4**, **XFS** ou **ZFS**, par exemple.
4. Au besoin, utiliser les options avancées pour ajuster le partitionnement et la disposition du stockage.

{: .highlight}
> ZFS offre notamment des fonctions d'intégrité et de redondance selon la configuration retenue, mais nécessite des ressources supplémentaires. Le choix du système de fichiers doit tenir compte du matériel disponible et des objectifs de l'infrastructure.

## 5. Configurer les paramètres régionaux et administratifs

1. Choisir le pays, le fuseau horaire et la disposition du clavier.
2. Définir un mot de passe robuste pour le compte `root`.
3. Fournir une adresse courriel administrative valide pour recevoir les notifications importantes.

## 6. Configurer le réseau de gestion

1. Sélectionner l'interface réseau utilisée pour administrer l'hyperviseur.
2. Définir un **nom d'hôte pleinement qualifié (FQDN)**, par exemple `pve01.lab.example`.
3. Configurer l'adresse IP, le masque ou préfixe réseau, la passerelle et le serveur DNS.
4. Vérifier que les paramètres correspondent au réseau où le serveur sera utilisé.

Pour un hyperviseur, une adresse de gestion stable est recommandée. Le FQDN doit pouvoir être résolu correctement.

## 7. Vérifier et lancer l'installation

1. Relire le résumé de configuration : disque cible, système de fichiers, réseau et paramètres administratifs.
2. Confirmer l'installation.
3. Attendre la copie des fichiers et la configuration du système.
4. Redémarrer le serveur lorsque l'installateur le demande, puis retirer le support d'installation au besoin.

## 8. Accéder à l'interface Web

Depuis un autre poste du réseau, ouvrir un navigateur et accéder à :

`https://ADRESSE_IP_DU_PROXMOX:8006`

Se connecter avec :

- **Utilisateur :** `root`
- **Domaine d'authentification :** `Linux PAM standard authentication`
- **Mot de passe :** celui défini pendant l'installation.

Le navigateur peut signaler un certificat TLS non reconnu, car l'installation utilise initialement un certificat qui n'est pas nécessairement approuvé par le navigateur.

## 9. Effectuer les premières vérifications

Une fois connecté à l'interface Web :

- Vérifier que le nœud Proxmox est accessible et que son état est normal.
- Vérifier la configuration réseau et la résolution DNS.
- Examiner les stockages disponibles et leurs types de contenu autorisés.
- Vérifier les dépôts de paquets adaptés à l'abonnement utilisé et appliquer les mises à jour nécessaires.
- Vérifier l'heure du système et la synchronisation temporelle.
- Prévoir les mesures de sécurité, la gestion des accès et les sauvegardes avant de déployer des services importants.

Ces opérations relèvent de la **configuration initiale après installation** et ne sont pas toutes réalisées par l'installateur.

## Références

- [Documentation officielle Proxmox VE : Installing Proxmox VE](https://pve.proxmox.com/pve-docs/chapter-pve-installation.html)
