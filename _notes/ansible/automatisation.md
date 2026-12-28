---
layout: default
title: Automatisation - Ansible
nav_order: 2
published: true
---

# Automatisation avec Ansible

**Ansible** est un outil d'automatisation et de gestion de la configuration. Il permet de remplacer des interventions manuelles répétitives par des opérations exécutées de façon cohérente sur un ou plusieurs systèmes.

## 1. Gestion de la configuration

L'objectif est de faire correspondre **l'état actuel** d'un système à **l'état souhaité**. Par exemple, on peut demander à Ansible de s'assurer qu'un paquet est installé, qu'un service est démarré et qu'un fichier possède la configuration attendue.

Cette approche est particulièrement utile lorsqu'une infrastructure comprend de nombreux hôtes : elle réduit les répétitions et facilite l'application de configurations identiques.

D'autres outils poursuivent des objectifs comparables, notamment **Puppet**, **Chef** et **SaltStack**. Ansible met l'accent sur la simplicité d'utilisation.

## 2. Ansible et DevOps

Ansible s'inscrit dans une démarche **Infrastructure as Code (IaC)** : la configuration est décrite dans des fichiers plutôt que réalisée uniquement à la main.

Les opérations sont généralement organisées dans des **playbooks** écrits en **YAML**. Ces fichiers peuvent être conservés dans un dépôt **Git** afin de partager les configurations, suivre les modifications et collaborer sur une version commune.

## 3. Architecture générale

Ansible distingue deux rôles :

- **Noeud de contrôle** : machine sur laquelle Ansible est installé et depuis laquelle les commandes sont lancées. Il dispose de Python, des projets Ansible et des accès nécessaires aux systèmes distants.
- **Noeuds gérés** : systèmes sur lesquels Ansible réalise les opérations. Ils peuvent être des serveurs Linux ou Windows, des VM, des conteneurs ou des ressources infonuagiques (*cloud*).

Dans le cas courant de serveurs Linux, Ansible utilise **SSH** pour communiquer avec les noeuds gérés. Cela permet à Ansible de fonctionner en mode **sans agent** (*agentless*), c'est-à-dire qu'aucun agent Ansible permanent n'a besoin d'être installé sur ces serveurs.

## 4. Composantes principales

Ansible s'appuie sur un ensemble de composants fondamentaux qui lui permettent de fonctionner, notamment :

- **Module** : composant qui réalise une opération précise, par exemple gérer un utilisateur ou un service.
- **Inventaire** : ensemble des noeuds gérés pouvant être ciblés par une commande ad hoc ou un playbook.
- **Commande ad hoc** : invocation ponctuelle d'un module sur un ou plusieurs hôtes.
- **Playbook** : description structurée d'une série de tâches à exécuter.
- **Collection** : ensemble distribué de modules, greffons (*plugins*) et rôles, généralement organisé autour d'un domaine fonctionnel.

## 5. Versions et distribution d'Ansible

Il faut distinguer :

- **`ansible-core`** : moteur d'exécution, commandes et composants fondamentaux;
- **`ansible`** : paquet communautaire comprenant `ansible-core` et un ensemble de collections.

Cette séparation permet aux collections d'évoluer indépendamment du moteur. Il est donc possible de rencontrer des numéros de version différents pour le paquet communautaire, `ansible-core` et les collections installées.

Les publications régulières apportent des corrections et de nouvelles fonctionnalités. Il faut tenir compte des versions lors de l'utilisation de la documentation et des modules.

## À retenir

- Ansible automatise la gestion de l'**état souhaité** des systèmes.
- Il peut administrer de nombreux hôtes à partir d'un **noeud de contrôle**.
- Les **modules** exécutent les opérations et les **playbooks YAML** les organisent.
- **Git** facilite le partage et le suivi des configurations.
- `ansible-core`, le paquet communautaire et les collections sont des composants distincts.

## Références

- [Documentation officielle Ansible : Introduction](https://docs.ansible.com/projects/ansible/latest/getting_started/introduction.html)