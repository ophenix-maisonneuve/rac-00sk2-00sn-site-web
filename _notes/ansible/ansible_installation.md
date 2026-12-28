---
layout: default
title: Installation d'Ansible
parent: Automatisation - Ansible
nav_order: 1
published: false
---

# Installation

Ansible s'installe sur le **noeud de contrôle**, à partir duquel les opérations seront exécutées. Le support de cours utilise un serveur **Debian 13**, nommé `srv-ansible`.

Ansible repose sur **Python 3**. Plusieurs méthodes d'installation sont possibles, avec des compromis différents pour les mises à jour et la gestion des versions.

## 1. Installation depuis les dépôts Debian

Pour une installation simple et intégrée à la gestion des paquets Debian :

```bash
sudo apt update
sudo apt install --yes ansible
```

APT installe Ansible ainsi que les dépendances nécessaires. La version obtenue est celle fournie par les dépôts configurés, **pas nécessairement la toute dernière version publiée**.

Vérifier l'installation :

```bash
ansible --version
```

Cette commande affiche notamment la version d'`ansible-core` et des renseignements sur l'environnement d'exécution.

## 2. Installation avec Python et pip

Une autre possibilité consiste à installer Ansible à l'aide de **pip**, le gestionnaire de paquets Python.

Vérifier Python :

```bash
python3 --version
```

Sur Debian 13, il est préférable d'utiliser un **environnement virtuel Python** plutôt que d'installer Ansible directement dans l'environnement Python du système.

```bash
sudo apt install --yes python3-venv
python3 -m venv ~/ansible-venv
source ~/ansible-venv/bin/activate
python -m pip install ansible
```

Pour mettre à jour Ansible dans cet environnement activé :

```bash
python -m pip install --upgrade ansible
```

Les logiciels installés de cette façon ne sont pas mis à jour par les dépôts APT. L'environnement virtuel doit être entretenu séparément.


## 3. Autres possibilités

- **Installation avec `pipx`** : alternative à l'utilisation des environnements virtuels python (`venv`), voir documentation officielle [ici](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html#installing-and-upgrading-ansible-with-pipx)
- **Code de développement depuis GitHub** : permet d'explorer des fonctionnalités en développement, mais peut être instable. Ce choix n'est pas recommandé pour un environnement critique.

## 4. Vérifications après l'installation

Depuis le noeud de contrôle :

```bash
ansible --version
ansible-playbook --version
```

L'installation d'Ansible ne garantit pas encore l'accès aux noeuds gérés. Il faudra ensuite préparer la connectivité SSH, les comptes d'administration et l'inventaire.

## À retenir

- Installer Ansible sur le **noeud de contrôle**.
- **APT** convient à une installation simple, gérée par Debian.
- **pip dans un environnement virtuel** offre davantage de souplesse pour les versions.
- Les mises à jour avec pip et APT sont gérées séparément.
- Vérifier l'installation avec `ansible --version`.

## Références

- [Documentation officielle Ansible : Installing Ansible on Debian](https://docs.ansible.com/projects/ansible/latest/installation_guide/installation_distros.html#installing-ansible-on-debian)
- [Documentation officielle Ansible : Installation](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html)
