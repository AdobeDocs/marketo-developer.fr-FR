---
title: E-mails
feature: REST API
description: Utilisez l’API REST Marketo Asset pour récupérer les e-mails, gérer leur contenu et leur statut d’approbation, et inspecter les dépendances.
exl-id: b41a3ae5-2b25-4103-84b4-320fc2c44bd6
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
subfeature_v2:
  - id: cf1396d8-ab85-4e93-b35d-d9b573024abf
    internal-label: REST APIs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 653aace6d3cef4cb20c1e395a52bc85a03d2ee12
workflow-type: tm+mt
source-wordcount: '1631'
ht-degree: 10%
---
# E-mails

Les e-mails sont des enregistrements de ressources qui définissent les métadonnées des messages et leur configuration. Ils définissent également les paramètres et le statut de validation.

Consultez la [référence de point d’entrée de courrier électronique](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New)) pour le schéma d’API complet.

Les e-mails créés avec le nouveau concepteur d’e-mail peuvent apparaître dans les réponses de point d’entrée d’e-mail v1, telles que [Obtenir des e-mails](https://developer.adobe.com/marketo-apis/api/asset#operation/getEmailUsingGET) (`GET /rest/asset/v1/emails.json`). Certains champs peuvent être nuls ou incomplets. Pour obtenir des détails complets sur les ressources, utilisez les points d’entrée de cet article. Pour répertorier les e-mails, utilisez le [point d’entrée de filtre](#filter) (`GET /rest/asset/v2/email/filter`).

Les e-mails sont identifiés par leur ID de messagerie Marketo (par exemple, `146`). Utilisez cet identifiant dans le chemin d’accès et dans les champs suivants :

* `contentId`
* `assetId`
* `assetIds`

## En-têtes de requête {#access}

Pour authentifier les requêtes, envoyez un jeton d’accès dans l’en-tête `Authorization`. Voir [Authentification](authentication.md) pour plus de détails. Les requêtes nécessitent également l’en-tête `x-app-type`, défini sur `marketo` :

```text
Authorization: Bearer <access_token>
x-app-type: marketo
```

## Autorisations

Pour les utilisateurs utilisant uniquement l’API, les autorisations sont vérifiées par espace de travail. Le rôle d’API doit accorder l’autorisation dans l’espace de travail qui contient la ressource.

| Point d’entrée | Autorisation requise |
| --- | --- |
| [Obtenir un e-mail par ID](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_email) | Assets en lecture seule ou Assets en lecture-écriture dans l’espace de travail de l’e-mail |
| [Obtention En Masse D’E-Mails](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_email) | Assets en lecture seule ou Assets en lecture-écriture dans l’espace de travail de chaque e-mail |
| [Liste Des E-Mails](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_email) | Assets en lecture seule ou Assets en lecture-écriture dans l&#39;espace de travail demandé (ou dans l&#39;espace de travail de `folderId`) |
| [Créer Un E-Mail](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_email) | Assets en lecture-écriture dans l’espace de travail de destination |
| [Mettre à jour l&#39;e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_email) | Assets en lecture-écriture dans l’espace de travail de l’e-mail |
| [Cloner L&#39;E-Mail](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_email) | Lecture-écriture d’Assets dans les espaces de travail de l’e-mail source et de destination |
| [Mettre À Jour Le Statut Des E-Mails](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_email) | Assets en lecture-écriture dans l’espace de travail de l’e-mail |
| [Supprimer l&#39;e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_email) | Assets en lecture-écriture dans l’espace de travail de l’e-mail |
| [Supprimer En Bloc Des E-Mails](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_email) | Lecture-écriture d&#39;Assets dans l&#39;espace de travail de chaque email |
| [Obtenir L&#39;E-Mail Utilisé Par](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_email) | Assets en lecture seule ou Assets en lecture-écriture |
| [Obtenir En Masse Les E-Mails Utilisés Par](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_email) | Assets en lecture seule ou Assets en lecture-écriture |

Lorsqu’une requête fournit `workspaceId` avec un `folderId` ou un `programId`, le `workspaceId` doit correspondre à l’espace de travail de ce dossier ou programme.

## Réponses

Les réponses réussies contiennent `success`, `requestId` et, pour la plupart des points d’entrée, un `result`. La plupart des points d’entrée renvoient `result` sous la forme d’un tableau de [objets e-mail](#email-object). Le point d’entrée du filtre renvoie plutôt un [objet de page](#filter), et les points d’entrée supprimés ne renvoient pas de `result`.

### Objet d’e-mail

Les objets Email contiennent les champs suivants :

| Champ | Type | Description |
| --- | --- | --- |
| `id` | Chaîne | Identifiant Marketo de l’e-mail. |
| `name` | Chaîne | Nom de l’e-mail. |
| `description` | Chaîne | Description de l’e-mail. |
| `appType` | Chaîne | Type d’application de la ressource. |
| `headers` | objet | En-têtes des messages. Voir [En-Têtes](#headers). |
| `metadata` | objet | Informations d’audit pour la ressource. Voir [Métadonnées](#metadata). |
| `settings` | objet | Paramètres d’e-mail. Voir [Paramètres](#settings). |
| `status` | Chaîne | Statut de l&#39;email. |
| `state` | Chaîne | État de cette version de l’e-mail. |
| `virtualId` | Chaîne | Identifiant partagé par toutes les versions de l&#39;email. |
| `associatedStates` | tableau | Versions/états de la ressource (par exemple, brouillon ou approuvé). Chaque entrée contient `contentId`, `externalId` et `state`. |
| `appData` | objet | Emplacement et contexte du programme du courrier électronique. Voir [Données D&#39;Application](#app-data). |
| `templateId` | Chaîne | ID du modèle d’e-mail sur lequel l’e-mail est basé. |
| `externalId` | Chaîne | Identifiant externe de l’email. |
| `editorContext` | objet | Contexte de l’éditeur. Contient `dynamicContent` (objet). |
| `scriptEngine` | Chaîne | Moteur de script utilisé pour l&#39;email. |
| `data` | objet | Contenu de l’e-mail. Contient `html.body` (chaîne), `text.body` (chaîne) et `text.syncFromHtml` (booléen). Renvoyé par :<ul><li>Obtenir par ID</li><li>Obtention en bloc</li><li>Créer</li><li>Mise à jour</li><li>Cloner</li><li>Mettre à jour le statut des e-mails</li></ul>Non renvoyé par le filtre. |

#### En-têtes

Les en-têtes des messages contiennent les champs suivants :

| Champ | Type | Description |
| --- | --- | --- |
| `subject` | Chaîne | Objet de l’e-mail. Obligatoire lors de la création. |
| `fromName` | Chaîne | Nom de l’expéditeur. |
| `fromEmail` | Chaîne | Adresse e-mail de l’expéditeur. |
| `replyEmail` | Chaîne | Adresse email de réponse. |
| `preheader` | Chaîne | Texte de pré-titre. |
| `ccEmails` | tableau de chaînes | Destinataires CC. |

#### Métadonnées

Les métadonnées contiennent les champs d’audit suivants :

| Champ | Type |
| --- | --- |
| `createdBy` | chaîne |
| `createdAt` | chaîne |
| `createdById` | chaîne |
| `createdByAepId` | chaîne |
| `modifiedBy` | chaîne |
| `modifiedAt` | chaîne |
| `modifiedById` | chaîne |
| `modifiedByAepId` | Chaîne |

#### Paramètres

Le tableau suivant indique les paramètres acceptés dans les requêtes et renvoyés dans les réponses :

| Champ | Type | Requête | Réponse |
| --- | --- | --- | --- |
| `isOperational` | Booléen | Oui | Oui |
| `isTextOnly` | Booléen | Oui | Oui |
| `isWebPageView` | Booléen | Oui | Oui |
| `enableUrlTracking` | Booléen | Oui | Oui |
| `brandedDomain` | Chaîne | Oui | Oui |
| `dedicatedIp` | Chaîne | Oui | Non |
| `disableOpenTracking` | boolean | Non | Oui |

#### Données de l’application

Les données de l’application décrivent l’emplacement et le contexte du programme de l’e-mail :

| Champ | Type | Requête | Réponse | Description |
| --- | --- | --- | --- | --- |
| `editorType` | Chaîne | Oui | Oui | Type de l’éditeur. |
| `workspaceId` | Chaîne | Oui | Oui | ID Workspace. |
| `folderId` | Chaîne | Oui | Oui | ID du dossier. |
| `programId` | Chaîne | Oui | Oui | ID du programme. Dans les réponses, uniquement présent lorsque l’e-mail réside sous un programme. |
| `programName` | Chaîne | Non | Oui | Nom du programme. Présent uniquement lorsque l’e-mail réside dans un programme. |
| `programType` | Chaîne | Non | Oui | Type de programme. Présent uniquement lorsque l’e-mail réside dans un programme. |

### Erreurs

Les réponses d’erreur contiennent `success`, `requestId` et un tableau `errors`. Chaque entrée peut contenir les champs suivants :

| Champ | Type | Description |
| --- | --- | --- |
| `key` | Chaîne | Clé d’erreur. |
| `message` | Chaîne | Message d’erreur. |
| `code` | Chaîne | Code d’erreur. |
| `dynamicMessage` | Chaîne | Message d’erreur contenant des valeurs dynamiques. |
| `type` | Chaîne | Gravité de l’entrée : `info`, `warning` ou `error`. |
| `source` | Chaîne | Origine de l’entrée. Par exemple :<ul><li>`validation`</li><li>`template`</li><li>`fragment`</li><li>`message_render`</li><li>`asset_publish`</li></ul> |
| `errorMessage` | Chaîne | Message d’erreur. |
| `errorPosition` | objet | Emplacement dans le contenu auquel l’entrée fait référence (pour les erreurs de script/validation). |

## Requête

Récupérez les métadonnées des e-mails par identifiant d’e-mail Marketo, par une liste d’identifiants ou avec le point d’entrée de filtre.

### Par ID

Retourne un seul email, incluant son contenu.

#### Requête

```http
GET /rest/asset/v2/email/{id}
x-app-type: marketo
```

#### Réponse

```json
{
  "success": true,
  "requestId": "7b3c#1900ab12cd3",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "appType": "marketo",
      "headers": {
        "subject": "Test email",
        "fromEmail": "sender@example.com",
        "fromName": "Example Sender",
        "replyEmail": "sender@example.com"
      },
      "metadata": {
        "createdBy": "Example User",
        "createdAt": "2026-06-25T11:39:46Z+0000",
        "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
        "modifiedBy": "Example User",
        "modifiedAt": "2026-08-07T09:42:08Z+0000",
        "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
      },
      "settings": {
        "isOperational": false,
        "isWebPageView": false,
        "isTextOnly": false,
        "disableOpenTracking": false,
        "enableUrlTracking": false,
        "brandedDomain": "www.example.com"
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "6a3d138255aab02cd7ace5fb",
      "associatedStates": [
        {
          "contentId": "146",
          "externalId": "146",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "templateId": "BodeaNewsletter",
      "externalId": "146",
      "editorContext": {
        "dynamicContent": {}
      },
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<html><body><h1>Test email</h1></body></html>"
        },
        "text": {
          "body": "Test email",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### Obtention en bloc

Récupère plusieurs e-mails par identifiant dans une seule requête, y compris leur contenu. `assetIds` est obligatoire. Chaque requête accepte un maximum de 20 ressources.

#### Requête

```http
POST /rest/asset/v2/email/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### Réponse

La réponse a le même format que [Par ID](#by-id), avec un [objet d’e-mail](#email-object) par ressource dans `result`.

### Filtre

Le point d’entrée du filtre effectue une recherche dans un espace de travail et prend en charge des paramètres de requête supplémentaires. `workspaceId` est obligatoire.

| Paramètre | Type | Description |
| --- | --- | --- |
| `workspaceId` | Chaîne | Obligatoire. Identifiant Workspace pour la définition de la demande de filtrage. |
| `folderId` | Chaîne | Filtre les résultats dans un seul dossier ou programme. |
| `folderType` | Chaîne | Type de `folderId` : `Folder` ou `Program`. |
| `status` | tableau de chaînes | Paramètre répété qui filtre un ou plusieurs statuts d’e-mail. |
| `pageIndex` | entier | Index de page basé sur zéro pour les résultats paginés. |
| `pageSize` | entier | Nombre maximal de résultats à renvoyer par page. Valeur maximale : 50. |
| `createdAtStart` | Chaîne | Renvoie les ressources créées le ou après cet horodatage. |
| `createdAtEnd` | Chaîne | Renvoie les ressources créées le ou avant cet horodatage. |
| `modifiedAtStart` | Chaîne | Renvoie les ressources modifiées le ou après cet horodatage. |
| `modifiedAtEnd` | Chaîne | Renvoie les ressources modifiées le ou avant cet horodatage. |
| `name` | Chaîne | Filtre les résultats par nom d’e-mail. |
| `sortKey` | Chaîne | Sélectionne le champ utilisé pour trier les résultats. |
| `sortOrder` | Chaîne | Définit le sens du tri : `ASC` ou `DESC`. |
| `isCreatedByMe` | boolean | Limite les résultats aux ressources créées par l’utilisateur actuel. |
| `isModifiedByMe` | boolean | Limite les résultats aux ressources modifiées en dernier par l’utilisateur actuel. |
| `templateId` | Chaîne | Filtre les résultats par identifiant de modèle. |
| `scriptEngine` | Chaîne | Filtre les résultats en fonction de la configuration du moteur de script. |
| `isValueNonNullable` | Chaîne | Filtres basés sur si la valeur ne peut pas contenir la valeur null. |
| `includeArchived` | boolean | Inclut les ressources archivées dans les résultats. |

Pour rechercher un email par nom, utilisez le paramètre `name`.

#### Requête

```http
GET /rest/asset/v2/email/filter?workspaceId=1&folderId=11715&folderType=Folder&status=draft&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### Réponse

`result` est un objet de page contenant `totalItems`, `pageSize`, `currentPage` et un tableau `items` de [objets e-mail](#email-object). Les éléments n’incluent pas `data`.

Le nombre `totalItems` inclut les variantes de test A/B. Cependant, les e-mails de variante de test A/B eux-mêmes ne sont pas renvoyés dans `items`.

```json
{
  "success": true,
  "requestId": "5dd1#1900ab13011",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "146",
        "name": "Test email",
        "appType": "marketo",
        "headers": {
          "subject": "Test email",
          "fromEmail": "sender@example.com",
          "fromName": "Example Sender",
          "replyEmail": "sender@example.com"
        },
        "metadata": {
          "createdBy": "Example User",
          "createdAt": "2026-06-25T11:39:46Z+0000",
          "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
          "modifiedBy": "Example User",
          "modifiedAt": "2026-08-07T09:42:08Z+0000",
          "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
        },
        "settings": {
          "isOperational": false,
          "isWebPageView": false,
          "isTextOnly": false,
          "disableOpenTracking": false,
          "enableUrlTracking": false,
          "brandedDomain": "www.example.com"
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "6a3d138255aab02cd7ace5fb",
        "associatedStates": [
          {
            "contentId": "146",
            "externalId": "146",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "11715"
        },
        "templateId": "BodeaNewsletter",
        "externalId": "146",
        "editorContext": {
          "dynamicContent": {}
        },
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## Créer

Pour créer un e-mail, envoyez une payload JSON. `name`, `appData` et `headers` sont requis. `headers.subject` est obligatoire et `appData` doit inclure au moins l’un des éléments suivants : `folderId`, `workspaceId` ou `programId`.

### Créer des champs

La requête accepte les champs suivants :

| Champ | Type | Description |
| --- | --- | --- |
| `name` | Chaîne | Obligatoire. Nom de l’e-mail. |
| `description` | Chaîne | Description de l’e-mail. |
| `appData` | objet | Obligatoire. L’emplacement de création et de modification de l’e-mail. Voir [Données d’application](#app-data) pour les champs de requête. |
| `headers` | objet | Obligatoire. En-têtes des messages. `subject` est obligatoire. Voir [En-têtes](#headers) pour les champs. |
| `settings` | objet | Paramètres d’e-mail. Voir [Paramètres](#settings) pour les champs de requête. |
| `data` | objet | Contenu de l’e-mail : `html.body`, `text.body`, `text.syncFromHtml`. |
| `editorContext` | objet | Contexte de l&#39;éditeur : `dynamicContent`. |
| `templateId` | Chaîne | ID du modèle d’e-mail à partir duquel créer l’e-mail. Lorsqu’il est fourni, le contenu du modèle remplace tout `data` envoyé dans la requête. |

### Requête

```http
POST /rest/asset/v2/email
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test email",
  "appData": {
    "workspaceId": "1",
    "folderId": "11715"
  },
  "headers": {
    "subject": "Test email",
    "fromName": "Example Sender",
    "fromEmail": "sender@example.com",
    "replyEmail": "sender@example.com"
  },
  "settings": {
    "isOperational": false,
    "isTextOnly": false,
    "isWebPageView": false,
    "enableUrlTracking": false
  },
  "templateId": "BodeaNewsletter"
}
```

### Réponse

Renvoie l’e-mail créé en tant qu’objet [e-mail](#email-object), au même format que l’ID [By](#by-id).

## Mise à jour

Pour mettre à jour un e-mail, spécifiez son identifiant d’e-mail Marketo et envoyez les champs à modifier. Toutes les propriétés sont facultatives et aucun champ d’en-tête n’est obligatoire. La requête accepte les champs suivants, comme décrit dans [Créer](#create) :

* `name`
* `description`
* `headers`
* `settings`
* `data`
* `editorContext`
* `templateId`

Lorsque `templateId` est fourni, le contenu du modèle remplace à la fois le contenu existant de l’e-mail et tout `data` envoyé dans la requête.

### Requête

```http
POST /rest/asset/v2/email/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "description": "Updated test email",
  "headers": {
    "subject": "Test email - updated",
    "preheader": "Read the latest release notes"
  },
  "settings": {
    "enableUrlTracking": true
  }
}
```

### Réponse

Renvoie l’e-mail mis à jour sous la forme d’un [objet d’e-mail](#email-object), au même format que l’ID [By](#by-id).

## Gérer l’état

Les e-mails utilisent un cycle de vie brouillon et approuvé. Pour modifier l’état d’approbation d’un e-mail, utilisez le point d’entrée de transition d’état . `contentId` et `action` sont requis.

Les valeurs `action` valides sont :

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### Requête

```http
POST /rest/asset/v2/email/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "146",
  "action": "approve"
}
```

### Réponse

Renvoie l’e-mail après la transition sous la forme d’un [objet d’e-mail](#email-object), au même format que l’ID [By](#by-id).

## Cloner

Pour créer une copie d’un e-mail existant, utilisez le point d’entrée de clone . `assetId`, `newAsset.name` et `newAsset.appData` sont requis. `newAsset.description` est facultatif.

`newAsset.appData` identifie le dossier, le programme ou l&#39;espace de travail de destination. Il doit inclure au moins l’un des éléments suivants : `folderId`, `workspaceId` ou `programId`. Lorsque `workspaceId` est fourni avec `folderId` ou `programId`, il doit correspondre à l’espace de travail de ce dossier ou programme.

### Requête

```http
POST /rest/asset/v2/email/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
  "newAsset": {
    "name": "Test email - copy",
    "description": "Cloned from Test email",
    "appData": {
      "workspaceId": "1",
      "folderId": "11715"
    }
  }
}
```

### Réponse

Renvoie le nouvel e-mail sous la forme d’un [objet d’e-mail](#email-object), au même format que l’ID [By](#by-id).

## Supprimer

Pour supprimer un e-mail, spécifiez son identifiant d’e-mail Marketo.

### Requête

```http
POST /rest/asset/v2/email/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

Ce point d’entrée prend la ressource `id` dans le chemin d’accès et ne définit pas de corps de requête.

### Réponse

```json
{
  "success": true,
  "requestId": "4c1a#1900ab13a02"
}
```

### Suppression en bloc

Supprime plusieurs e-mails par identifiant dans une seule demande. `assetIds` est obligatoire. Chaque requête accepte un maximum de 20 ressources.

Pour supprimer des ressources même si d’autres ressources y font référence, définissez `ignoreUsedBy` sur `true`.

#### Requête

```http
POST /rest/asset/v2/email/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ],
  "ignoreUsedBy": false
}
```

#### Réponse

```json
{
  "success": true,
  "requestId": "8e2d#1900ab13b44"
}
```

## Utilisation par

Pour récupérer les ressources qui font référence à un e-mail, utilisez le point d’entrée `usedby`. `assetId` est obligatoire. `pageIndex`, `pageSize` et `type` sont facultatifs.

### Requête

```http
POST /rest/asset/v2/email/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
  "pageIndex": 0,
  "pageSize": 20,
  "type": "all"
}
```

### Réponse

`result` est un tableau de ressources référençant . Chaque entrée contient les champs suivants :

* `id`
* `name`
* `appData`, contenant `editorType`, `folderId` et `workspaceId`
* `channel`
* `contentType`
* `externalId`

`pageDetails` contient `totalItems`, `pageSize` et `currentPage`.

La réponse suivante concerne un e-mail auquel aucune autre ressource ne fait référence :

```json
{
  "success": true,
  "requestId": "a71f#1900ab13c55",
  "result": [],
  "pageDetails": {
    "totalItems": 0,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### En bloc utilisé par

Renvoie si chaque e-mail spécifié est utilisé et le nombre de lieux où il est utilisé (`count`). Elle ne renvoie pas les ressources de référence elles-mêmes. `assetIds` est obligatoire. Chaque requête accepte un maximum de 50 ressources.

#### Requête

```http
POST /rest/asset/v2/email/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### Réponse

```json
{
  "success": true,
  "requestId": "c93b#1900ab13d66",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "count": 0,
      "used": false
    },
    {
      "id": "147",
      "name": "Test email 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## Notes

* L’obtention et la suppression en bloc acceptent un maximum de 20 ressources par requête. Le lot utilisé par accepte un maximum de 50.
* La valeur maximale de `pageSize` du point d’entrée du filtre est de 50.
* Utilisez la [référence de point d’entrée](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New)) pour le schéma complet des champs disponibles.
