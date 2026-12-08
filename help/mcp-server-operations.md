---
title: Opérations Marketo Engage MCP et exemples d’invites
description: Découvrez les outils de MCP de Marketo Engage et adaptez des exemples d’invite pour les programmes, les campagnes, les audiences, les formulaires et les rapports marketing avec un assistant d’IA.
autotag-review: '2026-06-02T13:31:42.084Z'
TQID: 'https://experienceleague.adobe.com/qvrWbHOCsCCHctduNDxMhkE8JAKxZk8FCYfKvzxfcYA'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
source-git-commit: e8c0d5ecda58ff6636cd630f50fc88aa1276f119
workflow-type: tm+mt
source-wordcount: '2242'
ht-degree: 0%
---

# [!DNL Marketo Engage] opérations MCP et exemples d’invites

Découvrez [!DNL Marketo Engage] opérations MCP et adaptez ces invites à votre instance.

Pour la configuration, voir [Serveur MCP](mcp-server.md).

## Découvrir les opérations disponibles {#supported-operations}

Demandez à votre assistant connecté de découvrir les outils actuels :

* « Utilisez l’outil Marketo MCP `list_tool_categories` pour répertorier les catégories d’opérations disponibles. »
* « Utilisez l’outil Marketo MCP `search_tools` pour rechercher les opérations de gestion des campagnes intelligentes. »

Remplacez la deuxième tâche selon vos besoins. Si les outils de détection ne sont pas disponibles, demandez à l’assistant de répertorier ses [!DNL Marketo] outils MCP.

Les résultats dépendent de vos autorisations, fonctionnalités d’instance et restrictions du client. Il ne s’agit pas d’une référence d’API REST complète.

Pour les connexions qui utilisent les informations d&#39;identification du client [!DNL Marketo], les fonctionnalités suivantes ne sont pas prises en charge :

* Outils SMS
* Outils de notification push
* Message in-app et outils de programme in-app
* Planification de campagnes intelligentes avec `schedule_smart_campaign`
* Outils de gestion des utilisateurs

L’opération `schedule_campaign` prise en charge planifie des campagnes par lots dans des programmes, mais ne déclenche pas de campagnes. Les modifications peuvent nécessiter une confirmation et des autorisations supplémentaires.

## Utiliser les exemples d’invites

Remplacez les espaces réservés entre crochets par vos valeurs . Pour Analytics, incluez les [définitions de rapports](#reporting-definitions-and-limits) pertinentes. La disponibilité des outils varie.

Démarrez chaque tâche avec cette instruction partagée :

« Utilisez Marketo MCP. Découvrez les outils et les schémas requis, résolvez les noms en identifiants et posez des questions sur les correspondances ambiguës. Affichez les modifications et attendez l’approbation, puis lisez à nouveau les paramètres enregistrés. Nécessite une autorisation distincte pour activer, approuver des ressources, planifier, envoyer ou partager des données en externe. Signalez les échecs et les actions non prises en charge sans remplacer une autre action. »

* Testez dans un espace de travail de test lorsque cela est possible. Les invites ne remplacent pas les autorisations ou les contrôles d&#39;approbation client.
* Vérifiez les types d’objet et les ID. Les identifiants de différents types d’objet ne sont pas interchangeables.
* Gardez les rapports en lecture seule. Récupérer toutes les pages, dédupliquer par ID stables et divulguer les résultats incomplets.
* Demandez uniquement les champs nécessaires. Conserver les exportations de leads dans des emplacements approuvés et partager les agrégats par défaut.
* Les fichiers et les tableaux de bord nécessitent des outils distincts, de même que les intégrations CRM et [!DNL Slack].

## Exemples d’invites par persona {#prompt-examples}

Choisissez une tâche et ajoutez le préfixe à l&#39;instruction partagée.

| Persona | Exemples de prompts |
| ------- | --------------- |
| Utilisateur ou utilisatrice marketing | [Création d’un programme de webinaire](#create-a-webinar-program)<br>[Création d’une audience engagée](#build-an-engaged-audience)<br>[Rapport sur l’acquisition de prospects](#report-on-lead-acquisition)<br>[Comparaison des performances des e-mails](#compare-email-performance)<br>[Étude d’un parcours de prospects](#investigate-a-lead-journey) |
| Administrateur | [Cloner un programme régional](#clone-a-regional-program)<br>[Mettre à jour les métadonnées de la campagne](#update-campaign-metadata)<br>[Auditer une audience de réengagement](#audit-a-re-engagement-audience)<br>[Rechercher un parcours de prospect](#investigate-a-lead-journey) |
| Développeur | [Modifier une étape d’attente de campagne](#change-a-campaign-wait-step)<br>[Rapport sur l’acquisition de leads](#report-on-lead-acquisition)<br>[Préparer une révision de formulaire](#prepare-a-form-revision) |

### Créer un programme de webinaire

« Préparez un programme de webinaire nommé [nom du programme] dans le [dossier marketing parent] dans [espace de travail] pour la date et l’heure du [webinaire, fuseau horaire compris].

1. Vérifiez les types pris en charge, les canaux et les balises requises. Utilisez Event ou EventWithWebinar uniquement avec un canal et une intégration compatibles.
1. Vérifiez que le parent a `folderType='Marketing Folder'`, `isSystem=false` et un parent non nul. Recherchez les noms de programme en double.
1. Proposez les paramètres et les balises du programme pour [région], [produit] et [propriétaire]. Après approbation, créez le shell et renvoyez son identifiant, les paramètres enregistrés et l’URL si elle est disponible.
1. Répertorier les configurations et les contrôles qualité restants. Ne décrivez pas le shell comme un webinaire configuré. »

### Clonage d’un programme régional

« Préparez une copie régionale du [modèle de programme] en tant que [nom du nouveau programme] dans le [dossier de destination], [espace de travail].

1. Inspectez la source et les ressources enfants, y compris les jetons. Vérifiez les canaux valides, les balises requises et les doublons de destination.
1. Proposez des balises pour [région], [produit] et [propriétaire]. Marquez les liens hérités et les détails de l’expéditeur, ainsi que les campagnes actives ou planifiées.
1. Après approbation, clonez une fois. Vérifiez la destination avant de retenter des résultats incertains. Créez [le nom, la valeur et le type du jeton] uniquement en cas d’absence ; ne supposez pas que `create_token` met à jour les jetons.
1. Renvoyez l’ID de programme, l’inventaire des ressources et les modifications régionales restantes. Vérifiez les états de campagne hérités. Ne pas lancer. »

### Mise à jour des métadonnées de campagne

« Inspectez [le nom ou l’ID de campagne] dans [l’espace de travail], y compris son programme parent, la liste dynamique possédée par la campagne avec les règles configurées, le flux et les exécutions planifiées.

1. Proposez le nom [nouveau nom], la description [nouvelle description] et `dedupByEmail` [vrai ou faux]. Expliquez comment la déduplication affecte les enregistrements partageant un e-mail.
1. Après approbation, mettez à jour les métadonnées uniquement. Conservez l’audience et le flux, et vérifiez les valeurs enregistrées.
1. Évaluez une exécution distincte à [date, heure et fuseau horaire] uniquement pour une campagne par lots dans un programme. Vérifiez l’éligibilité des audiences, la préparation des ressources et les exécutions en double. Renvoyer le nombre de qualifications, les bloqueurs, les plannings existants et l’heure UTC proposée.
1. Demander une approbation de planification distincte et vérifier l&#39;exécution enregistrée. La planification par lots ne s’applique pas aux campagnes de déclenchement. »

### Modification d’une étape d’attente de campagne

« Modifiez uniquement le choix par défaut de [Étape ou position d’attente] dans l’[ID de campagne], [espace de travail], en [durée et unité].

1. Identifiez l’étape et les identifiants de choix par défaut. Vérifiez les paramètres pris en charge et les contraintes de durée. Utilisez des ID de contrainte au niveau du type, et non des ID d’attribut d’instance, ainsi que le codage de valeur requis.
1. Affichez la différence. En cas d’activité ou de planification, commencez par convenir d’une approche de maintenance. Ne supposez pas que la désactivation soit prise en charge ou que cela replanifie des personnes qui attendent déjà.
1. Après approbation, mettez à jour le choix par défaut et vérifiez sa durée et son unité. Vérifiez que les branches, les conditions et les autres étapes restent inchangées. »

### Créer une audience engagée

« Préparez le nom de la liste dynamique [list] dans [le dossier ou programme parent], [l’espace de travail], pour les personnes commercialisables dans [le pays ou la région] qui ont cliqué sur un lien dans [les ID d’e-mail de produit] ou rempli [les ID de formulaire de produit] au cours des 90 jours se terminant le [à la date et à l’heure, fuseau horaire compris].

1. Résolvez les filtres et les identifiants de ressources. Appliquer la [politique ou le champ de consentement] ; une adresse e-mail seule n’établit pas le consentement.
1. Proposez des règles d’éligibilité avec des suppressions désabonné, marketing suspendu et e-mail non valide. Utiliser l’éligibilité `AND` (clic par e-mail `OR` formulaire rempli). Définissez la gestion des nulls.
1. Après approbation, configurez toutes les règles et la logique personnalisée avec la fenêtre UTC exacte, en remplaçant les contraintes de date par défaut.
1. Vérifiez les règles et les dates enregistrées avant de renvoyer le nombre éligible. N’utilisez pas de liste vide ou non vérifiée comme audience. »

### Auditer une audience de réengagement

« Audit de la liste dynamique [Smart List ID] dans [workspace] pour les personnes éligibles de la [région] qui ont été créées avant la fenêtre de 90 jours se terminant le [ à la date et à l’heure, y compris le fuseau horaire], et qui n’ont ni cliqué sur un e-mail marketing ni rempli un formulaire marketing pendant cette fenêtre.

1. Examinez les règles, les dates et les dépendances. Comparez le consentement et les suppressions avec la [politique de consentement]. Divulguer les consommateurs inconnus.
1. Proposer une logique : `AND` éligible créé avant que la fenêtre `AND NOT` ne clique dans la fenêtre `AND NOT` ne remplisse un formulaire dans la fenêtre. Cela n’exclut pas d’autres engagements.
1. Conserver les critères non liés. Pour les listes partagées ou actives, demandez si vous souhaitez cloner vers la [destination approuvée] ou la modifier sur place.
1. Après approbation, appliquez les modifications, vérifiez les paramètres et comparez les nombres. Signaler les dépendances non résolues. Ne reconnectez pas les campagnes ou n’envoyez pas de messages. »

### Rapport sur l&#39;acquisition de leads

« Générez un rapport en lecture seule sur l’acquisition et l’engagement des prospects pour [l’espace de travail ou la portée] au cours des 90 jours se terminant le [à la date et à l’heure, fuseau horaire compris]. Utilisez le [fuseau horaire de création de rapports] pour les groupes hebdomadaires.

1. Confirmez les champs, les types d’activité et la portée. Signalez les restrictions de portée non prises en charge plutôt que d’inclure des données non liées.
1. Extrayez les prospects par temps de création en blocs de 31 jours au maximum. Mettre en file d’attente et interroger les tâches avec une interruption limitée, puis récupérer les fichiers. Dédupliquer par ID de lead et appliquer la fenêtre UTC.
1. Afficher l&#39;acquisition hebdomadaire et les groupes [source, région ou produit]. Incluez les taux de champs manquants et la qualification actuelle à l’aide de la [définition de qualification].
1. Récupérez les activités de clic sur les cohortes et de remplissage de formulaire. Séparer le décompte des événements des personnes uniques et calculer la part engagée. Ne pas généraliser à l’ensemble de la base de données.
1. Renvoie des tables, des mappages de champs, la couverture et trois résultats. Incluez un fichier CSV si des outils de fichiers sont disponibles. »

### Comparer les performances des e-mails

« Analysez l’étendue de [l’e-mail ou du programme] sur les 90 jours se terminant le [en fonction de la date et de l’heure, y compris le fuseau horaire], avec les tendances hebdomadaires dans le [fuseau horaire de rapport]. Ne modifiez pas les enregistrements de ressources ou de leads.

1. Résolvez les ID d’e-mail et les types d’activités. Récupérez toutes les pages pour les envois, les diffusions, les ouvertures, les clics, les bounces et les désabonnements dans la fenêtre UTC et la portée des ressources.
1. Signaler le nombre d&#39;événements et des personnes distinctes par e-mail. Séparez les programmes d’ouverture et les programmes de clic bruts des taux de cohortes de destinataires définis ci-dessous.
1. Classement des e-mails satisfaisant [nombre minimum de diffusions]. Renvoyer les tableaux hebdomadaires et les e-mails, un fichier CSV si disponible et trois recommandations.
1. Divulguer les limites de tracking et d’attribution. Filtrer les robots ou attribuer des envois individuels uniquement avec des champs fiables. Ne revendiquez pas la parité avec le rapport natif Performances des emails . »

### Recherche d’un parcours de prospect

« Créez un aperçu d’interaction en lecture seule de 90 jours pour l’e-mail ou l’ID de [lead], se terminant à [à la date et à l’heure, y compris le fuseau horaire], éventuellement limité à [la portée du programme].

1. Résolvez l’ID de prospect et les types d’activité disponibles. Demandez à la personne à inspecter si l’e-mail correspond à plusieurs identifiants.
1. Récupérez les interactions enregistrées, y compris les activités de programme et de liste. Inclure les modifications du cycle de vie ou du score uniquement lorsqu’elles sont disponibles
1. Créez une chronologie dans le [fuseau horaire de création de rapports] et résolvez les identifiants de ressources. Résumez les nombres et le premier et le dernier engagement observé, avec les champs actuels pertinents.
1. Distinguer l’historique enregistré de l’état actuel et révéler les lacunes. Renvoyer un résumé et un fichier CSV chronologique si disponible. Omettez les informations personnelles non liées. Ne vous inscrivez pas, n’attribuez pas de score ou ne contactez pas le lead. »

### Préparer une révision de formulaire

« Préparez une copie révisée du [nom ou de l’ID du formulaire source] en tant que [nouveau nom du formulaire] dans le [dossier ou programme de destination], [espace de travail], sans le publier.

1. Examinez les paramètres et les dépendances. Résolvez les champs d’API E-mail et Société et recherchez les doublons de destination.
1. Proposez l’e-mail obligatoire, l’entreprise facultative et les libellés ci-dessus avec les entrées [libellés approuvés pour la confidentialité et le texte d’aide]. Conservez tous les autres paramètres, y compris le consentement et le comportement de remerciement.
1. Après approbation, clonez et appliquez les modifications convenues. Vérifiez par rapport à la source et renvoyez l’ID du formulaire, l’URL si disponible et les écarts de vérification.
1. Répertorier les contrôles d’envoi manuels pour la validation des champs, l’état du visiteur et le consentement. Incluez des valeurs masquées et une navigation de remerciement. Laissez la publication et le remplacement intégré en attente ; les lectures de configuration ne vérifient pas les envois. »

## Exemples de workflows supplémentaires

Utilisez ces invites avec l&#39;instruction partagée.

| Tâche | Exemple de prompt |
| ---- | -------------- |
| Inspecter l’instance | « Dans [workspace], résumez les dossiers, types de programmes, canaux et balises disponibles relatifs à [la tâche marketing]. Ne modifiez pas les données. » |
| Création d’un programme et d’une campagne | « Proposez le programme [nom du programme] avec [type de programme et canal] dans [l’espace de travail et le dossier], ainsi que le [nom de campagne] de la campagne intelligente. Découvrez comment configurer la campagne en tant qu’exécutable et référencer [le nom ou l’ID de liste dynamique]. Afficher les étapes et les bloqueurs pris en charge, puis attendre l’approbation. Ne l’exécutez pas et ne la planifiez pas. » |
| Mettre à jour les listes dynamiques partagées | « Recherchez les listes dynamiques utilisées par [programmes] et proposez d’ajouter [filtres]. Signalez les consommateurs connus et les lacunes en matière de découverte. Affichez chaque différence de règle et de logique et proposez des clones pour les listes partagées en direct. Attendez l’approbation avant d’apporter des modifications. » |
| Déplacer une liste statique | « Dans le Workspace par défaut, inspectez la liste statique Directeurs marketing NA dans le Programme de fidélisation NA sous Programmes marketing actifs . Proposez de le déplacer vers le programme d’aide préscolaire des États-Unis. Vérifiez les dépendances et les conflits de destination, confirmez qu’une opération de déplacement existe et attendez l’approbation. Ne remplacez pas la copie ou la suppression. » |
| Importer une liste statique | « Inspectez le fichier joint pour l’importer dans la liste statique NA Directeurs marketing dans le programme de formation des États-Unis, Workspace par défaut. Proposez des mappages de champs, une gestion des doublons, la création de liste requise et des mises à jour d’appartenance. Attendez la validation avant d’effectuer l’import. Si le chargement ou l’importation de fichier n’est pas disponible, signalez les étapes manuelles. » |
| Créer un formulaire | « Proposez un formulaire nommé Inviter des prospects techniques dans le programme de formation NA sous Programmes marketing actifs. Résolvez les noms d’API de champ pour le prénom, le nom, la société, l’adresse électronique et le titre de la fonction. Confirmez les champs obligatoires et les exigences de consentement avec moi. Attendez l’approbation avant de créer le formulaire et laissez-le dépublié. » |
| Comparer les résultats du CRM | « À l’aide des connexions Marketo et CRM approuvées, comparez [programmes] par [mesure de performances et période]. Proposez des clés de jointure et expliquez les limites d’attribution. Signalez les résultats de conversion agrégés et les enregistrements non correspondants. Ne prétendez pas qu’une interaction marketing a provoqué une vente. » |
| Préparer une remise de lead | « Trouve des prospects dans la portée [approuvée] avec des scores supérieurs à [seuil] qui ont été créés il y a plus de [âge en jours]. Renvoyer uniquement [les champs approuvés] et un résumé de la couverture. Si le fichier approuvé et les outils Slack sont connectés, préparez une feuille de calcul à l’[emplacement approuvé] et un message de brouillon pour [destinataire ou canal]. Vérifiez le destinataire et attendez une approbation distincte avant de partager. » |

## Définitions et limites des rapports

Incluez ces définitions dans les requêtes d’analyse.

### Fenêtres de temps et couverture

Une fenêtre de 90 jours équivaut à 90 fois 24 heures, et non à trois mois civils. Inclure le début et exclure la fin. Limites UTC du rapport et fuseau horaire de regroupement hebdomadaire.

Utiliser `createdAt` pour l’acquisition ; `updatedAt` mesure la modification, et non l’engagement. Les extractions de leads ne sont pas des exportations d’activité.

Vérifiez les limites de récupération, récupérez toutes les pages et dédupliquez-les par ID d’activité. Indiquez la couverture et la portée réelles, ainsi que les champs manquants et les limites de récupération. Étiqueter les résultats incomplets comme partiels.

### Mesures relatives aux e-mails

Mesurer les personnes uniques par e-mail dans la fenêtre, et non les envois individuels :

* **Destinataires envoyés :** ID de prospect distincts avec un envoi dans la fenêtre pour l’e-mail.
* **Destinataires diffusés :** destinataires envoyés qui disposent également d’une diffusion dans la fenêtre pour cet e-mail.
* **Ouvertures :** destinataires diffusés avec une fenêtre ouverte pour cet e-mail.
* **Cliceurs :** Les destinataires envoyés ont cliqué dans la fenêtre pour cet e-mail.

| Mesure | Définition |
| ------ | ---------- |
| Taux de diffusion unique observé | Destinataires diffusés divisés par les destinataires envoyés, exprimés en pourcentage. |
| Taux d’ouvertures uniques | Ouvertures divisées par les destinataires diffusés, exprimé en pourcentage. |
| Taux de clics publicitaires uniques | Clics divisés par les destinataires diffusés, exprimés en pourcentage. |
| Taux de clics à l’ouverture unique | Personnes des groupes d’ouvertures et de clics divisées par les ouvertures, exprimées en pourcentage. |

Utilisez N/A pour les dénominateurs nuls. Inclure les nombres bruts distincts et les nombres d’événements. Ne pas estimer les diffusions en soustrayant les rebonds des envois.

Signalez les événements non correspondants et le seuil de réponse ; les envois et les réponses peuvent se trouver de part et d’autre de la fenêtre. Divulguer les diffusions manquantes et les limites de tracking des proxys, des scanners ou des envois répétés.

### État actuel et historique

Les champs actuels et le nombre de listes dynamiques n’établissent pas le statut passé. Utiliser les activités conservées pour l’historique. Les événements de liste statique n’établissent pas l’historique d’abonnement à la liste dynamique et les événements manquants ne prouvent pas qu’une interaction ne s’est jamais produite.

Pour plus d’informations sur la façon dont les données sont traitées avec l’IA [!DNL Marketo] et le serveur MCP [!DNL Marketo Engage], voir [Informations sur les données](https://experienceleague.adobe.com/en/docs/marketo/using/product-docs/marketo-ai/data-information).