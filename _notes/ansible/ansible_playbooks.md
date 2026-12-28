---
layout: default
title: Playbooks
parent: Automatisation - Ansible
nav_order: 6
---

# Manuels de jeux (*playbooks*) avec Ansible

Un **manuel de jeux** (*playbook*) est un fichier YAML qui décrit une série d'opérations à réaliser sur des hôtes gérés. Contrairement aux commandes ad hoc, il permet de **conserver, réutiliser et versionner** une procédure d'administration. Il est particulièrement adapté au déploiement de services et à la gestion répétable de leur configuration.

## 1. Prérequis et principe de fonctionnement

Avant d'exécuter un playbook, il faut disposer d'un noeud de contrôle Ansible, d'un inventaire, d'une connectivité SSH et des permissions nécessaires sur les noeuds gérés.

Un playbook contient **un ou plusieurs jeux** (*plays*). Chaque jeu associe un groupe d'hôtes à une **liste ordonnée de tâches**. Chaque tâche appelle généralement un module Ansible avec ses paramètres. Les tâches sont exécutées dans l'ordre de déclaration, normalement sur tous les hôtes ciblés avant de passer à la tâche suivante.

Exemple d'inventaire `hosts` :

```ini
[srvweb]
srv01
srv02
```

## 2. Structure d'un playbook

Voici un exemple minimal pour installer et démarrer Nginx sur des hôtes Debian :

```yaml
---
- name: Configuration d'un serveur Web
  hosts: srvweb
  become: true
  tasks:
    - name: Installer Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Démarrer et activer Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

| Directive | Rôle |
|---|---|
| `name` | Décrit le jeu ou la tâche dans la sortie d'Ansible. |
| `hosts` | Sélectionne les hôtes ou groupes de l'inventaire. |
| `become` | Active l'élévation des privilèges, généralement avec `sudo`. |
| `remote_user` | Précise le compte utilisé pour la connexion distante. |
| `gather_facts` | Active ou désactive la collecte initiale des informations système. |
| `tasks` | Contient la liste des tâches du jeu. |

On peut aussi définir `become` pour une seule tâche plutôt que pour tout le jeu. Par défaut, Ansible collecte les faits au début de chaque jeu.

## 3. Rappels sur la syntaxe YAML

Les playbooks sont écrits en **YAML**, avec l'extension `.yml` ou `.yaml`.

- L'indentation est significative : on utilise habituellement **deux espaces**, sans tabulations.
- `-` introduit un élément d'une liste, par exemple un jeu ou une tâche.
- `clé: valeur` définit une entrée de dictionnaire.
- `#` commence un commentaire.
- `---` marque traditionnellement le début du document.
- Les valeurs booléennes s'écrivent de préférence `true` et `false`.
- Les permissions de fichiers, par exemple `'0644'`, doivent être écrites comme chaînes.

Exemple de liste et de dictionnaire :

```yaml
paquets:
  - git
  - curl
  - htop

serveur:
  nom: srv01
  port: 80
```

Pour conserver les sauts de ligne d'une chaîne, YAML propose `|`. Avec `>`, les lignes sont généralement repliées en une seule chaîne.

## 4. Exécuter un playbook

La commande `ansible-playbook` lit le fichier YAML et exécute les jeux qu'il contient :

```bash
ansible-playbook -i ./hosts serveurweb.yaml
```

Options utiles :

| Option | Utilité |
|---|---|
| `-i ./hosts` | Choisir l'inventaire. |
| `--limit srv01` | Limiter l'exécution à un hôte. |
| `--become` | Demander une élévation de privilèges. |
| `-K` | Demander le mot de passe d'élévation, si nécessaire. |
| `-v` ou `-vv` | Augmenter le niveau de détails. |
| `--syntax-check` | Vérifier la syntaxe sans exécuter les tâches. |
| `--list-hosts` | Afficher les hôtes ciblés. |
| `--list-tasks` | Afficher les tâches statiquement identifiables. |
| `--check` | Simuler les modifications prises en charge. |
| `--diff` | Afficher les différences pour les modules compatibles. |

## 5. Modules et tâches

Une tâche possède habituellement un nom, un module et des paramètres. Il est recommandé d'utiliser le **nom pleinement qualifié** du module (*FQCN*), par exemple `ansible.builtin.copy`.

Quelques modules courants :

| Module | Utilisation |
|---|---|
| `ansible.builtin.apt` | Gérer les paquets Debian. |
| `ansible.builtin.dnf` | Gérer les paquets AlmaLinux/RHEL. |
| `ansible.builtin.package` | Gérer des paquets avec le gestionnaire approprié. |
| `ansible.builtin.service` | Gérer les services. |
| `ansible.builtin.copy` | Copier des fichiers depuis le noeud de contrôle. |
| `ansible.builtin.file` | Gérer fichiers, répertoires et liens. |
| `ansible.builtin.template` | Générer des fichiers avec Jinja2. |
| `ansible.builtin.debug` | Afficher des valeurs ou messages. |
| `ansible.builtin.stat` | Examiner les propriétés d'un fichier. |
| `ansible.builtin.reboot` | Redémarrer un hôte et attendre son retour. |

Consulter la documentation d'un module :

```bash
ansible-doc ansible.builtin.template
ansible-doc -l
```

### État souhaité et idempotence

Les modules déclaratifs cherchent à atteindre un **état souhaité** : `state: present` assure qu'un paquet est installé; `state: started` assure qu'un service fonctionne. Si cet état est déjà atteint, un module idempotent ne modifie rien.

Cette propriété n'est toutefois **pas garantie pour tous les modules** : une tâche `command` ou `shell`, ou un redémarrage forcé, peut être exécutée à chaque passage.

## 6. Variables et modèles

Les variables permettent de personnaliser les tâches selon les hôtes ou les besoins.

```yaml
---
- name: Démonstration des variables
  hosts: srvweb
  vars:
    utilisateur: tux
    repertoire: /home/tux
  tasks:
    - name: Afficher les valeurs
      ansible.builtin.debug:
        msg: "Utilisateur : {{ utilisateur }}, répertoire : {{ repertoire }}"
```

La syntaxe `{{ variable }}` est utilisée pour insérer une valeur dans un argument ou un modèle Jinja2. Dans une condition `when`, on écrit directement l'expression, sans `{{ }}`.

On peut aussi placer les variables dans un fichier externe :

```yaml
vars_files:
  - mesvariables.yaml
```

Ou les organiser par groupe et par hôte dans les répertoires `group_vars/` et `host_vars/`, situés près de l'inventaire ou du playbook selon le contexte de chargement.

### Faits (*facts*)

Ansible peut recueillir des informations sur les hôtes : distribution, version du système, noyau, mémoire, interfaces réseau, etc. Ces valeurs sont accessibles avec `ansible_facts` :

```yaml
- name: Afficher le système
  ansible.builtin.debug:
    msg: "{{ ansible_facts['distribution'] }} {{ ansible_facts['distribution_version'] }}"
```

La collecte peut être désactivée avec `gather_facts: false` si ces informations ne sont pas nécessaires.

### Modèles Jinja2

Un fichier `templates/index.html.j2` peut contenir :

```html
<h1>Serveur configuré par Ansible</h1>
<p>Hôte : {{ inventory_hostname }}</p>
```

Le module `template` remplace les variables et déploie le résultat :

```yaml
- name: Déployer la page Web
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
    mode: '0644'
```

La variable spéciale `inventory_hostname` représente le nom de l'hôte tel qu'il apparaît dans l'inventaire.

## 7. Conditions et résultats enregistrés

La directive `when` permet d'exécuter une tâche seulement lorsque sa condition est vraie :

```yaml
- name: Installer Nginx sur Debian
  ansible.builtin.apt:
    name: nginx
    state: present
  when: ansible_facts['os_family'] == 'Debian'
```

Avec `register`, le résultat d'une tâche est conservé pour être réutilisé :

```yaml
- name: Vérifier la présence du fichier de redémarrage
  ansible.builtin.stat:
    path: /var/run/reboot-required
  register: redemarrage

- name: Redémarrer si nécessaire
  ansible.builtin.reboot:
  when: redemarrage.stat.exists
```

La directive `ignore_errors: true` permet de poursuivre après certaines erreurs de tâche, mais doit être utilisée avec discernement : elle peut masquer un problème réel.

## 8. Boucles et répétitions

`loop` répète une tâche pour chaque élément d'une liste :

```yaml
- name: Créer des utilisateurs
  ansible.builtin.user:
    name: "{{ item }}"
    state: present
  loop:
    - alice
    - bob
```

La variable `item` représente l'élément courant. Les syntaxes historiques `with_items`, `with_dict` et `with_nested` restent prises en charge, mais `loop` est généralement préférable pour les nouveaux playbooks.

**Important :** certains modules, notamment `apt`, acceptent directement une liste de paquets. Cette approche est souvent plus efficace qu'une boucle :

```yaml
- name: Installer les utilitaires
  ansible.builtin.apt:
    name:
      - git
      - curl
      - htop
    state: present
```

### Réessayer jusqu'à réussite

La directive `until` répète une tâche jusqu'à ce qu'une condition soit satisfaite ou que le nombre maximal de tentatives soit atteint :

```yaml
- name: Attendre une réponse HTTP
  ansible.builtin.uri:
    url: http://localhost
    status_code: 200
  register: reponse
  until: reponse.status == 200
  retries: 5
  delay: 10
```

## 9. Réutiliser plusieurs playbooks

Pour répartir un projet en plusieurs fichiers, `ansible.builtin.import_playbook` permet d'importer un autre playbook au **niveau supérieur** :

```yaml
---
- ansible.builtin.import_playbook: configuration-web.yaml
- ansible.builtin.import_playbook: configuration-base.yaml
```

Pour réutiliser seulement des tâches à l'intérieur d'un jeu, on utilise plutôt `ansible.builtin.import_tasks` ou `ansible.builtin.include_tasks`.

## 10. Exemple : déployer un serveur Web Nginx

Le scénario présenté dans le cours consiste à installer Nginx, déployer une page générée à partir d'un modèle et s'assurer que le service fonctionne. On peut organiser le projet ainsi :

```text
nginx/
├── hosts
├── serveurweb.yaml
└── templates/
    └── index.html.j2
```

Contenu du fichier `serveurweb.yaml` (pour des hôtes Debian) :

```yaml
---
- name: Installer et configurer Nginx
  hosts: srvweb
  become: true
  tasks:
    - name: Installer Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Déployer la page d'accueil
      ansible.builtin.template:
        src: index.html.j2
        dest: /var/www/html/index.html
        mode: '0644'

    - name: Activer et démarrer Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Le modèle `templates/index.html.j2` peut contenir :

```html
<h1>Bienvenue sur {{ inventory_hostname }}</h1>
<p>Ce serveur Web est configuré avec Ansible.</p>
```

Ce playbook illustre l'enchaînement des tâches, l'utilisation de modules spécialisés et la personnalisation avec un modèle Jinja2. Sur une installation Debian standard de Nginx, la racine Web est généralement `/var/www/html`.

## 11. Vérifier et interpréter l'exécution

Avant de lancer un playbook sur plusieurs machines, il est prudent de vérifier sa syntaxe et les hôtes ciblés :

```bash
ansible-playbook -i ./hosts serveurweb.yaml --syntax-check
ansible-playbook -i ./hosts serveurweb.yaml --list-hosts
ansible-playbook -i ./hosts serveurweb.yaml --list-tasks
```

Pour simuler les changements et afficher les différences prises en charge :

```bash
ansible-playbook -i ./hosts serveurweb.yaml --check --diff
```

**Attention :** le mode `--check` ne simule pas tous les modules. Une tâche peut être ignorée ou manquer de données produites par une tâche précédente. `--diff` peut également exposer du contenu sensible.

Pour vérifier les pratiques d'écriture, l'outil complémentaire `ansible-lint` peut être utilisé :

```bash
ansible-lint serveurweb.yaml
```

À l'exécution, Ansible affiche notamment les états suivants :

| État | Signification |
|---|---|
| `ok` | La tâche a réussi sans changement signalé. |
| `changed` | La tâche a signalé une modification. |
| `failed` | La tâche a échoué. |
| `unreachable` | L'hôte n'a pas pu être joint. |
| `skipped` | La tâche a été ignorée, par exemple à cause d'un `when`. |

Le récapitulatif final (*PLAY RECAP*) présente les résultats par hôte. **Réexécuter le playbook** permet aussi de vérifier qu'il n'apporte pas de changements inutiles lorsque la configuration souhaitée est déjà en place.

## Références

- Olivier Phénix, *Ansible 05 (Manuels de jeux)*, présentation PowerPoint, support de cours fourni.
- Ansible Community Documentation, [Ansible playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html).
- Ansible Community Documentation, [Using variables](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html).
- Ansible Community Documentation, [Conditionals](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_conditionals.html).
- Ansible Community Documentation, [Loops](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_loops.html).
- Ansible Community Documentation, [Validating tasks: check mode and diff mode](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html).
