---
title: Gestion de l'hologe
parent: Gestion de l'hôte Proxmox VE
layout: default
nav_order: 4
---

# Synchronisation de l'horloge dans Proxmox VE

La synchronisation de l'heure est essentielle au fonctionnement d'une infrastructure virtualisée. Dans un **cluster Proxmox VE**, les noeuds doivent conserver une heure cohérente pour assurer le bon fonctionnement des services du cluster. Une différence d'heure importante peut également perturber **Ceph**, les journaux système et certains mécanismes d'authentification.

Proxmox VE utilise le protocole **NTP (Network Time Protocol)** pour synchroniser son horloge avec des serveurs de temps. Depuis Proxmox VE 7, le service utilisé par défaut est **chrony**.

## 1. Vérifier l'heure du système

Afficher l'heure, le fuseau horaire et l'état général de la synchronisation :

```bash
timedatectl
```

Vérifier que le service chrony fonctionne :

```bash
systemctl status chrony
```

Examiner l'état de la synchronisation :

```bash
chronyc tracking
```

Afficher les sources de temps utilisées :

```bash
chronyc sources -v
```

Dans la liste des sources, le symbole `^*` désigne généralement la source NTP actuellement sélectionnée.

## 2. Configurer les serveurs NTP

Par défaut, chrony utilise des serveurs de temps publics préconfigurés. Dans un environnement isolé ou disposant de serveurs NTP internes, il est possible de remplacer ces sources.

Modifier le fichier :

```text
/etc/chrony/chrony.conf
```

Exemple de configuration :

```text
server ntp1.example.com iburst
server ntp2.example.com iburst
server ntp3.example.com iburst
```

- `server` indique un serveur de temps à consulter.
- `iburst` accélère l'acquisition initiale de mesures lorsque la source est joignable.

Les noms de serveurs ci-dessus sont des exemples : il faut les remplacer par des serveurs NTP réellement accessibles. Éviter de conserver simultanément des sources par défaut non désirées.

## 3. Appliquer la configuration

Redémarrer le service chrony :

```bash
systemctl restart chrony
```

Vérifier ensuite son état et les sources de synchronisation :

```bash
systemctl status chrony
chronyc sources -v
chronyc tracking
```

Pour consulter les événements récents du service :

```bash
journalctl -u chrony --since "1 hour ago"
```

{: .warning}
> Une source NTP configurée n'est pas nécessairement une source utilisée. Il faut vérifier que chrony arrive à la joindre et que l'horloge est effectivement synchronisée.

## 4. Points à considérer dans un cluster

- Tous les noeuds doivent avoir accès à des sources de temps fiables.
- Il est préférable de conserver une configuration NTP cohérente entre les nœuds.
- Si l'accès à Internet est bloqué, prévoir un ou plusieurs serveurs NTP internes.
- Vérifier la connectivité réseau et les règles de pare-feu, notamment le trafic **UDP 123** utilisé par NTP.
- Ne pas confondre le **fuseau horaire** avec la synchronisation de l'horloge : deux serveurs peuvent afficher des heures locales différentes tout en étant correctement synchronisés.

{: .highlight}
> Lorsque Proxmox VE est lui-même exécuté dans une VM, comme dans VMware Workstation, l'horloge peut aussi être influencée par l'hyperviseur sous-jacent. Il faut éviter les mécanismes de réglage de l'heure qui entreraient en conflit et vérifier que la synchronisation NTP fonctionne réellement.

## À retenir

- La synchronisation horaire est particulièrement importante pour **les clusters Proxmox VE et Ceph**.
- **chrony** est le service NTP par défaut des versions récentes de Proxmox VE.
- La configuration des sources NTP se trouve dans `/etc/chrony/chrony.conf`.
- Les commandes `chronyc tracking` et `chronyc sources -v` permettent de valider la synchronisation.
- Après une modification, il faut vérifier l'état réel du service, et non seulement son démarrage.

## Références

- [Documentation officielle Proxmox VE : Time Synchronization](https://pve.proxmox.com/pve-docs/chapter-sysadmin.html#_time_synchronization)
