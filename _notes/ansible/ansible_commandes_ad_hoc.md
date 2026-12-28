---
layout: default
title: Commandes ad hoc
parent: Automatisation - Ansible
nav_order: 5
published: false
---

# Commandes ad hoc avec Ansible

Les **commandes ad hoc** permettent d'exécuter rapidement une tâche sur un ou plusieurs noeuds gérés, sans rédiger de *playbook*. Elles sont particulièrement utiles pour vérifier l'état des serveurs, effectuer une intervention ponctuelle ou tester un module avant de l'intégrer à une automatisation plus complète.

Contrairement à un *playbook*, une commande ad hoc n'est pas conservée sous forme de procédure réutilisable. Pour une configuration répétée ou comportant plusieurs étapes, on privilégie généralement un *playbook*.

## 1. Prérequis

Avant d'utiliser les commandes ad hoc, il faut :

- disposer d'un **noeud de contrôle** sur lequel Ansible est installé ;
- disposer d'un **inventaire** décrivant les noeuds gérés ;
- pouvoir établir une connexion SSH vers les noeuds Linux ;
- utiliser un compte possédant les permissions nécessaires, éventuellement avec une élévation de privilèges.

Par exemple, un fichier `inventory.ini` pourrait contenir :

```ini
[debian]
srv01
srv02

[almalinux]
srv03
srv04

[web]
srv01
srv03
```

Un hôte peut appartenir à plusieurs groupes. L'option `-i` permet de choisir explicitement l'inventaire :

```bash
ansible-inventory -i inventory.ini --graph
```

## 2. Syntaxe générale

```bash
ansible <cibles> -i <inventaire> -m <module> -a "<arguments>"
```

| Élément | Rôle |
|---|---|
| `ansible` | Exécute une tâche ad hoc. |
| `<cibles>` | Sélectionne un hôte, un groupe ou un ensemble d'hôtes de l'inventaire. |
| `-i` | Indique l'inventaire à utiliser. |
| `-m` | Désigne le module Ansible. |
| `-a` | Transmet les arguments au module. |

Par exemple :

```bash
ansible web -i inventory.ini -m ansible.builtin.ping
```

Cette commande vérifie qu'Ansible peut communiquer avec les machines du groupe `web` et y exécuter son module. **Il ne s'agit pas d'un ping ICMP** : ce test vérifie notamment la connexion et la capacité d'exécuter du Python sur les hôtes concernés.

### Choisir les hôtes

```bash
ansible all -i inventory.ini -m ansible.builtin.ping
ansible srv01 -i inventory.ini -m ansible.builtin.ping
ansible debian -i inventory.ini -m ansible.builtin.ping
ansible 'srv01:srv03' -i inventory.ini -m ansible.builtin.ping
```

Le mot-clé `all` cible tous les hôtes de l'inventaire. Un groupe ou un nom d'hôte permet de limiter l'intervention. Les motifs plus complexes permettent notamment de combiner des groupes.

## 3. Exécuter des commandes sur les hôtes

### Le module `ansible.builtin.command`

Le module `command` exécute une commande **sans passer par un interpréteur de commandes (*shell*)**. C'est le module utilisé par défaut lorsque `-m` est omis.

```bash
ansible all -i inventory.ini -m ansible.builtin.command -a "uptime"
ansible all -i inventory.ini -a "date"
ansible all -i inventory.ini -a "free -h"
ansible all -i inventory.ini -a "df -h"
```

Ce module ne prend pas en charge les opérateurs du shell, comme `|`, `>`, `&&` ou les substitutions de commandes.

### Le module `ansible.builtin.shell`

Le module `shell` exécute la commande à l'aide d'un shell sur l'hôte distant. Il permet notamment d'utiliser les tubes et les redirections :

```bash
ansible all -i inventory.ini -m ansible.builtin.shell -a "df -h | grep /dev/"
```

On privilégie `command` lorsqu'aucune fonctionnalité du shell n'est nécessaire. Le module `shell` doit être utilisé avec prudence lorsque les arguments proviennent de variables ou d'entrées non fiables.

### Le module `ansible.builtin.raw`

Le module `raw` envoie une commande directement par la connexion distante, sans nécessiter Python sur le noeud géré. Il sert surtout à préparer un système minimal qui ne peut pas encore exécuter les modules Ansible habituels.

```bash
ansible srv01 -i inventory.ini -m ansible.builtin.raw -a "uname -a"
```

**À retenir :** pour une opération d'administration courante, il est préférable d'utiliser un module spécialisé plutôt que de reproduire une commande Linux avec `shell`.

## 4. Utiliser les modules Ansible

Les modules permettent généralement de décrire **l'état souhaité** plutôt que la suite de commandes à exécuter. Lorsqu'un module prend en charge l'idempotence, une nouvelle exécution ne modifie pas inutilement un système déjà conforme.

### Recueillir des informations

```bash
ansible all -i inventory.ini -m ansible.builtin.setup
ansible all -i inventory.ini -m ansible.builtin.setup -a "filter=ansible_distribution*"
```

Le module `setup` collecte les *facts*, soit des renseignements sur les systèmes gérés : distribution, interfaces réseau, mémoire, processeur, etc.

### Gérer les fichiers et les répertoires

Créer un répertoire :

```bash
ansible web -i inventory.ini -m ansible.builtin.file -a "path=/opt/site state=directory mode=0755" --become
```

Copier un fichier depuis le noeud de contrôle :

```bash
ansible web -i inventory.ini -m ansible.builtin.copy -a "src=./index.html dest=/opt/site/index.html mode=0644" --become
```

Les modules `file` et `copy` permettent aussi de gérer les permissions et la propriété des fichiers.

### Installer des paquets

Sur Debian :

```bash
ansible debian -i inventory.ini -m ansible.builtin.apt -a "name=nginx state=present update_cache=yes" --become
```

Sur AlmaLinux :

```bash
ansible almalinux -i inventory.ini -m ansible.builtin.dnf -a "name=httpd state=present" --become
```

La séparation par groupes évite d'appliquer un gestionnaire de paquets inapproprié à certains hôtes.

### Administrer les services

```bash
ansible debian -i inventory.ini -m ansible.builtin.service -a "name=nginx state=started enabled=yes" --become
ansible almalinux -i inventory.ini -m ansible.builtin.service -a "name=httpd state=started enabled=yes" --become
```

- `state=started` : s'assurer que le service fonctionne ;
- `state=stopped` : s'assurer qu'il est arrêté ;
- `state=restarted` : redémarrer le service ;
- `enabled=yes` : activer son démarrage automatique.

### Gérer les utilisateurs et les groupes

```bash
ansible all -i inventory.ini -m ansible.builtin.group -a "name=developers state=present" --become
ansible all -i inventory.ini -m ansible.builtin.user -a "name=alice state=present groups=developers append=yes" --become
```

L'option `append=yes` évite de remplacer les autres groupes supplémentaires de l'utilisateur.

### Redémarrer un serveur

```bash
ansible srv01 -i inventory.ini -m ansible.builtin.reboot -a "reboot_timeout=300" --become
```

Le module `reboot` est préférable à une commande brute de redémarrage : il attend notamment que l'hôte redevienne accessible.

## 5. Élévation des privilèges

Les connexions Ansible utilisent normalement les droits du compte distant. Pour une tâche nécessitant des privilèges administratifs, on ajoute `--become` :

```bash
ansible debian -i inventory.ini -m ansible.builtin.apt -a "name=curl state=present" --become
```

Si un mot de passe d'élévation de privilèges est nécessaire :

```bash
ansible debian -i inventory.ini -m ansible.builtin.apt -a "name=curl state=present" --become --ask-become-pass
```

L'option courte `-K` est équivalente à `--ask-become-pass`. Il faut que le compte distant soit autorisé à utiliser la méthode d'élévation configurée, généralement `sudo`.

## 6. Prévisualiser les changements

L'option `--check` (ou `-C`) demande à Ansible de simuler les changements **pour les modules qui prennent en charge ce mode** :

```bash
ansible web -i inventory.ini -m ansible.builtin.file -a "path=/opt/site state=directory mode=0755" --become --check
```

Le mode `--diff` peut montrer les différences avant/après pour les modules compatibles, notamment lors de modifications de fichiers :

```bash
ansible web -i inventory.ini -m ansible.builtin.copy -a "src=./index.html dest=/opt/site/index.html mode=0644" --become --check --diff
```

**Attention :** le mode de vérification n'est pas une simulation universelle. Les modules qui ne le prennent pas en charge peuvent être ignorés ou ne pas fournir de résultat utile. C'est notamment une limite fréquente avec `command` et `shell`.

## 7. Interpréter les résultats

Les sorties d'Ansible permettent de distinguer plusieurs situations :

| Résultat | Signification |
|---|---|
| `SUCCESS` / `ok` | La tâche a réussi, sans nécessairement modifier l'hôte. |
| `CHANGED` / `changed` | Ansible indique qu'un changement a été effectué. |
| `FAILED` | L'exécution du module a échoué. |
| `UNREACHABLE` | Ansible n'a pas réussi à joindre l'hôte. |
| `SKIPPED` | La tâche n'a pas été exécutée, par exemple à cause du mode de vérification. |

Un module comme `command` peut signaler un changement même lorsqu'il ne modifie rien. Le résultat doit donc toujours être interprété selon le module utilisé.

## 8. Consulter la documentation des modules

Pour rechercher un module et consulter ses paramètres :

```bash
ansible-doc -l
ansible-doc ansible.builtin.file
ansible-doc ansible.builtin.apt
```

Il est recommandé d'utiliser le **nom pleinement qualifié** du module (*Fully Qualified Collection Name*, ou FQCN), par exemple `ansible.builtin.copy`, afin de rendre explicite le module utilisé.

## 9. Quand passer aux playbooks ?

Les commandes ad hoc sont adaptées à des tâches simples et ponctuelles : vérifier l'espace disque, démarrer un service ou tester une configuration. Dès qu'une intervention exige **plusieurs étapes, une exécution répétable, des conditions ou une documentation durable**, un *playbook* YAML devient généralement plus approprié.

## Références

- Ansible Community Documentation, [Introduction to ad hoc commands](https://docs.ansible.com/ansible/latest/command_guide/intro_adhoc.html).
- Ansible Community Documentation, [How to build your inventory](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html).
- Ansible Community Documentation, [Validating tasks: check mode and diff mode](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html).
