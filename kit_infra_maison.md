# Kit « infra maison résiliente » — instructions pour Claude Code

> **Pour l'humain qui reçoit ce fichier**
> 1. Sur une machine Linux d'administration de votre réseau (VM ou PC toujours allumé), installez Claude Code et créez un dossier de travail, par exemple `~/infra-maison`.
> 2. Copiez ce fichier dedans, lancez `claude` dans ce dossier et écrivez : **« Lis kit_infra_maison.md en entier et suis-le. »**
> 3. Claude va d'abord **vous interroger** (matériel, NAS, réseau, sauvegardes, notifications, modules souhaités), vous proposer un plan, puis déployer brique par brique avec votre accord.
> 4. À la toute fin, il **analyse l'installation réelle** et rédige un **DAT** (dossier d'architecture technique) et des **schémas d'architecture**.
>
> Ce kit est tiré d'une installation domestique réelle (Proxmox en cluster, NAS, domotique), entièrement anonymisée : les « pièges connus » sont des problèmes vraiment rencontrés. Aucun module n'est obligatoire : Claude vous demandera, entre autres, si vous voulez le relais de notifications, la passerelle WhatsApp, Immich (photos), Paperless (documents) et son export quotidien, la copie hors site S3, l’exposition sur Internet (domaine, BunkerWeb, certificats), les logs centralisés, l'agent de maintenance…

## 0. Mode d'emploi

Ce document s'adresse à Claude Code, qui conduit un entretien, déploie les modules choisis puis, à la fin, produit un dossier d'architecture (DAT) et des schémas à partir de l'installation réelle. L'humain répond aux questions, valide le plan, puis laisse Claude Code exécuter. Aucune installation n'a lieu avant la fin de l'entretien et la validation explicite du plan. Les sections 1 et 2 sont contraignantes ; la section 3 est un catalogue à parcourir module par module. En cas de doute, poser la question plutôt que d'agir.

Consignes à Claude Code :

- Lire l'intégralité du document avant de poser la première question.
- Ne rien installer, modifier ni supprimer avant la fin de l'entretien et la validation écrite d'un plan par l'humain.
- Poser les questions par petits groupes de 3 à 5, en s'appuyant sur les réponses précédentes ; ne pas reposer une question déjà tranchée.
- Explorer soi-même le réseau et les machines quand c'est possible (lecture seule, commandes non destructives) plutôt que de demander à l'humain ce qui est observable.
- Tenir un fichier de suivi unique (réponses, décisions, état d'avancement, questions ouvertes), versionné dans git, sans aucun secret.
- À la fin de l'entretien, proposer un plan de déploiement (modules retenus, ordre, tests) et attendre sa validation écrite avant toute action.
- Le DAT et les schémas Mermaid (section 5) sont produits **à la toute fin, après le déploiement**, à partir de l'analyse de l'installation réelle (et non des seules réponses à l'entretien).

## 1. Règles de conduite non négociables

- Demander avant toute action destructive ou irréversible (suppression, formatage, réinstallation, changement de partitionnement, arrêt de service, modification réseau).
- Ne jamais supprimer un fichier sans copie vérifiée par empreinte complète (`sha256`) **et** sauvegarde hors site réussie récemment ; consigner l'empreinte et la date de la sauvegarde dans le journal.
- Secrets uniquement dans un coffre de mots de passe (Vaultwarden ou équivalent) ; jamais en clair dans un script, un journal, un dépôt git, un document, une variable d'environnement persistée ou une ligne de commande visible dans l'historique.
- Tout script exécuté en root commence par `set -eu`, teste l'existence et les droits des chemins avant toute écriture, et échoue proprement sans laisser d'état partiel.
- Tout script et toute configuration sont versionnés dans git ; les commits sont atomiques et message explicite.
- Le dépôt de l'infrastructure (scripts, base de connaissances, suivi, DAT, schémas) est **privé**. Le DAT, les schémas et l'inventaire ne sont **jamais publiés en public** : ils décrivent adresses, services et faiblesses — une carte pour un attaquant. Une version publique n'existe que si l'humain la demande, **anonymisée** et passée au contrôle anti-fuite (§5.5).
- Chaque brique déployée a un test d'acceptation qui échoue avant le déploiement et réussit après ; le résultat est consigné.
- Aucune donnée personnelle (santé, documents, journaux, photos) n'est envoyée à un LLM en ligne sans accord explicite de l'humain ; préférer un LLM local dès qu'il est disponible.
- Les actions de maintenance (mises à jour, redémarrages, nettoyages) se font la nuit, après les sauvegardes, jamais pendant la fenêtre de sauvegarde.
- Toute sauvegarde est considérée comme non fiable tant qu'une restauration réelle n'a pas été testée et consignée (date, périmètre, durée, résultat).
- Ne jamais faire confiance au silence : chaque machine et chaque service émet un battement de cœur surveillé par un canal indépendant ; l'absence de signal est une alerte.
- Tenir une base de connaissances des pièges rencontrés (symptômes, cause, détection, correctif, actions autorisées, versions figées), versionnée et sauvegardée.

## 2. Entretien (questionnaire)

Chaque bloc se traite par groupes de 3 à 5 questions. Les réponses alimentent le fichier de suivi et le futur DAT. Les questions marquées « exploration » peuvent être résolues par Claude Code en lecture seule avant de solliciter l'humain.

### A. Objectifs et contraintes

1. Pourquoi cette infrastructure maintenant ? Quel événement ou quelle crainte déclenche le projet ? — *Pour cadrer les priorités et éviter la sur-ingénierie.*
2. Qu'est-ce qui a déjà mal tourné (panne, perte de données, intrusion, saturation) ? — *Pour identifier les points de douleur réels et les pièges à ne pas reproduire.*
3. Quelles sont les périodes d'absence ou de vacances prévues, et l'infrastructure doit-elle tenir sans intervention pendant combien de temps ? — *Pour dimensionner l'autonomie et les alertes.*
4. Quel niveau d'autonomie est accepté : signalement seul, réparations légères, ou mises à jour automatiques avec retour arrière ? — *Pour borner ce que l'agent de maintenance (M10) peut faire.*
5. Quel budget mensuel cloud est acceptable (stockage hors site, service externe de surveillance, notifications) ? — *Pour choisir les fournisseurs et les volumes.*
6. Pour chaque service critique, quelle perte de données est tolérable (RPO) et quelle durée d'interruption est tolérable (RTO) ? — *Pour dimensionner sauvegardes, réplication et haute disponibilité.*
7. Qui administre au quotidien, et qui doit être prévenu en cas d'incident (et par quel canal) ? — *Pour définir les destinataires et les responsabilités.*
8. Quelles compétences techniques sont disponibles en cas de panne majeure (ligne de commande, matériel, réseau) ? — *Pour calibrer la documentation et les procédures de reprise.*

### B. Matériel

1. Inventaire des serveurs : modèle, CPU, RAM, disques (type, taille, santé), cartes réseau. — *Exploration possible ; base de l'inventaire du DAT.*
2. Hyperviseur utilisé (Proxmox ou autre), nombre de nœuds, cluster ou non, quorum en place ? — *Pour évaluer la haute disponibilité et les risques de perte de quorum.*
3. Stockage : local aux nœuds, NAS, réplication ? Quels volumes et quelle place libre ? — *Pour répartir données, sauvegardes et réplication sur des supports distincts.*
4. NAS : marque, OS, nombre et type de disques, niveau RAID, place libre, disques internes inutilisés ? — *Pour évaluer la capacité, la redondance et les emplacements de sauvegarde.*
5. Onduleur présent ? Redémarrage automatique des machines après coupure configuré ? — *Pour le module M17 et la résilience électrique.*
6. Switches, box Internet, routeur : modèles, ports libres, VLAN possibles ? — *Pour le plan réseau et la segmentation.*
7. Existe-t-il un réseau dédié au stockage (interfaces séparées, VLAN) ? — *Pour éviter que les sauvegardes saturent le réseau des VM.*
8. Y a-t-il des machines ou disques en fin de vie ou sans sauvegarde ? — *Pour prioriser les risques.*

### C. Réseau

1. Plan d'adressage actuel (plages LAN, stockage, VPN) ? — *Exploration possible ; base de la vue réseau du DAT.*
2. DHCP assuré par quoi, avec quelles réservations ? — *Pour éviter les conflits et documenter les adresses fixes.*
3. DNS local en place ? Filtrant ? — *Pour la résolution interne et le filtrage.*
4. Noms de domaine possédés, usage interne ou public, reverse proxy existant ? — *Pour les certificats et l'exposition.*
5. Certificats : comment sont-ils obtenus et renouvelés (Let's Encrypt DNS-01, auto-signés) ? — *Pour éviter les expirations silencieuses.*
6. Accès à distance : VPN existant, type, nombre d'utilisateurs ? — *Pour le module M14 et la politique d'exposition.*
7. Qu'est-ce qui est exposé à Internet aujourd'hui (ports, services) ? — *Pour réduire la surface d'attaque.*
8. IP publique fixe ou DDNS ? IPv6 activé et utilisé ? — *Pour le choix des mécanismes d'accès et de certificats.*
9. Pare-feu : où est-il, quelles règles existantes ? — *Pour le module M15 et la segmentation.*

### D. Services existants

1. Liste des VM, conteneurs et applications en production, avec leur rôle. — *Exploration possible ; base de l'inventaire.*
2. Domotique : quelle plateforme, quels équipements critiques, quelle automatisation existante ? — *Pour les modules M11 et M12.*
3. Gestion des photos et des documents : outils actuels, volumes, utilisateurs ? — *Pour les modules M5 et M6.*
4. Gestion des mots de passe : outil actuel, nombre d'utilisateurs, partage ? — *Pour le module M3.*
5. Multimédia : serveur, bibliothèques, accès distants ? — *Pour évaluer les besoins de stockage et de bande passante.*
6. Versions figées volontairement (pourquoi, lesquelles) ? — *Pour ne pas casser un service lors des mises à jour.*
7. Services arrêtés ou abandonnés encore présents ? — *Pour le ménage et la réduction de surface.*
8. Qui utilise chaque service, depuis quels appareils ? — *Pour les droits d'accès et les tests d'acceptation.*

### E. Données

1. Volumes par type (photos, documents, vidéos, sauvegardes, autres) ? — *Pour dimensionner stockage et sauvegardes.*
2. Où sont les originaux (cloud personnel type OneDrive/Google Photos, disques externes, téléphones) ? — *Pour éviter les copies partielles et les synchronisations dangereuses.*
3. Doublons connus ou suspectés ? — *Pour le module M7.*
4. Données sensibles (santé, enfants, fiscalité) : lesquelles, où, qui y accède ? — *Pour le chiffrement, les droits et la politique LLM.*
5. Qui doit accéder aux données (téléphones, partenaires, tiers) et depuis où ? — *Pour les droits et l'accès distant.*
6. Existe-t-il des partages à des tiers (liens, albums, dossiers) ? — *Pour la sécurité et la traçabilité.*
7. Quelles données ne doivent jamais quitter le réseau local ? — *Pour la politique LLM et le hors site.*

### F. Sauvegardes existantes

1. Qu'est-ce qui est sauvegardé aujourd'hui, par quel outil, vers où ? — *Pour l'état des lieux et les lacunes.*
2. À quelle fréquence, avec quelle rétention ? — *Pour comparer aux RPO/RTO déclarés.*
3. Les sauvegardes sont-elles chiffrées, et où est la clé ? — *Pour la sécurité et la récupération.*
4. Existe-t-il une copie hors site ? Où, à quelle fréquence ? — *Pour la règle 3-2-1.*
5. Quand a eu lieu la dernière restauration testée, et sur quoi ? — *Pour savoir si les sauvegardes sont réellement fiables.*
6. Les sauvegardes partagent-elles les mêmes disques ou le même NAS que les données ? — *Pour éviter la perte simultanée.*
7. Y a-t-il des sauvegardes de machines physiques (hors hyperviseur) ? — *Pour couvrir les points uniques de défaillance.*

### G. Notifications

1. Quel canal est souhaité (WhatsApp, Telegram, e-mail, notification domotique, ntfy…) ? — *Pour le module M4 et les tests de livraison réelle.*
2. Qui sont les destinataires, et pour quels types d'alertes ? — *Pour la liste blanche et l'escalade.*
3. Quelles heures de silence, et quelles alertes doivent les percer ? — *Pour éviter la fatigue d'alerte.*
4. Faut-il regrouper les alertes (par règle, par hôte, par fenêtre) ? — *Pour le dédoublonnage.*
5. Existe-t-il un canal indépendant pour les alertes critiques (panne totale) ? — *Pour le module M11.*
6. Les notifications actuelles arrivent-elles réellement (dernier test daté) ? — *Pour vérifier l'absence de panne silencieuse.*

### H. IA

1. Un LLM local est-il disponible (machine, GPU, VRAM, modèle) ? — *Pour les modules M6 et M10.*
2. Quels usages d'un LLM en ligne sont acceptés, et pour quelles données ? — *Pour la politique de confidentialité.*
3. Quel budget pour un LLM local ou un service en ligne ? — *Pour le choix des modèles.*
4. Quelles tâches sont confiées à l'IA (classement, diagnostic, résumé) et lesquelles restent manuelles ? — *Pour borner les actions autorisées.*

### I. Modules

Pour chaque module du catalogue (section 3) — en particulier le relais de notifications, la passerelle WhatsApp, Immich, Paperless et son export quotidien, la copie hors site S3, l'exposition (domaine, BunkerWeb, certificats), le test d'intrusion externe — poser explicitement la question : « Souhaitez-vous ce module ? » en expliquant en une phrase ce qu'il apporte, puis noter la réponse (oui / non / plus tard) dans le fichier de suivi. Ne pas détailler les prérequis avant d'avoir la réponse ; les questions spécifiques du module ne sont posées qu'en cas de réponse « oui » ou « plus tard ».


### J. Dépôt GitHub et publication

Pourquoi : un dépôt distant garde l'historique des scripts, de la base de connaissances, du suivi et des livrables hors de la maison ; GitHub affiche les schémas Mermaid directement et fournit des exécuteurs externes pour le test d'intrusion (M18).

- Avez-vous un compte GitHub (ou GitLab/Gitea auto-hébergé) ? Sinon, souhaitez-vous en créer un ?
- Accord pour un dépôt **privé** dédié (ex. `infra-maison`) contenant scripts, configurations sans secret, base de connaissances, fichier de suivi, DAT et schémas ?
- Qui doit y avoir accès (vous seul, un proche, un ami qui aide) ?
- Accès de l'assistant : jeton à **droits minimaux** (jeton « fine-grained » limité à ce seul dépôt, droits contenu + actions), stocké dans le coffre (M3), jamais dans un fichier ni dans l'historique du shell. Accord ?
- Activer la protection contre la publication de secrets (« push protection » / analyse des secrets de GitHub) et un contrôle local avant chaque envoi (`gitleaks` en hook pre-commit) ?
- GitHub Actions peut-il exécuter le test d'intrusion externe mensuel (M18) depuis ce dépôt privé ?
- Souhaitez-vous **en plus** une version publique anonymisée (pour partager votre expérience, comme ce kit) ? Si oui, lister ce qui ne doit jamais apparaître : noms, domaine, adresses, fournisseurs, employeur, adresses e-mail.

## 3. Catalogue de modules

Chaque module est décrit par : But ; Composants suggérés ; Prérequis ; Questions spécifiques ; Tests d'acceptation ; Pièges connus. Les modules sont indépendants mais l'ordre de déploiement recommandé figure en section 4. Pour chaque module, poser explicitement la question « souhaitez-vous ce module ? » (oui / non / plus tard) et consigner la réponse dans le fichier de suivi.

---

### M1 — Sauvegarde nocturne des VM et conteneurs

- **But** : disposer chaque nuit d'une copie restaurable de chaque VM et conteneur, sur un stockage distinct des données de production, avec un rapport de réussite exploitable.
- **Composants suggérés** : `vzdump` (Proxmox) ; stockage de sauvegarde sur le NAS, sur des disques physiques **distincts** de ceux qui portent les données ; rétention 7 jours ; script d'orchestration avec rapport (succès/échecs/tailles/durées) envoyé par le canal de notification retenu (M4).
- **Prérequis** : NAS joignable et monté ; espace libre ≥ 2× la taille totale des VM ; canal de notification opérationnel ; coffre de mots de passe (M3) pour les secrets de montage.
- **Questions spécifiques** :
  - Combien de VM et de conteneurs, et quelle taille totale ?
  - Les disques de sauvegarde du NAS sont-ils physiquement distincts de ceux des données ? (sinon, le module n'apporte pas la protection attendue)
  - Fenêtre horaire acceptable pour la sauvegarde (début, durée maximale) ?
  - Rétention souhaitée (7 jours par défaut) et nombre de copies à conserver hors site (voir M2) ?
  - Le rapport doit-il être envoyé en cas de succès, d'échec, ou seulement d'échec ?
- **Tests d'acceptation** :
  - Une sauvegarde complète s'exécute sans erreur et le rapport liste chaque VM/conteneur avec statut et taille.
  - Le rapport compte réellement les réussites (vérifier qu'un échec simulé fait apparaître un échec, et qu'un succès fait apparaître un succès).
  - Une restauration réelle d'au moins une VM et d'un conteneur réussit, et la machine restaurée démarre et répond.
  - Le test échoue avant mise en place (aucune sauvegarde) et réussit après.
- **Pièges connus** :
  - Conteneurs non privilégiés : `vzdump` échoue sur le `tar` si le répertoire temporaire est sur un stockage restreint → utiliser `--tmpdir` sur un disque local.
  - Ne jamais faire tourner les disques des VM **et** les sauvegardes lourdes sur le même NAS en NFS : un NAS saturé a déjà fait tomber le stockage d'un cluster → brider le débit et sauvegarder nœud par nœud.
  - Un planificateur qui coupe les tâches longues : lancer en arrière-plan et envoyer le rapport à la fin.
  - Vérifier que le rapport compte réellement les réussites (un rapport qui ne compte que les échecs peut masquer une absence totale de sauvegarde).

---

### M2 — Copie hors site chiffrée

- **But** : garantir qu'une copie des données critiques existe hors du domicile, chiffrée côté client, restaurable, avec une rétention maîtrisée.
- **Composants suggérés** : Duplicati, restic ou équivalent ; cible S3 ou SFTP (type Storage Box) ; chiffrement côté client ; phrase de passe dans le coffre (M3) **et** sur papier ; rétention définie ; surveillance de l'expiration/révocation des clés d'accès.
- **Prérequis** : M1 opérationnel ; coffre de mots de passe ; budget cloud mensuel validé ; accès réseau sortant.
- **Questions spécifiques** :
  - Quelles données doivent partir hors site (VM, conteneurs, documents, photos, base de connaissances) ?
  - Fréquence souhaitée (hebdomadaire recommandée pour les archives non dédupliquables) ?
  - Budget mensuel cloud acceptable et fournisseur envisagé ?
  - Où sera conservée la phrase de passe papier, et qui y a accès ?
  - Qui reçoit l'alerte en cas d'échec de la copie hors site ?
- **Tests d'acceptation** :
  - Une copie hors site complète s'exécute et le dépôt distant contient les données chiffrées.
  - Une restauration réelle depuis le dépôt distant vers un répertoire de test réussit et les fichiers sont identiques (empreinte sha256).
  - Une alerte est émise si la copie échoue ou si la clé d'accès est expirée/révoquée.
  - Le test échoue avant mise en place et réussit après.
- **Pièges connus** :
  - Ne pas envoyer chaque nuit des archives non dédupliquables : préférer un envoi hebdomadaire.
  - Surveiller l'expiration/révocation des clés d'accès (une clé expirée fait échouer silencieusement la copie).
  - Conteneurs Docker sans DNS si `/etc/resolv.conf` de l'hôte est vide → vérifier la résolution DNS dans le conteneur avant de conclure à un échec réseau.
  - La phrase de passe doit exister en deux endroits : coffre **et** papier (le coffre peut être perdu avec la maison).

---

### M3 — Coffre de mots de passe auto-hébergé

- **But** : centraliser tous les secrets (mots de passe, clés, phrases de passe) dans un coffre chiffré auto-hébergé, avec un compte de service pour l'assistant et une sauvegarde chiffrée en double.
- **Composants suggérés** : Vaultwarden ; compte de service dédié à l'assistant ; sauvegarde chiffrée du coffre en double (locale + hors site) ; plan B hors ligne (export chiffré sur support physique).
- **Prérequis** : M1 et M2 opérationnels (le coffre doit être sauvegardé avant d'y mettre les secrets) ; accès HTTPS (voir M14/M15).
- **Questions spécifiques** :
  - Qui doit accéder au coffre (utilisateurs, appareils) ?
  - Un compte de service pour l'assistant est-il accepté, et avec quels droits ?
  - Où sera conservé le plan B hors ligne (support, lieu) ?
  - Fréquence de sauvegarde du coffre souhaitée ?
- **Tests d'acceptation** :
  - Le coffre est accessible en HTTPS, un utilisateur peut s'y connecter et créer une entrée.
  - Le compte de service peut lire les secrets qui lui sont destinés et rien d'autre.
  - Une restauration réelle du coffre depuis sa sauvegarde chiffrée réussit et les entrées sont intactes.
  - Le plan B hors ligne est vérifié (ouverture de l'export).
- **Pièges connus** :
  - Ne jamais stocker la phrase de passe maîtresse uniquement dans le coffre lui-même.
  - La sauvegarde du coffre doit être chiffrée et testée par restauration réelle, comme toute sauvegarde.
  - Un compte de service trop permissif annule le bénéfice du coffre : limiter aux secrets nécessaires.

---

### M4 — Relais de notifications et passerelle de messagerie

- **But** : disposer d'un canal de notification fiable, testé, avec liste blanche de destinataires, pour tous les modules (sauvegardes, supervision, maintenance).
- **Composants suggérés** : petit serveur HTTP local avec clé d'API et liste blanche de destinataires ; passerelle de messagerie (Telegram, ntfy, e-mail ; WhatsApp via pont non officiel = risque de blocage du compte) ; test de livraison réelle.
- **Prérequis** : coffre de mots de passe (M3) pour les jetons ; réseau sortant ; destinataires définis.
- **Questions spécifiques** :
  - Canal souhaité (Telegram, ntfy, e-mail, notification d'application domotique, WhatsApp) et pourquoi ?
  - Destinataires (qui, quel appareil) et heures de silence ?
  - Regroupement souhaité (une notification par événement ou un résumé) ?
  - Un canal de secours indépendant est-il accepté (voir M11) ?
- **Tests d'acceptation** :
  - Un message de test envoyé via le relais arrive réellement sur le canal et l'appareil du destinataire.
  - Un destinataire hors liste blanche est refusé.
  - Un échec de livraison est détecté et signalé (pas de silence).
  - Le test échoue avant mise en place et réussit après.
- **Pièges connus** :
  - WhatsApp via pont non officiel : risque de blocage du compte → préférer Telegram, ntfy ou e-mail.
  - Un outil de messagerie peut cesser de livrer aux groupes sans erreur visible → tester la livraison réelle, pas seulement l'acceptation par l'API.
  - Ne jamais mettre le jeton en clair dans un script ou un journal : le lire depuis le coffre.

---

### M5 — Photos (Immich)

- **But** : héberger les photos de famille, permettre l'envoi depuis les téléphones, le partage entre partenaires, et détecter les quasi-doublons.
- **Composants suggérés** : Immich ; bibliothèque externe en lecture ; applications mobiles pour l'envoi ; partage entre utilisateurs ; détection des quasi-doublons.
- **Prérequis** : stockage dimensionné (photos = volume important) ; M1/M2 pour la sauvegarde ; accès HTTPS ; comptes utilisateurs définis.
- **Questions spécifiques** :
  - Volume actuel et volume attendu des photos ?
  - Où sont les originaux aujourd'hui (cloud perso type Google Photos, disques externes) ?
  - Qui doit pouvoir envoyer, consulter, partager ?
  - Le partage entre partenaires doit-il être total ou par album ?
  - Que faire des doublons exacts (ménage via M7) ?
- **Tests d'acceptation** :
  - Un téléphone envoie une photo et elle apparaît dans la bibliothèque.
  - Un partage entre deux utilisateurs fonctionne (visible par le destinataire, pas par les autres).
  - La détection des quasi-doublons propose au moins une paire connue.
  - Une restauration réelle de la bibliothèque depuis la sauvegarde réussit.
- **Pièges connus** :
  - Les doublons exacts d'une bibliothèque externe ne sont pas détectés (empreinte basée sur le chemin) → traiter via M7.
  - Un conteneur non privilégié ne peut souvent pas supprimer sur le NAS → faire le ménage depuis l'hôte.
  - Ne pas pointer la bibliothèque externe en écriture si les originaux doivent rester intacts.

---

### M6 — Documents (Paperless-ngx)

- **But** : numériser, classer automatiquement et retrouver les documents (factures, santé, fiscalité), avec droits par utilisateur et export quotidien.
- **Composants suggérés** : Paperless-ngx ; import ; classement automatique par LLM **local** (types, correspondants, tags, personnes, champ « chemins d'origine ») ; droits par utilisateur ; vue dédiée (ex. dossier médical d'un enfant) ; export quotidien `document_exporter` ; IA intégrée de Paperless pointée vers le LLM local.
- **Prérequis** : LLM local disponible (voir H) ; stockage ; M1/M2 ; M3 pour les secrets ; M15 pour l'accès.
- **Questions spécifiques** :
  - Quels types de documents et quel volume ?
  - Quelles données sensibles (santé, enfants, fiscalité) et qui doit y accéder ?
  - Une vue dédiée par personne ou par dossier est-elle nécessaire ?
  - Le classement automatique par LLM local est-il accepté, et avec quel niveau de relecture humaine ?
  - Où doit aller l'export quotidien (et est-il sauvegardé hors site) ?
- **Tests d'acceptation** :
  - Un document déposé est importé, classé (type, correspondant, tags) et retrouvable par recherche.
  - Les droits par utilisateur sont respectés (un utilisateur ne voit pas ce qui ne lui est pas destiné).
  - L'export quotidien `document_exporter` produit une archive restaurable ; une restauration réelle réussit.
  - Le LLM local est bien utilisé (aucune donnée envoyée à un LLM en ligne sans accord).
- **Pièges connus** :
  - Dossier de dépôt en NFS → activer le mode « polling ».
  - Ne pas redémarrer Paperless avec des documents en file d'attente.
  - La base contient tout le classement : les PDF seuls ne suffisent pas → l'export doit inclure la base.
  - Un LLM local avec format JSON imposé peut dégrader ses réponses → JSON libre + validation.
  - L'IA intégrée de Paperless doit être pointée vers le LLM local, pas vers un service en ligne.

---

### M7 — Ménage du NAS et dédoublonnage

- **But** : réduire l'occupation du NAS en supprimant les doublons de façon sûre, tracée et réversible, sans jamais perdre l'unique copie d'un fichier.
- **Composants suggérés** : inventaire (tailles) → empreinte rapide → sha256 complet juste avant suppression ; journal de chaque suppression ; filet hors site vérifié **avant** ; ordre de préférence de la copie gardée validé par l'humain.
- **Prérequis** : M2 opérationnel et vérifié (filet hors site) ; M1 ; accès au NAS ; validation humaine de l'ordre de préférence.
- **Questions spécifiques** :
  - Quels répertoires sont concernés et lesquels sont intouchables ?
  - Quel ordre de préférence pour la copie gardée (chemin, date, qualité) ?
  - Les suppressions doivent-elles être immédiates ou différées (corbeille) ?
  - Qui valide la liste avant suppression ?
- **Tests d'acceptation** :
  - L'inventaire liste les tailles par répertoire et les doublons candidats.
  - Une suppression simulée (dry-run) produit un journal complet sans rien supprimer.
  - Une suppression réelle d'un doublon connu conserve l'autre copie, vérifiée par sha256.
  - Le filet hors site est vérifié (restauration test) avant toute suppression.
- **Pièges connus** :
  - Ne jamais supprimer sans copie vérifiée par empreinte complète (sha256) **et** sauvegarde hors site réussie récemment.
  - Ne pas relancer une synchro cloud→NAS qui recopierait tout après le ménage.
  - L'empreinte rapide ne suffit pas pour supprimer : sha256 complet juste avant.
  - Journaliser chaque suppression (chemin, taille, empreinte, date, décision).

---

### M8 — Logs centralisés et alertes

- **But** : centraliser les journaux, détecter les pannes par battement de cœur par machine, et alerter sans doublon.
- **Composants suggérés** : Loki + Grafana Alloy + Alertmanager ; battement de cœur par machine ; liste blanche d'IP ; règles issues de la base de connaissances (M9) ; dédoublonnage des alertes (une par règle et par hôte toutes les 6 h).
- **Prérequis** : M4 (notifications) ; M9 (base de connaissances) pour les règles ; réseau et DNS ; stockage pour les logs.
- **Questions spécifiques** :
  - Quelles machines et quels services doivent être supervisés ?
  - Quelle rétention des logs ?
  - Quelles alertes sont critiques (réveil nocturne) et lesquelles peuvent attendre le matin ?
  - Le dédoublonnage à 6 h convient-il ?
- **Tests d'acceptation** :
  - Chaque machine supervisée émet un battement de cœur visible dans Grafana.
  - L'arrêt simulé d'une machine déclenche une alerte sur le canal retenu.
  - Une même panne ne génère qu'une alerte par règle et par hôte sur 6 h.
  - Les messages d'erreur du moteur lui-même sont exclus des alertes.
- **Pièges connus** :
  - Exclure les messages d'erreur du moteur lui-même (sinon boucle d'alertes).
  - Ne pas activer de fonctions expérimentales.
  - Limiter le dépôt apt aux paquets voulus si un dépôt payant sans abonnement casse `apt update`.
  - Les règles d'alerte doivent venir de la base de connaissances, pas d'improvisations.

---

### M9 — Base de connaissances

- **But** : consigner les pièges rencontrés, les symptômes, causes, détections et correctifs, dans des fiches versionnées et vérifiées.
- **Composants suggérés** : fiches Markdown versionnées dans git (symptômes, cause, détection, correctif, actions autorisées, versions figées) ; vérificateur automatique de format et d'absence de secret ; sauvegarde quotidienne.
- **Prérequis** : dépôt git ; M1/M2 pour la sauvegarde ; M3 pour les secrets (jamais dans les fiches).
- **Questions spécifiques** :
  - Qui rédige et qui valide les fiches ?
  - Quels champs sont obligatoires ?
  - Où est sauvegardée la base (locale + hors site) ?
- **Tests d'acceptation** :
  - Une fiche conforme passe le vérificateur ; une fiche avec un secret en clair est refusée.
  - Une fiche non conforme (champ manquant) est refusée avec un message clair.
  - La sauvegarde quotidienne de la base est vérifiée par restauration réelle.
- **Pièges connus** :
  - Ne jamais écrire de secret dans une fiche (le vérificateur doit le détecter).
  - Versionner les fiches dans git, pas seulement sur le disque.
  - La base doit être sauvegardée comme les autres données critiques.

---

### M10 — Agent de maintenance

- **But** : appliquer les mises à jour de nuit après sauvegarde, avec instantané, contrôle de santé et retour arrière automatique la nuit même, sous contrôle humain.
- **Composants suggérés** : orchestrateur de mises à jour ; instantané avant mise à jour ; contrôle de santé après ; retour arrière automatique ; diagnostic par LLM local limité à une liste fermée d'actions ; interrupteur d'arrêt.
- **Prérequis** : M1 (sauvegarde + instantané) ; M8 (supervision) ; M9 (base de connaissances) ; LLM local (voir H) ; M4 (notifications).
- **Questions spécifiques** :
  - Quelles machines et quels services peuvent être mis à jour automatiquement ?
  - Niveau d'autonomie accepté (signalement seul / réparations légères / mises à jour automatiques avec retour arrière) ?
  - Les versions majeures doivent-elles être seulement signalées ?
  - Qui peut actionner l'interrupteur d'arrêt et comment ?
- **Tests d'acceptation** :
  - Une mise à jour simulée avec échec de contrôle de santé déclenche le retour arrière la nuit même.
  - Un seul nœud d'hyperviseur est traité par nuit.
  - Le diagnostic par LLM local ne propose que des actions de la liste fermée.
  - L'interrupteur d'arrêt stoppe toute action autonome.
- **Pièges connus** :
  - Ne jamais mettre à jour si le module noyau du stockage (DKMS) n'est pas construit.
  - Jamais d'action autonome sur un signal provenant d'une machine exposée à Internet.
  - Les versions majeures sont signalées, pas appliquées automatiquement.
  - Le retour arrière doit se faire la nuit même, pas le lendemain.

---

### M11 — Surveiller le surveillant

- **But** : garantir qu'une panne totale de l'infrastructure (y compris du superviseur) est détectée et signalée par un canal indépendant.
- **Composants suggérés** : battement de bout en bout remis à un système indépendant (ex. domotique) qui prévient par un autre canal ; option service externe de « dead man's switch » pour une panne totale.
- **Prérequis** : M4 (notifications) ; M8 (supervision) ; un canal indépendant (domotique ou service externe).
- **Questions spécifiques** :
  - Quel système indépendant peut recevoir le battement (domotique, service externe) ?
  - Quel canal de secours (différent du canal principal) ?
  - Quelle fréquence de battement et quel délai avant alerte ?
- **Tests d'acceptation** :
  - L'arrêt simulé du superviseur déclenche une alerte par le canal indépendant.
  - Le canal de secours est différent du canal principal et fonctionne réellement.
  - Le test échoue avant mise en place et réussit après.
- **Pièges connus** :
  - Ne jamais faire confiance au silence : il faut un battement de cœur surveillé par un canal indépendant.
  - Le canal de secours ne doit pas dépendre de la même machine ni du même réseau que le canal principal.

---

### M12 — Watchdog domotique avec autoremédiation graduée

- **But** : utiliser la domotique (Home Assistant) comme watchdog avec des actions d'autoremédiation graduées (redémarrage de service, puis alerte, puis arrêt).
- **Composants suggérés** : Home Assistant ; automatisations graduées ; journal des actions ; lien avec M4 et M11.
- **Prérequis** : domotique en place ; M4 ; M8 ; M11.
- **Questions spécifiques** :
  - Quels équipements et services la domotique doit-elle surveiller ?
  - Quelles actions graduées sont acceptées (redémarrage, alerte, arrêt) ?
  - Quelles heures de silence ?
- **Tests d'acceptation** :
  - Une panne simulée déclenche l'action graduée attendue (et pas une action plus forte).
  - Chaque action est journalisée et notifiée.
  - L'arrêt manuel du watchdog est possible et tracé.
- **Pièges connus** :
  - Graduer les actions : ne pas redémarrer en boucle un service déjà en échec.
  - Ne pas laisser la domotique agir sur des machines exposées à Internet sans validation (voir M10).
  - Journaliser chaque action pour pouvoir expliquer une panne.

---

### M13 — Contrôle quotidien avec correction et rapport unique du matin

- **But** : exécuter chaque matin un contrôle de santé, corriger ce qui peut l'être sans risque, et envoyer un seul rapport consolidé.
- **Composants suggérés** : script de contrôle quotidien ; corrections limitées à une liste fermée ; rapport unique du matin via M4 ; journal des corrections.
- **Prérequis** : M8 ; M9 ; M4 ; M10 pour les corrections.
- **Questions spécifiques** :
  - Quels contrôles doivent figurer dans le rapport du matin ?
  - Quelles corrections automatiques sont acceptées (liste fermée) ?
  - Heure d'envoi du rapport et destinataires ?
- **Tests d'acceptation** :
  - Le rapport du matin est envoyé une seule fois et contient l'état de chaque contrôle.
  - Une anomalie corrigée automatiquement apparaît dans le rapport avec la correction appliquée.
  - Une anomalie non corrigeable est signalée sans action.
- **Pièges connus** :
  - Un seul rapport du matin : ne pas multiplier les notifications.
  - Les corrections automatiques doivent rester dans la liste fermée validée.
  - Ne pas confondre « contrôle réussi » et « contrôle non exécuté » (le rapport doit distinguer les deux).

---

### M14 — Accès distant sans exposition

- **But** : accéder aux services depuis l'extérieur sans exposer de port, via un VPN maillé auto-hébergé, avec DNS partagé et certificats wildcard.
- **Composants suggérés** : VPN maillé auto-hébergé type Headscale ; DNS partagé ; certificats wildcard par DNS-01 ; services « LAN + VPN » seulement.
- **Prérequis** : M15 (domaine, DNS, proxy, certificats) ; M3 pour les secrets.
- **Questions spécifiques** :
  - Quels appareils doivent se connecter à distance (téléphones, ordinateurs) ?
  - Quels services doivent être accessibles à distance, et lesquels restent LAN-only ?
  - Un nom de domaine est-il disponible, et qui gère le DNS ?
  - IPv6 disponible ou non ?
- **Tests d'acceptation** :
  - Un appareil connecté au VPN accède aux services autorisés ; un appareil hors VPN n'y accède pas.
  - Le certificat wildcard est valide et renouvelé automatiquement.
  - Aucun port de service n'est exposé directement à Internet (vérification depuis l'extérieur).
- **Pièges connus** :
  - Ne pas exposer de port de service : tout passe par le VPN ; seul le serveur de contrôle du VPN (ou son port) est public, derrière le reverse proxy (M15).
  - Les services « LAN + VPN » seulement, pas « Internet ».
  - Le renouvellement DNS-01 doit être surveillé (une expiration casse l'accès).

---

### M15 — Exposition : nom de domaine, DNS, reverse proxy / WAF (BunkerWeb) et certificats

- **But** : donner une adresse HTTPS propre (`service.exemple.fr`) à chaque service, décider précisément ce qui est **public**, ce qui est **LAN + VPN seulement**, et ce qui n'a pas d'adresse du tout ; un seul point d'entrée filtré, des certificats valides partout, aucun service exposé « par accident ».
- **Composants suggérés** :
  - Nom de domaine chez un registraire dont le DNS a une **API** (pour DNS-01 et le DDNS).
  - Reverse proxy + pare-feu applicatif : **BunkerWeb** (tout-en-un, interface web, ModSecurity, listes de blocage, limitation de débit, filtres par pays) — ou à défaut Nginx Proxy Manager / Caddy / Traefik.
  - Certificats **Let's Encrypt** : un **wildcard `*.exemple.fr` par DNS-01** pour tous les services privés (ils n'ont alors besoin d'aucun enregistrement DNS public ni de port 80 ouvert), HTTP-01 possible pour les rares services publics.
  - DNS local (AdGuard Home / Pi-hole) qui répond `*.exemple.fr → IP du reverse proxy` (DNS « split »), et le même domaine poussé aux clients VPN (M14).
  - DDNS si l'IP publique change.
- **Prérequis** : M3 (clé API DNS dans le coffre), M14 si accès distant, un conteneur/VM dédié au proxy, isolé.
- **Questions spécifiques** :
  - Avez-vous un nom de domaine ? Chez quel registraire, et son DNS a-t-il une API ? Sinon, en acheter un (prévoir ~10 €/an).
  - IP publique fixe ou dynamique ? IPv6 actif sur la box ? La box laisse-t-elle rediriger 80/443 ?
  - Pour **chaque** service : public (qui doit y accéder sans VPN, et pourquoi ?) / LAN + VPN / LAN seulement / aucune adresse ?
  - Faut-il un accès public pour un tiers (partage de photos, médecin, famille élargie) — ou un lien temporaire suffit-il ?
  - Filtrage géographique souhaité (ex. pays de résidence seulement) pour les services publics ?
  - Les clients du LAN utilisent-ils bien le DNS local (téléphones Android avec « DNS privé », navigateurs avec DNS sur HTTPS, PC professionnels imposant leur DNS) ?
- **Tests d'acceptation** :
  - Depuis l'extérieur **sans VPN** (téléphone en 4G/5G) : chaque service public répond en HTTPS avec certificat valide ; chaque service LAN + VPN répond **403** (ou rien) ; une adresse inconnue sur le proxy ferme la connexion.
  - Depuis le VPN et depuis le LAN : les services LAN + VPN répondent, certificat valide.
  - Scan des ports de l'IP publique : seuls 80/443 (et le port du VPN s'il en faut un) sont ouverts.
  - Le renouvellement du wildcard est déclenché à blanc et réussit ; une alerte existe si un certificat expire dans moins de 15 jours.
  - Aucune clé API ni mot de passe dans la configuration versionnée.
- **Pièges connus (vécus)** :
  - **Exposition minimale** : la bonne cible est « zéro service public » sauf nécessité réelle. Même un service « LAN + VPN » doit rester derrière le proxy, et le **serveur de contrôle du VPN** (ex. Headscale) est souvent le seul à devoir être public.
  - **Filtre LAN-only et « hairpin »** : un client du LAN qui résout le nom vers l'**IP publique** (DNS de la box, DNS sur HTTPS du navigateur, DNS imposé d'un PC pro) revient par la box avec l'IP publique comme source et prend un 403. Autoriser l'IP publique du foyer dans les filtres LAN-only, et la mettre à jour automatiquement avec le DDNS.
  - **DNS IPv6 de la box** : certaines box annoncent leur propre DNS en IPv6 (RDNSS), que les téléphones interrogent en plus du DNS local ; s'il ne connaît pas les noms privés, les services « disparaissent » aléatoirement. Parade : enregistrements DNS **publics** pointant vers l'**IP privée** du proxy pour les services privés (non joignable d'Internet, mais résolu partout), et le DDNS doit ignorer les IP privées.
  - **BunkerWeb — version figée** : figer l'image sur une version testée (pas `latest`), garder une copie de la base et du compose avant toute mise à jour.
  - **BunkerWeb — configuration** : les fichiers de configuration personnalisée sur disque priment sur ceux de la base ; une modification faite directement en base n'est prise en compte qu'après redémarrage du « scheduler ».
  - **Listes de blocage rechargées périodiquement** : un rechargement (ex. liste Tor horaire) recharge nginx et peut couper les connexions longues (contrôle du VPN, WebSocket) ; n'activer que les listes utiles.
  - **Serveur par défaut** : refuser (fermeture 444) toute requête sur un nom inconnu et utiliser des pages d'erreur neutres (ne pas révéler le logiciel ni sa version).
  - **DNS-01** : pendant les premières minutes d'émission du wildcard, le proxy peut servir un certificat auto-signé ; la clé API DNS doit être limitée au strict nécessaire (zone du domaine seulement, droits enregistrements).
  - **Applications particulières** : WebSocket à activer (consoles web type Cockpit, chat), en-têtes d'origine/`X-Forwarded-Proto` à déclarer côté application ; taille maximale d'envoi à relever pour les applis de documents/photos/coffre ; tester les WebSocket en HTTP/1.1 (un test en HTTP/2 échoue à tort).
  - **Services publics** : les isoler (VM/conteneur sans accès au LAN en sortie, pare-feu par conteneur), limitation de débit, filtrage par pays, partie administration en LAN/VPN seulement, sandbox systemd.
  - Toujours **vérifier depuis l'extérieur**, pas seulement depuis le LAN : c'est le seul test qui compte pour l'exposition — voir M18 pour l'automatiser.

---

### M16 — Réplication du stockage des VM et haute disponibilité

- **But** : répliquer le stockage des VM entre nœuds pour réduire l'interruption en cas de panne d'un nœud.
- **Composants suggérés** : DRBD/LINSTOR, Ceph ou réplication ZFS ; surveillance de la réplication ; procédure de bascule testée.
- **Prérequis** : au moins deux nœuds d'hyperviseur ; réseau dédié stockage ; M1/M2 ; M8.
- **Questions spécifiques** :
  - Combien de nœuds d'hyperviseur et quel cluster (quorum) ?
  - Réseau dédié stockage disponible ?
  - Quelle technologie de réplication est envisagée et pourquoi ?
  - Une bascule testée est-elle acceptée en heures creuses ?
- **Tests d'acceptation** :
  - La réplication est active et son état est visible dans la supervision.
  - Une bascule réelle d'une VM de test vers l'autre nœud réussit.
  - Une alerte est émise si la réplication s'arrête.
- **Pièges connus** :
  - Piège DKMS au changement de noyau : vérifier que le module noyau du stockage est construit après chaque mise à jour de noyau.
  - Ne pas basculer sans réseau dédié stockage (saturation).
  - Tester la bascule avant d'en avoir besoin.

---

### M17 — Redémarrage automatique après coupure de courant et réveil réseau du NAS

- **But** : redémarrer proprement l'infrastructure après une coupure de courant et réveiller le NAS par réseau.
- **Composants suggérés** : onduleur avec redémarrage automatique ; configuration de réveil réseau (Wake-on-LAN) du NAS ; séquence de démarrage ordonnée ; surveillance de l'état de l'onduleur.
- **Prérequis** : onduleur compatible ; NAS avec réveil réseau ; M8 pour la surveillance ; M11 pour l'alerte de coupure.
- **Questions spécifiques** :
  - L'onduleur redémarre-t-il automatiquement après coupure ?
  - Le NAS supporte-t-il le réveil réseau, et depuis quelle machine ?
  - Quel ordre de démarrage (NAS, hyperviseur, services) ?
  - Une alerte de coupure est-elle souhaitée ?
- **Tests d'acceptation** :
  - Une coupure simulée déclenche l'arrêt propre puis le redémarrage ordonné.
  - Le NAS est réveillé par réseau et redevient accessible.
  - Une alerte est émise lors de la coupure et lors du retour.
- **Pièges connus** :
  - Vérifier que l'onduleur redémarre automatiquement (sinon l'infrastructure reste éteinte).
  - Le réveil réseau ne fonctionne que si la machine source est déjà démarrée : ordonner la séquence.
  - Ne pas oublier de surveiller l'état de l'onduleur (batterie, charge).


### M18 — Test d'intrusion externe (régulier et automatisé)

- **But** : vérifier **depuis Internet**, comme le ferait un attaquant, ce qui est réellement exposé : ports ouverts, services et versions visibles, certificats, en-têtes, filtres LAN-only effectifs, failles connues — une fois à la mise en service, puis automatiquement chaque mois et après chaque changement d'exposition (M14/M15).
- **Cadre** : ne tester **que** ses propres adresses et domaines (IP publique du foyer, `*.exemple.fr`). Jamais un tiers, jamais le serveur d'un fournisseur. Tests non destructifs uniquement (pas de déni de service, pas d'exploitation). Un test lancé depuis le LAN ne vaut rien (effet « hairpin ») : il doit partir de l'extérieur.
- **Composants suggérés** :
  - **Exécuteur externe** : un workflow **GitHub Actions** planifié dans un dépôt privé (les machines de GitHub sont hors du réseau, gratuites pour cet usage), ou un petit serveur loué à l'heure, ou un téléphone en 4G/5G pour les vérifications manuelles.
  - **Outils** : `nmap` (ports TCP les plus courants + UDP du VPN, détection de versions), `testssl.sh` (TLS, certificats, protocoles), `nuclei` (modèles de vulnérabilités connues, sévérités moyenne à critique, sans modèles intrusifs), `curl` (codes attendus par adresse : public → 200, LAN + VPN → 403, nom inconnu → connexion fermée), vérification des en-têtes de sécurité.
  - **Surface publique passive** : journaux de transparence des certificats (crt.sh) pour voir quels noms de sous-domaines sont publics ; DNS public de la zone ; moteurs type Shodan/Censys sur l'IP publique.
  - Rapport envoyé par le relais de notifications (M4) et archivé dans le dépôt de suivi.
- **Prérequis** : M15 (exposition) ; liste de référence des noms et du comportement attendu par adresse (fichier versionné `exposition_attendue.yaml` : nom → public / lan_vpn / ferme) ; M4 pour le rapport ; M9 pour consigner les écarts.
- **Questions spécifiques** :
  - Quelles adresses et quels noms sont dans le périmètre (et rien d'autre) ?
  - Accord pour un scan mensuel automatique depuis GitHub Actions (ou autre exécuteur externe) ?
  - Le pare-feu applicatif doit-il bannir l'exécuteur pendant le test (comportement réel, recommandé) ou faut-il un mode « détection seule » pour voir toute la surface ?
  - Le fournisseur d'accès interdit-il les scans vers sa propre IP dans ses conditions ? (rarement, mais à vérifier)
- **Tests d'acceptation** :
  - Le rapport ne montre **aucun port ouvert hors liste** (typiquement 80/443 et éventuellement le port UDP du VPN).
  - Chaque nom de `exposition_attendue.yaml` a le comportement attendu ; tout écart fait échouer le workflow et envoie une alerte.
  - TLS : note A ou mieux, aucun protocole obsolète, certificat valide plus de 15 jours.
  - Aucune bannière ne révèle logiciel/version (pages d'erreur neutres) ; aucun constat `nuclei` de sévérité élevée ou critique.
  - La transparence des certificats ne révèle pas de noms internes inattendus (intérêt du wildcard).
  - Un essai de force brute léger (quelques dizaines de requêtes sur une page de connexion publique) est bien freiné par la limitation de débit.
- **Pièges connus** :
  - Le pare-feu applicatif **bannit l'exécuteur** au milieu du test : c'est le comportement souhaité ; ne pas conclure « tout est fermé » sans regarder si le bannissement a eu lieu (consigner l'heure, vérifier les journaux du proxy).
  - Les adresses IP des exécuteurs GitHub changent à chaque fois : ne pas les mettre en liste blanche.
  - Des **enregistrements DNS publics pointant vers des IP privées** (parade du piège « DNS IPv6 de la box », M15) révèlent les noms des services internes : c'est un compromis assumé, à consigner dans le DAT.
  - Les certificats individuels (non wildcard) publient le nom de chaque service dans la transparence des certificats.
  - Ne jamais mettre de mot de passe ou de clé dans le workflow : seule une clé du relais de notifications, en secret du dépôt, est nécessaire.

---

## 4. Ordre de déploiement recommandé et justification

Principe directeur : **le filet avant les services**. On ne migre ou n'ajoute un service que lorsque sa perte est récupérable et que sa panne est signalée. Chaque étape se termine par ses tests d'acceptation (section 3) et une entrée dans le fichier de suivi.

### Étape 0 — Préparation (avant toute installation)
- Coffre de mots de passe opérationnel (M3) : sans lui, aucun secret ne peut être stocké proprement, et les étapes suivantes en produisent (clés S3, jetons de notification, mots de passe de service).
- Fichier de suivi créé, dépôt git initialisé pour les scripts et configurations.
- Inventaire automatique initial (section 5) exécuté et archivé : c'est la référence « avant ».
- *Justification* : tout le reste dépend du coffre et de la traçabilité ; un inventaire « avant » permet de prouver ce qui a changé.

### Étape 1 — Filet de sécurité
1. **M1 — Sauvegarde nocturne des VM/conteneurs** : d'abord limiter la casse d'une erreur de manipulation.
2. **M2 — Copie hors site chiffrée** : une sauvegarde locale ne protège ni de l'incendie, ni du vol, ni d'un rançongiciel qui chiffre le NAS.
3. **M4 — Relais de notifications** : sans canal de signalement, les échecs des étapes 1 et 2 restent silencieux.
4. **M11 — Surveiller le surveillant** (version minimale : battement de cœur vers un système indépendant) : à poser dès que M4 existe, car un relais de notifications peut lui-même tomber.
- *Justification* : RPO/RTO ne sont tenus que si sauvegarde, copie hors site et alerte fonctionnent ensemble. Tester une restauration réelle (M1 et M2) est la condition de sortie de cette étape.

### Étape 2 — Visibilité et mémoire
5. **M8 — Logs centralisés** (battement de cœur par machine, alertes dédoublonnées).
6. **M9 — Base de connaissances** : consigner les pièges rencontrés dès l'étape 1 (tmpdir des conteneurs non privilégiés, saturation NFS, etc.).
- *Justification* : sans logs, les pannes des étapes suivantes sont invisibles ; sans base de connaissances, les mêmes pièges se répètent. Ces deux modules ne modifient pas les services et peuvent être déployés sans risque.

### Étape 3 — Services
7. **M14 — Accès distant sans exposition** (VPN maillé, DNS, certificats) : à faire avant d'exposer quoi que ce soit, pour que les services restent « LAN + VPN ».
8. **M15 — Reverse proxy / pare-feu applicatif** avec filtres LAN-only.
9. **M5 — Photos**, **M6 — Documents** (avec LLM local pour le classement), **M7 — Ménage du NAS** : le ménage après la migration des données, jamais avant.
- *Justification* : l'accès distant et le proxy conditionnent la sécurité de tous les services ; les services ne sont migrés qu'une fois leur sauvegarde (étape 1) vérifiée. M7 intervient en dernier car il supprime : il exige la copie hors site vérifiée et l'ordre de préférence validé par l'humain.

### Étape 4 — Automatisation
10. **M10 — Agent de maintenance** (mises à jour nocturnes après sauvegarde, retour arrière automatique, un nœud par nuit).
11. **M12 — Watchdog domotique** et **M13 — Contrôle quotidien avec rapport unique du matin**.
- *Justification* : l'automatisation ne s'active que lorsque sauvegardes, logs et alertes sont fiables ; sinon elle aggrave les pannes au lieu de les corriger. L'interrupteur d'arrêt de M10 doit être testé avant la première mise à jour automatique.

### Étape 5 — Résilience avancée
12. **M16 — Réplication du stockage / haute disponibilité** (si le besoin RTO le justifie).
13. **M17 — Redémarrage automatique après coupure** et réveil réseau du NAS.
- *Justification* : ces modules ajoutent de la complexité (DKMS, quorum, réplication) ; ils se déploient quand le reste est stable et documenté. M17 se teste par une coupure réelle planifiée, pas par simulation.

### Règles transverses
- Une étape ne commence pas avant que les tests d'acceptation de la précédente soient repassés avec succès.
- Toute étape produit : scripts versionnés, entrée dans la base de connaissances, mise à jour du fichier de suivi, mise à jour de l'inventaire.
- Les actions de maintenance et les basculements se font la nuit, après les sauvegardes.

## 5. Phase finale obligatoire

### 5.1 Analyse de l'installation réelle
Avant de rédiger les livrables, exécuter un inventaire automatique (lecture seule, sans secret en clair dans les sorties) :
- **Machines** : hyperviseurs, nœuds, NAS, switches, onduleurs, box ; modèles, CPU, RAM, disques, cartes réseau, versions d'OS et d'hyperviseur.
- **Services** : VM et conteneurs (nom, image/version, ports, volumes, politique de redémarrage), applications, domotique.
- **Stockage** : pools ZFS/LVM/RAID, systèmes de fichiers, espace utilisé/libre, disques internes inutilisés, montages NFS/SMB, réplication en place.
- **Réseau** : plan d'adressage observé, VLAN, DHCP, DNS local, reverse proxy, certificats, VPN, ports exposés, IPv6.
- **Flux** : sauvegardes planifiées (quoi, où, quand, rétention), copies hors site, notifications configurées, journaux centralisés.
- **Écarts** : comparer avec l'inventaire « avant » (étape 0) et avec le fichier de suivi ; lister ce qui a été décidé mais non déployé.

L'inventaire est archivé dans le dépôt git (sans secret) et sert de source unique aux livrables.

### 5.2 DAT — Dossier d'Architecture Technique
Sommaire imposé, à respecter tel quel :

1. **Contexte et objectifs** — situation initiale, objectifs, contraintes (RPO/RTO, budget, autonomie acceptée).
2. **Périmètre** — ce qui est couvert, ce qui ne l'est pas, limites connues.
3. **Inventaire matériel** — machines, disques, réseau, onduleur, avec versions.
4. **Architecture logique** — hyperviseur, VM/conteneurs, services, dépendances.
5. **Réseau et sécurité** — zones, plan d'adressage, DNS, VPN, reverse proxy, ce qui est exposé, certificats.
6. **Stockage** — pools, RAID, NAS, réplication, espace libre, disques réservés aux sauvegardes.
7. **Sauvegardes** — tableau obligatoire :

   | Quoi | Où | Quand | Rétention | Chiffrement | Dernier test de restauration |
   |------|----|-------|-----------|-------------|------------------------------|
   | (une ligne par sauvegarde) | | | | | date + résultat |

8. **Supervision et alertes** — battements de cœur, règles, dédoublonnage, canaux, heures de silence.
9. **Notifications** — relais, destinataires, canaux, tests de livraison réels effectués.
10. **Matrice RPO/RTO par service** — tableau service / RPO cible / RPO réel / RTO cible / RTO réel / écart.
11. **Risques et points uniques de défaillance** — liste avec probabilité, impact, mitigation, statut.
12. **Procédures** — reprise après sinistre, restauration (par type de donnée), ajout d'une machine.
13. **Versions figées et décisions** — versions volontairement figées, décisions prises et leur justification, date.
14. **Annexes** — inventaires, schémas, références vers la base de connaissances.

### 5.3 Schémas d'architecture (Mermaid)
Produire au minimum les cinq schémas suivants, sans secret (pas de mot de passe, clé, jeton). Dans le dépôt **privé**, les vraies adresses et noms sont utiles et autorisés ; dans une éventuelle version publique, ils sont remplacés par des génériques (192.168.X.Y, exemple.fr) :

- **Vue physique** : machines, disques, NAS, onduleur, switches, box, liens.
- **Vue réseau** : zones LAN / stockage / VPN / Internet, flux autorisés entre zones.
- **Flux de sauvegarde** : VM/conteneurs → stockage de sauvegarde → copie hors site chiffrée ; rétention et planification.
- **Flux de logs et d'alertes** : machines → collecteur → stockage des logs → règles → Alertmanager → relais de notifications.
- **Flux de notifications** : relais → canaux (Telegram/ntfy/e-mail/domotique) → destinataires ; battement de cœur vers le système indépendant.

Chaque schéma est accompagné d'une légende courte et d'un renvoi à la section du DAT qu'il illustre.

### 5.4 Règles de rédaction des livrables
- Aucun secret : uniquement des références (« clé dans le coffre, entrée *s3-hors-site* »).
- Chaque affirmation technique renvoie à une preuve : sortie de test, date de restauration, entrée de la base de connaissances.
- Les écarts entre cible et réel sont explicites, avec la décision associée (accepter, corriger, reporter).
- Les livrables sont versionnés dans git ; le DAT porte un numéro de version et une date.

### 5.5 Publication des livrables
- Dépôt **privé** : `docs/DAT.md` (schémas Mermaid intégrés, rendus directement par GitHub), `docs/schemas/*.md` si besoin de vues séparées, `README.md` servant d'index (état, liens vers le DAT, la base de connaissances, le suivi), étiquette git `dat-vX.Y` à chaque version validée.
- Avant chaque envoi : `gitleaks` (ou équivalent) **et** recherche des mots de passe connus du coffre dans les fichiers ajoutés ; tout constat bloque l'envoi.
- Version publique (seulement si demandée au bloc J) : dépôt **séparé**, généré à partir du privé en remplaçant noms, domaine, adresses, fournisseurs et e-mails par des génériques ; contrôle anti-fuite automatique sur la liste fournie par l'humain + relecture par l'humain avant de rendre le dépôt public. Ne jamais rendre public le dépôt privé lui-même (son historique contient tout).
- Pas de GitHub Pages pour le DAT : une page publiée est publique.

## 6. Annexes

### 6.1 Modèle de fiche de base de connaissances
Fichier Markdown versionné, un fichier par piège ou incident, nommé `AAAA-MM-JJ-slug.md`.

```markdown
# Titre court du piège

- **Date** : AAAA-MM-JJ
- **Machine / service** : (nom générique)
- **Versions concernées** : (versions figées ou plage)
- **Symptômes** : ce qui est observable (message exact, journal, alerte)
- **Cause** : explication technique
- **Détection** : comment le problème est repéré (règle, battement de cœur, test)
- **Correctif** : action appliquée, commande ou configuration (sans secret)
- **Actions autorisées** : ce que l'agent de maintenance peut faire seul
- **Actions interdites** : ce qui exige une validation humaine
- **Prévention** : test ou contrôle ajouté
- **Références** : liens internes, numéro d'incident
```

Contrôles automatiques sur chaque fiche : format des champs obligatoires, absence de secret (motifs de clés, jetons, mots de passe), date valide.

### 6.2 Modèle de fichier de suivi
Fichier unique `suivi.md`, versionné, mis à jour à chaque question, décision et action.

```markdown
# Fichier de suivi — Kit infra maison résiliente

## État général
- Étape en cours : (0 à 5)
- Dernière mise à jour : AAAA-MM-JJ
- Blocages : (liste ou « aucun »)

## Réponses de l'entretien
| Bloc | Question | Réponse | Date |
|------|----------|---------|------|
| A | ... | ... | ... |

## Décisions
| Date | Décision | Justification | Statut |
|------|----------|---------------|--------|
| ... | ... | ... | acceptée / reportée / refusée |

## Modules
| Module | Statut | Date | Tests d'acceptation |
|--------|--------|------|---------------------|
| M1 | oui / non / plus tard | ... | réussis / échoués / non lancés |

## Actions réalisées
| Date | Action | Machine | Résultat | Preuve |
|------|--------|---------|----------|--------|
| ... | ... | ... | ... | (chemin du journal, empreinte) |

## Questions ouvertes
- ...
```

### 6.3 Exemple de workflow de test d'intrusion externe (GitHub Actions, dépôt privé)

```yaml
# .github/workflows/intrusion-externe.yml — à adapter ; ne cibler QUE ses propres adresses
name: test-intrusion-externe
on:
  schedule: [{cron: "17 4 3 * *"}]   # le 3 de chaque mois, 04:17 UTC
  workflow_dispatch: {}
jobs:
  scan:
    runs-on: ubuntu-latest
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@v4
      - name: Outils
        run: |
          sudo apt-get update -qq && sudo apt-get install -y -qq nmap
          git clone --depth 1 https://github.com/drwetter/testssl.sh.git
          go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
      - name: Ports et versions
        run: nmap -Pn -sV --top-ports 1000 -oN nmap.txt "${{ vars.IP_PUBLIQUE }}"
      - name: TLS
        run: ./testssl.sh/testssl.sh --quiet --severity MEDIUM --jsonfile tls.json "https://${{ vars.NOM_PUBLIC }}" || true
      - name: Comportement attendu par nom (public / lan_vpn / ferme)
        run: python3 verifier_exposition.py exposition_attendue.yaml   # script versionné : curl par nom, codes attendus
      - name: Vulnérabilités connues
        run: ~/go/bin/nuclei -u "https://${{ vars.NOM_PUBLIC }}" -severity medium,high,critical -etags intrusive,dos -o nuclei.txt || true
      - name: Rapport
        if: always()
        run: |
          python3 resumer_rapport.py nmap.txt tls.json nuclei.txt > rapport.txt
          curl -sf --data-binary @rapport.txt "${{ secrets.URL_RELAIS_NOTIFICATIONS }}"
      - uses: actions/upload-artifact@v4
        if: always()
        with: {name: rapport-intrusion, path: "*.txt"}
```
Le relais de notifications (M4) doit alors être joignable depuis Internet de façon restreinte (chemin dédié, clé longue, limitation de débit) — ou le rapport est simplement consulté dans GitHub.

### 6.4 Liste de contrôle finale (tests à repasser)
À exécuter avant de déclarer l'installation terminée ; chaque ligne est cochée avec date et preuve.

**Filet de sécurité**
- [ ] Sauvegarde nocturne : rapport présent, compte réel des réussites vérifié, échec simulé détecté.
- [ ] Restauration réelle d'une VM et d'un conteneur depuis la sauvegarde locale : succès.
- [ ] Copie hors site : dernière exécution réussie, chiffrement vérifié côté client, rétention conforme.
- [ ] Restauration réelle depuis la copie hors site : succès.
- [ ] Clés d'accès hors site : date d'expiration connue, procédure de rotation documentée.
- [ ] Phrase de chiffrement présente dans le coffre ET sur papier.

**Coffre et secrets**
- [ ] Coffre accessible, sauvegarde chiffrée en double, plan B hors ligne testé.
- [ ] Aucun secret en clair dans les scripts, journaux, dépôts git, documents (vérification automatique).

**Notifications et surveillance**
- [ ] Livraison réelle testée sur chaque canal et chaque destinataire (y compris groupe).
- [ ] Alerte de test reçue, dédoublonnée (une par règle et par hôte toutes les 6 h).
- [ ] Battement de cœur par machine visible ; arrêt simulé d'une machine → alerte reçue.
- [ ] Battement de cœur de bout en bout reçu par le système indépendant ; panne du relais → alerte par l'autre canal.
- [ ] Heures de silence respectées ; rapport unique du matin reçu.

**Services**
- [ ] Photos : bibliothèque externe en lecture, envois téléphone, partage partenaire, quasi-doublons détectés.
- [ ] Documents : import, classement par LLM local, droits par utilisateur, vue dédiée, export quotidien `document_exporter` vérifié.
- [ ] Ménage : filet hors site vérifié avant toute suppression, journal des suppressions présent, ordre de préférence validé.
- [ ] Accès distant : services joignables via VPN uniquement, rien d'exposé hors VPN/proxy.
- [ ] Reverse proxy : filtres LAN-only actifs, version figée testée.

**Automatisation**
- [ ] Agent de maintenance : mise à jour de test avec instantané, contrôle de santé, retour arrière automatique la nuit même.
- [ ] Un seul nœud par nuit ; DKMS construit avant toute mise à jour de nœud.
- [ ] Interrupteur d'arrêt testé.
- [ ] Watchdog domotique : autoremédiation graduée testée, escalade vers alerte humaine.
- [ ] Redémarrage après coupure testé par coupure réelle planifiée ; réveil réseau du NAS opérationnel.

**Test d'intrusion externe**
- [ ] M18 lancé depuis l'extérieur après le déploiement de l'exposition : aucun port hors liste, comportement attendu par nom, TLS correct, aucun constat élevé/critique.

**Documentation et livrables**
- [ ] DAT et schémas poussés dans le dépôt **privé**, étiquette de version posée, contrôle anti-secret passé ; version publique éventuelle anonymisée et relue par l'humain.
- [ ] Inventaire final à jour, écarts avec l'inventaire initial listés.
- [ ] DAT complet selon le sommaire imposé, versionné, sans secret.
- [ ] Cinq schémas Mermaid présents et cohérents avec le DAT.
- [ ] Base de connaissances : fiches de tous les pièges rencontrés, vérificateur de format et de secrets passé.
- [ ] Fichier de suivi à jour : toutes les décisions et actions tracées.
- [ ] Procédures de reprise après sinistre, de restauration et d'ajout de machine rédigées et relues.


