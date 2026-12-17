# Kit « infra maison résiliente »

Instructions à donner à **Claude Code** pour mettre en place une infrastructure domestique fiable : surveillance, sauvegardes vérifiées, copie hors site, notifications, services (photos, documents…), logs centralisés et agent de maintenance.

Le kit est tiré d'une installation réelle (cluster Proxmox, NAS, domotique), **entièrement anonymisée** : les « pièges connus » sont des problèmes vraiment rencontrés.

## Utilisation
1. Sur une machine Linux d'administration de votre réseau, installez Claude Code et créez un dossier de travail.
2. Copiez [`kit_infra_maison.md`](kit_infra_maison.md) dedans, lancez `claude` et écrivez : **« Lis kit_infra_maison.md en entier et suis-le. »**
3. Claude vous interroge (matériel, NAS, réseau, sauvegardes, notifications, modules souhaités), propose un plan, déploie avec votre accord, puis rédige à la fin un **DAT** et des **schémas d'architecture** de votre installation réelle.

Aucun module n’est obligatoire (dont : relais de notifications, WhatsApp, Immich, Paperless, copie S3, exposition avec domaine + BunkerWeb + certificats, test d’intrusion externe automatisé, dépôt GitHub privé pour le DAT et les schémas, logs centralisés, agent de maintenance).
