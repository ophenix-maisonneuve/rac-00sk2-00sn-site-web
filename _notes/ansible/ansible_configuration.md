---
layout: default
title: Configuration d'Ansible
parent: Automatisation - Ansible
nav_order: 2
published: false
---

# Configuration

Avant d'automatiser des tâches, le **noeud de contrôle** doit pouvoir identifier et joindre les **noeuds gérés**. La configuration comprend les comptes utilisateurs, SSH, les privilèges administratifs, l'inventaire et le fichier `ansible.cfg`.

## 1. Environnement de travail

Les étapes de configuration qui suivent assument un environnement Ansible composé des serveurs suivants à titre d'exemple: 

| Hôte | Système | Rôle |
|---|---|---|
| `srv-ansible` | Debian | noeud de contrôle |
| `srv01` et `srv02` | Debian 13 (Trixie) | noeuds gérés |
| `srv03` et `srv04` | AlmaLinux 10 | noeuds gérés |

Le noeud de contrôle doit pouvoir résoudre les noms et joindre les serveurs distants.

## 2. Préparer un compte d'administration

Pour simplifier la gestion, on peut utiliser un compte dédié nommé `ansible` sur les hôtes concernés :

```bash
sudo useradd --create-home --shell /bin/bash ansible
sudo passwd ansible
```

Les tâches d'administration, comme l'installation de logiciels ou la modification de fichiers système, nécessitent une **élévation de privilèges**. Ansible utilise généralement `become` avec `sudo`. Le mot de passe devant être utilisé pour l'élévation de privilèges peut être fourni à Ansible avec le commutateur `--ask-become-pass` (`-K`), ou alors en utilisant la variable `ansible_become_pass`

Dans un environnement de laboratoire (c'est-à-dire pas en production), on peut autoriser des opérations sudo sans mot de passe en effectuant l'opération suivante sur chacun des noeuds gérés:

```bash
sudo echo "ansible ALL=(ALL) NOPASSWD:ALL" | sudo tee --append 	/etc/sudoers.d/ansible
```

{: .warning}
> **`NOPASSWD:ALL` accorde des privilèges très étendus** et n'est donc pas recommandé dans un environnement de production sécurisé.

## 3. Préparer l'accès SSH

Sur les noeuds Linux gérés, installer et activer le serveur SSH si nécessaire.

**Debian :**

```bash
sudo apt install openssh-server
sudo systemctl enable --now ssh
```

**AlmaLinux :**

```bash
sudo dnf install openssh-server
sudo systemctl enable --now sshd
```

Vérifier que le noeud de contrôle peut se connecter aux hôtes gérés et que les règles de pare-feu autorisent les communications nécessaires.

### Authentification par clé

Depuis le compte utilisé pour exécuter Ansible sur `srv-ansible` :

```bash
ssh-keygen -t ed25519
```

Copier la **clé publique** sur chaque noeud géré :

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub ansible@srv01
```

Répéter pour `srv02`, `srv03` et `srv04`, puis tester :

```bash
ssh ansible@srv01
```

Si une phrase de passe protège la clé privée, l'utilitaire **`ssh-agent`** permet de la déverrouiller une fois pour plusieurs connexions :

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

L'authentification SSH par mot de passe reste possible avec l'option Ansible `--ask-pass` (`-k`). Ne désactiver cette méthode qu'après avoir vérifié le fonctionnement des clés et conservé un accès de récupération.


## 4. Créer un projet et un inventaire

L'inventaire définit les hôtes et les groupes ciblés. Il est généralement préférable de conserver **un inventaire par projet** plutôt que de tout placer dans un inventaire global.

Sur le noeud de contrôle, avec le compte qui exécute Ansible :

```bash
mkdir -p ~/projet
cd ~/projet
```

Créer un fichier d'inventaire `hosts` (les adresses utilisées sont des exemples, il faudra les ajuster):

```ini
[web]
srv01 ansible_host=192.168.100.10
srv02 ansible_host=192.168.100.11

[bd]
srv03 ansible_host=192.168.100.12
srv04 ansible_host=192.168.100.13
```

Pour définir le nom d'hôte d'un serveur, utiliser par exemple :

```bash
sudo hostnamectl set-hostname srv01
```

{: .highlight}
> La variable `ansible_host` n'est nécessaire que si le nom utilisé ne peut pas être résolu dynamiquement par une requête DNS ou une entrée dans le fichier `/etc/hosts`. En l'absence de DNS, on peut donc ajouter des correspondances dans `/etc/hosts` sur les machines concernées.
>
>Exemple de structure :
>
>```text
>192.168.100.10 srv-ansible
>192.168.100.11 srv01
>192.168.100.12 srv02
>192.168.100.13 srv03
>192.168.100.14 srv04
>```
>


## 5. Configurer ansible.cfg

Le fichier **`ansible.cfg`** définit des paramètres par défaut, ce qui évite de répéter les mêmes options dans chaque commande.

Ansible recherche sa configuration dans cet ordre :

1. Le chemin défini par la variable d'environnement `ANSIBLE_CONFIG`.
2. `./ansible.cfg` dans le répertoire courant, lorsque ce chemin est accepté.
3. `~/.ansible.cfg` dans le répertoire personnel.
4. `/etc/ansible/ansible.cfg`.

Exemple minimal dans `~/projet/ansible.cfg` :

```ini
[defaults]
inventory = ./hosts
remote_user = ansible
```

Placer `ansible.cfg` dans le projet permet de versionner la configuration avec les playbooks. Éviter de stocker des mots de passe ou d'autres secrets en clair dans Git.

## 6. Tester la configuration

Depuis le répertoire du projet :

Afficher les hôtes :

```bash
ansible all --list-hosts
ansible-inventory --graph
```

Tester la connexion et l'exécution d'un module :

```bash
ansible all -m ansible.builtin.ping
```

Le résultat attendu pour un hôte joignable contient notamment `"ping": "pong"`. **Il s'agit d'un test Ansible, pas d'un ping ICMP.**

Limiter l'exécution à un groupe ou à un hôte :

```bash
ansible web -m ansible.builtin.ping
ansible srv01 -m ansible.builtin.ping
```

Recueillir des informations système (*facts*) :

```bash
ansible srv01 -m ansible.builtin.setup
```

Filtrer les résultats :

```bash
ansible srv01 -m ansible.builtin.setup -a 'filter=ansible_distribution_release'
```

## 7. Vérifications finales

- Le noeud de contrôle dispose d'Ansible.
- Les noms des hôtes sont correctement résolus.
- Les connexions SSH fonctionnent avec le compte prévu.
- L'élévation de privilèges fonctionne pour les tâches qui l'exigent.
- L'inventaire contient les bons hôtes et groupes.
- `ansible.builtin.ping` réussit sur tous les noeuds gérés.

## À retenir

- **SSH** permet généralement à Ansible d'administrer les hôtes Linux.
- Un compte dédié facilite la gestion, mais ses privilèges doivent être contrôlés.
- L'**inventaire** définit les machines et groupes ciblés.
- **`ansible.cfg`** centralise les paramètres du projet.
- Tester la connectivité avant de passer aux commandes ad hoc et aux playbooks.

## Références

- [Documentation officielle Ansible : Connection Method and Details](https://docs.ansible.com/projects/ansible/latest/inventory_guide/connection_details.html)
- [Documentation officielle Ansible : Ansible Configuration Settings](https://docs.ansible.com/projects/ansible/latest/reference_appendices/config.html)
