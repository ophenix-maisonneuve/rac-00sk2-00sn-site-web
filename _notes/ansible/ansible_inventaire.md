---
layout: default
title: Inventaire Ansible
parent: Automatisation - Ansible
nav_order: 3
published: false
---

# Gestion de l'inventaire Ansible

L'**inventaire** (*inventory*) indique à Ansible **quels noeuds gérer**, comment les joindre et comment les regrouper. Les commandes ad hoc et les playbooks utilisent cet inventaire pour sélectionner leurs cibles. Il peut être statique (un fichier) ou dynamique (généré par un greffon). Cette page présente les deux formats statiques les plus courants : **INI et YAML**.

## 1. Emplacement et utilisation

Par défaut, Ansible peut utiliser `/etc/ansible/hosts`. Pour un projet, il est souvent préférable de conserver son propre inventaire et de le sélectionner avec `-i` :

```bash
ansible all -i ./inventory.ini -m ansible.builtin.ping
ansible-playbook -i ./inventory.ini serveurweb.yaml
```

On peut aussi déclarer le chemin dans un fichier `ansible.cfg` du projet :

```ini
[defaults]
inventory = ./inventory.ini
```

**Attention :** l'inventaire Ansible n'est pas le fichier Linux `/etc/hosts`. Ce dernier sert à la résolution locale des noms; l'inventaire sert à définir les hôtes administrés et leurs variables.

## 2. Inventaire au format INI

Le format INI est simple à lire et à modifier. Chaque groupe est défini par un nom entre crochets; les hôtes sont placés sous ce nom.

Fichier `inventory.ini` :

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

Dans cet exemple :

- `debian` et `almalinux` regroupent les serveurs selon leur distribution;
- `web` regroupe les serveurs selon leur fonction;
- `srv01` appartient à la fois aux groupes `debian` et `web`.

Un hôte peut appartenir à plusieurs groupes, mais Ansible ne l'exécute pas plusieurs fois simplement parce qu'il apparaît dans plusieurs groupes.

## 3. Inventaire au format YAML

Le même inventaire peut être exprimé en YAML. Les mots-clés `hosts`, `children` et `vars` structurent les informations.

Fichier `inventory.yml` :

```yaml
---
all:
  children:
    debian:
      hosts:
        srv01:
        srv02:
    almalinux:
      hosts:
        srv03:
        srv04:
    web:
      hosts:
        srv01:
        srv03:
```

L'indentation est importante. Le nom de chaque hôte est une clé YAML, même lorsqu'aucune variable ne lui est associée. Le format YAML est particulièrement lisible lorsque l'inventaire contient de nombreuses variables et des groupes imbriqués.

{: .warning}
> Le fichier doit être reconnu comme une source d'inventaire YAML, notamment grâce à son extension `.yml` ou `.yaml`.

## 4. Variables associées aux hôtes

Les noms d'hôtes de l'inventaire ne sont pas obligatoirement les noms DNS réels. La variable `ansible_host` permet de préciser l'adresse de connexion.

### En INI

```ini
[web]
srv01 ansible_host=192.0.2.11 ansible_user=ansible
srv02 ansible_host=192.0.2.12 ansible_user=ansible
```

### En YAML

```yaml
---
all:
  children:
    web:
      hosts:
        srv01:
          ansible_host: 192.0.2.11
          ansible_user: ansible
        srv02:
          ansible_host: 192.0.2.12
          ansible_user: ansible
```

Les adresses `192.0.2.0/24` sont utilisées ici à titre d'exemple; elles doivent être remplacées par les adresses réelles du laboratoire.

Quelques variables de connexion fréquentes :

| Variable | Fonction |
|---|---|
| `ansible_host` | Adresse IP ou nom DNS utilisé pour joindre l'hôte. |
| `ansible_user` | Compte distant utilisé pour la connexion. |
| `ansible_port` | Port de connexion SSH, généralement 22. |
| `ansible_ssh_private_key_file` | Chemin vers la clé privée SSH utilisée. |
| `ansible_connection` | Type de connexion, par exemple `ssh` ou `local`. |
| `ansible_become` | Active l'élévation des privilèges pour l'hôte ou le groupe. |

Éviter d'inscrire des mots de passe en clair dans l'inventaire. Pour les secrets, utiliser notamment **Ansible Vault**.

## 5. Variables de groupe

Une variable commune peut être définie une seule fois pour tous les membres d'un groupe.

### En INI

```ini
[web]
srv01
srv02

[web:vars]
ansible_user=ansible
ansible_port=22
```

### En YAML

```yaml
---
all:
  children:
    web:
      hosts:
        srv01:
        srv02:
      vars:
        ansible_user: ansible
        ansible_port: 22
```

Les variables de groupe évitent de répéter la même configuration pour chaque hôte. Une variable d'hôte a généralement priorité sur une variable de groupe, mais les règles complètes de priorité peuvent devenir plus complexes lorsqu'un hôte appartient à plusieurs groupes.

{: .highlight-title}
> Particularité du format INI
>
> Les valeurs définies directement sur une ligne d'hôte sont interprétées différemment des valeurs de `[groupe:vars]`, qui sont traitées comme des chaînes. YAML permet d'exprimer plus explicitement les types (booléens, nombres, listes et dictionnaires).

## 6. Groupes parents et enfants

On peut regrouper plusieurs groupes sous un groupe parent. Par exemple, `serveurs` peut inclure les groupes `web` et `db`.

### En INI

```ini
[web]
srv01
srv02

[db]
srv03

[serveurs:children]
web
db
```

### En YAML

```yaml
---
all:
  children:
    serveurs:
      children:
        web:
          hosts:
            srv01:
            srv02:
        db:
          hosts:
            srv03:
```

En ciblant `serveurs`, Ansible sélectionne les membres des groupes `web` et `db`. Les relations parent-enfant ne doivent pas former de cycles.

## 7. Groupes spéciaux et plages d'hôtes

Ansible reconnaît automatiquement deux groupes :

- `all` : tous les hôtes de l'inventaire;
- `ungrouped` : les hôtes qui ne sont membres d'aucun groupe explicitement défini.

Les formats INI et YAML permettent également de définir des plages de noms.

INI :

```ini
[postes]
srv[01:04]
```

YAML :

```yaml
---
all:
  children:
    postes:
      hosts:
        srv[01:04]:
```

Cette plage représente les hôtes `srv01`, `srv02`, `srv03` et `srv04`.

## 8. Variables dans des fichiers séparés

Lorsque l'inventaire grossit, il est préférable de séparer la liste des hôtes de leurs variables.

```text
projet-ansible/
├── ansible.cfg
├── inventory.yml
├── group_vars/
│   └── web.yml
└── host_vars/
    └── srv01.yml
```

Exemple `group_vars/web.yml` :

```yaml
---
ansible_user: ansible
port_http: 80
```

Exemple `host_vars/srv01.yml` :

```yaml
---
port_http: 8080
```

Ansible peut charger automatiquement ces fichiers lorsqu'ils sont placés aux emplacements reconnus, près de l'inventaire ou du playbook. Cela permet de conserver un inventaire simple et des paramètres réutilisables.

## 9. Sélectionner les hôtes à administrer

Ansible utilise des **motifs** (*patterns*) pour cibler les hôtes.

| Motif | Hôtes ciblés |
|---|---|
| `all` | Tous les hôtes. |
| `srv01` | Un hôte précis. |
| `web` | Tous les hôtes du groupe `web`. |
| `web:db` | Union des groupes `web` et `db`. |
| `web:&debian` | Hôtes présents à la fois dans `web` et `debian`. |
| `web:!srv01` | Hôtes du groupe `web`, sauf `srv01`. |

Exemples :

```bash
ansible web -i inventory.yml -m ansible.builtin.ping
ansible 'web:&debian' -i inventory.yml -m ansible.builtin.ping
ansible 'web:!srv01' -i inventory.yml -m ansible.builtin.ping
```

Les guillemets simples empêchent le shell local d'interpréter les caractères spéciaux du motif.

Dans un playbook, on utilise ces motifs avec la directive `hosts` :

```yaml
---
- name: Vérifier les serveurs Web Debian
  hosts: 'web:&debian'
  tasks:
    - name: Tester la connectivité Ansible
      ansible.builtin.ping:
```

On peut aussi limiter temporairement un playbook avec `--limit srv01`, sans modifier son inventaire ni sa directive `hosts`.

## 10. Vérifier et dépanner un inventaire

Avant d'exécuter des opérations sur plusieurs serveurs, il faut s'assurer qu'Ansible interprète correctement l'inventaire.

```bash
# Afficher l'inventaire sous forme d'arborescence
ansible-inventory -i inventory.yml --graph

# Afficher l'inventaire analysé en JSON
ansible-inventory -i inventory.yml --list

# Afficher les variables associées à un hôte
ansible-inventory -i inventory.yml --host srv01

# Vérifier la connectivité Ansible
ansible all -i inventory.yml -m ansible.builtin.ping

# Voir les hôtes qu'un playbook ciblerait
ansible-playbook -i inventory.yml serveurweb.yaml --list-hosts
```

Quelques problèmes fréquents :

- **Aucun hôte sélectionné** : vérifier le chemin de l'inventaire, les noms des groupes et les motifs utilisés.
- **Hôte inaccessible** : vérifier l'adresse `ansible_host`, la résolution DNS, SSH et les règles de pare-feu.
- **Authentification refusée** : vérifier `ansible_user`, la clé SSH et les permissions.
- **Variables inattendues** : examiner les variables d'hôte, de groupe et les règles de priorité.
- **YAML non reconnu** : vérifier l'extension du fichier, l'indentation et les clés `hosts`, `children` et `vars`.

## 11. INI ou YAML : lequel choisir ?

| Critère | INI | YAML |
|---|---|---|
| Simplicité pour quelques hôtes | Très bonne | Bonne |
| Lisibilité des variables complexes | Limitée | Excellente |
| Groupes parents/enfants | `[groupe:children]` | `children:` |
| Variables de groupe | `[groupe:vars]` | `vars:` |
| Types de données | Certaines subtilités d'interprétation | Types YAML explicites |
| Pertinence pour un projet évolutif | Bonne | Très bonne |

**Pour débuter**, INI est particulièrement accessible. **Pour des projets plus structurés**, YAML offre une présentation cohérente avec les playbooks et facilite la gestion de variables complexes. Les deux formats sont officiellement pris en charge : il n'est pas nécessaire de convertir un inventaire INI fonctionnel en YAML simplement pour utiliser Ansible.

## Références

- Ansible Community Documentation, [How to build your inventory](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html).
- Ansible Community Documentation, [Patterns: targeting hosts and groups](https://docs.ansible.com/ansible/latest/inventory_guide/intro_patterns.html).
