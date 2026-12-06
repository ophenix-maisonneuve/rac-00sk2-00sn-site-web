---
layout: default
title: Modules courants
parent: Modules Ansible
nav_order: 1
has_toc: false
published: true
---

{% include shared/notes/ansible/modules/modules-courants.md %}


## Modules par catégories

### Manipulation du système de fichiers

- [ansible.builtin.file](./ansible-builtin-file.md)
- [ansible.builtin.copy](./ansible-builtin-copy.md)
- [ansible.builtin.template](./ansible-builtin-template.md)
- [ansible.builtin.lineinfile](./ansible-builtin-lineinfile.md)

### Gestion des paquets

- [ansible.builtin.apt](./ansible-builtin-apt.md)
- [ansible.builtin.dnf](./ansible-builtin-dnf.md)

### Gestion du système

- [ansible.builtin.service](./ansible-builtin-service.md)
- [ansible.builtin.reboot](./ansible-builtin-reboot.md)
- [ansible.builtin.user](./ansible-builtin-user.md)
- [ansible.builtin.group](./ansible-builtin-group.md)

### Utilitaires et diagnostic

- [ansible.builtin.ping](./ansible-builtin-ping.md)
- [ansible.builtin.setup](./ansible-builtin-setup.md)

### Exécution de commandes

- [ansible.builtin.command](./ansible-builtin-command.md)
- [ansible.builtin.shell](./ansible-builtin-shell.md)