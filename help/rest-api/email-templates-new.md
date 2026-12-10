---
title: Modèles d’e-mail
feature: REST API
description: Utilisez l’API REST Marketo Asset pour récupérer des modèles d’e-mail, gérer leur contenu et leur statut d’approbation, et inspecter les dépendances.
exl-id: 50bb0047-d6ea-4c94-a900-18c37b17a147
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
source-git-commit: 741b289cb5f7ee7fb3d3fe73730b56b86cd0d955
workflow-type: tm+mt
source-wordcount: '1435'
ht-degree: 7%
---
# Modèles d’e-mail

Les modèles d’e-mail définissent la structure et la disposition réutilisable utilisées lors de la création d’e-mails.

Consultez la [référence de point d’entrée de modèle d’e-mail](https://developer.adobe.com/marketo-apis/api/asset#tag/Email-Templates-(New)) pour le schéma d’API complet.

Les modèles d’e-mail créés avec le nouveau concepteur d’e-mail apparaissent dans les réponses de point d’entrée de modèle d’e-mail v1, comme [Obtenir des modèles d’e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/getEmailTemplatesUsingGET) (`GET /rest/asset/v1/emailTemplates.json`). Certains champs sont nuls ou incomplets. Pour obtenir des détails complets sur les ressources, utilisez les points d’entrée de cet article. Pour répertorier des modèles d’e-mail, utilisez le point d’entrée de filtre [1&rbrace; (`GET /rest/asset/v2/emailtemplate/filter`).](#filter)

Leur ressource `id` (par exemple, `699d693f27db741b95231274`) identifie les modèles d’e-mail. Utilisez cet identifiant dans le chemin d’accès et les champs suivants :

* `contentId`
* `assetId`
* `assetIds`

L’identifiant Marketo du modèle est renvoyé dans `externalId`.

## En-têtes de requête

Pour authentifier les requêtes, envoyez un jeton d’accès dans l’en-tête `Authorization`. Voir [Authentification](authentication.md) pour plus de détails. Les requêtes nécessitent également l’en-tête `x-app-type`, défini sur `marketo` :

Les modèles d’e-mail sont identifiés par leur ressource `id` (par exemple, `699d693f27db741b95231274`). Utilisez cet identifiant dans le chemin d’accès et dans les champs suivants :

* `contentId`
* `assetId`
* `assetIds`

L’identifiant Marketo du modèle est renvoyé dans `externalId`.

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
| [Obtenir le modèle d&#39;e-mail par ID](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_emailtemplate) | Assets en lecture seule ou Assets en lecture-écriture dans l’espace de travail du modèle |
| [Obtention En Masse De Modèles D’E-Mail](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_emailtemplate) | Assets en lecture seule ou Assets en lecture-écriture dans l’espace de travail de chaque modèle |
| [Liste Des Modèles D’E-Mail](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_emailtemplate) | Assets en lecture seule ou Assets en lecture-écriture dans l&#39;espace de travail demandé (ou dans l&#39;espace de travail de `folderId`) |
| [Créer Un Modèle D&#39;E-Mail](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_emailtemplate) | Assets en lecture-écriture dans l’espace de travail de destination |
| [Mettre À Jour Le Modèle D&#39;E-Mail](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_emailtemplate) | Assets en lecture-écriture dans l’espace de travail du modèle |
| [Cloner Le Modèle D’E-Mail](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_emailtemplate) | Lecture-écriture d’Assets dans l’espace de travail du modèle source et dans l’espace de travail de destination |
| [Mettre À Jour Le Statut Du Modèle D&#39;E-Mail](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_emailtemplate) | Assets en lecture-écriture dans l’espace de travail du modèle |
| [Supprimer le modèle d&#39;e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_emailtemplate) | Assets en lecture-écriture dans l’espace de travail du modèle |
| [Supprimer En Masse Des Modèles D’E-Mail](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_emailtemplate) | Lecture-écriture d’Assets dans l’espace de travail de chaque modèle |
| [Obtenir Le Modèle D&#39;E-Mail Utilisé Par](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_emailtemplate) | Assets en lecture seule ou Assets en lecture-écriture |
| [Obtention En Masse Des Modèles D&#39;E-Mail Utilisés Par](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_emailtemplate) | Assets en lecture seule ou Assets en lecture-écriture |

Lorsqu’une requête fournit `workspaceId` avec un `folderId`, le `workspaceId` doit correspondre à l’espace de travail de ce dossier.

## Réponses

Les réponses réussies contiennent `success`, `requestId` et, pour la plupart des points d’entrée, un `result`. La plupart des points d’entrée renvoient `result` sous la forme d’un tableau de [objets de modèle d’e-mail](#email-template-object). Le point d’entrée du filtre renvoie plutôt un [objet de page](#filter), et les points d’entrée supprimés ne renvoient pas de `result`.

### Objet de modèle d’e-mail

Les objets de modèle d’e-mail contiennent les champs suivants :

| Champ | Type | Description |
| --- | --- | --- |
| `id` | Chaîne | ID de ressource du modèle d’e-mail. |
| `name` | Chaîne | Nom du modèle d’e-mail. |
| `description` | Chaîne | Description du modèle d’e-mail. |
| `appType` | Chaîne | Type d’application de la ressource. |
| `metadata` | objet | Informations d’audit pour la ressource. Voir [Métadonnées](#metadata). |
| `status` | Chaîne | Statut du modèle d’e-mail. |
| `state` | Chaîne | État de cette version du modèle d’e-mail. |
| `virtualId` | Chaîne | Identifiant partagé par toutes les versions du modèle d&#39;email. |
| `associatedStates` | tableau | Versions/états de la ressource (par exemple, brouillon ou approuvé). Chaque entrée contient `contentId`, `externalId` et `state`. |
| `version` | entier | Numéro de version du modèle d’e-mail. |
| `appData` | objet | Emplacement du modèle de courrier électronique. Contient `editorType`, `folderId` et `workspaceId`. |
| `externalId` | Chaîne | Identifiant Marketo du modèle d’e-mail. |
| `scriptEngine` | Chaîne | Moteur de script utilisé pour le modèle de mail. |
| `data` | objet | Contenu du modèle d’e-mail. Contient `html.body` (chaîne), `text.body` (chaîne) et `text.syncFromHtml` (booléen). Renvoyé par :<ul><li>Obtenir par ID</li><li>Obtention en bloc</li><li>Créer</li><li>Mise à jour</li><li>Cloner</li><li>Mettre à jour le statut du modèle d&#39;e-mail</li></ul>Non renvoyé par le filtre. |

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

Vous pouvez récupérer les métadonnées du modèle d’e-mail par identifiant de ressource, par une liste d’identifiants ou avec le point d’entrée de filtre.

### Par ID

Renvoie un modèle d’e-mail unique, y compris son contenu.

#### Requête

```http
GET /rest/asset/v2/emailtemplate/{id}
x-app-type: marketo
```

#### Réponse

```json
{
  "success": true,
  "requestId": "14f9e#1900ab14001",
  "result": [
    {
      "id": "699d693f27db741b95231274",
      "name": "Cloned Email Template - 1",
      "description": "Clone of original",
      "appType": "marketo",
      "metadata": {
        "createdBy": "defaultUser",
        "createdAt": "2026-02-24T09:02:55Z+0000",
        "createdById": "apiuser@example.com",
        "createdByAepId": "defaultUser",
        "modifiedBy": "defaultUser",
        "modifiedAt": "2026-02-24T09:02:55Z+0000",
        "modifiedById": "apiuser@example.com",
        "modifiedByAepId": "defaultUser"
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "699d693f27db741b95231273",
      "associatedStates": [
        {
          "contentId": "699d693f27db741b95231274",
          "externalId": "1038",
          "state": "draft"
        }
      ],
      "version": 0,
      "appData": {
        "workspaceId": "1",
        "folderId": "1360"
      },
      "externalId": "1038",
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<html><body><table><tr><td>Template content</td></tr></table></body></html>"
        },
        "text": {
          "body": "Template content",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### Obtention en bloc

Récupère plusieurs modèles d’e-mail par ID dans une seule requête, y compris leur contenu. `assetIds` est obligatoire. Chaque requête accepte un maximum de 20 ressources.

#### Requête

```http
POST /rest/asset/v2/emailtemplate/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ]
}
```

#### Réponse

La réponse a le même format que [Par ID](#by-id), avec un [objet de modèle d’e-mail](#email-template-object) par ressource dans `result`.

### Filtre

Le point d’entrée de filtre effectue des recherches dans un espace de travail. Le paramètre `workspaceId` est requis.

| Paramètre | Type | Description |
| --- | --- | --- |
| `workspaceId` | Chaîne | Obligatoire. Identifiant Workspace pour la définition de la demande de filtrage. |
| `folderId` | Chaîne | Filtre les résultats dans un seul dossier ou programme. |
| `folderType` | Chaîne | Type de `folderId` : `Folder` ou `Program`. |
| `status` | tableau de chaînes | Paramètre répété qui filtre un ou plusieurs statuts. |
| `pageIndex` | entier | Index de page basé sur zéro pour les résultats paginés. |
| `pageSize` | entier | Nombre maximal de résultats à renvoyer par page. Valeur maximale : 50. |
| `createdAtStart` | Chaîne | Renvoie les ressources créées le ou après cet horodatage. |
| `createdAtEnd` | Chaîne | Renvoie les ressources créées le ou avant cet horodatage. |
| `modifiedAtStart` | Chaîne | Renvoie les ressources modifiées le ou après cet horodatage. |
| `modifiedAtEnd` | Chaîne | Renvoie les ressources modifiées le ou avant cet horodatage. |
| `name` | Chaîne | Filtre les résultats par nom de modèle d’e-mail. |
| `sortKey` | Chaîne | Sélectionne le champ utilisé pour trier les résultats. |
| `sortOrder` | Chaîne | Définit le sens du tri : `ASC` ou `DESC`. |
| `isCreatedByMe` | boolean | Limite les résultats aux ressources créées par l’utilisateur actuel. |
| `isModifiedByMe` | boolean | Limite les résultats aux ressources modifiées en dernier par l’utilisateur actuel. |
| `scriptEngine` | Chaîne | Filtre les résultats en fonction de la configuration du moteur de script. |
| `isValueNonNullable` | Chaîne | Filtres basés sur si la valeur ne peut pas contenir la valeur null. |
| `includeArchived` | boolean | Inclut les ressources archivées dans les résultats. |

Pour rechercher un modèle par nom, utilisez le paramètre `name`.

#### Requête

```http
GET /rest/asset/v2/emailtemplate/filter?workspaceId=1&folderId=1360&folderType=Folder&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### Réponse

`result` est un objet de page contenant `totalItems`, `pageSize`, `currentPage` et un tableau `items` de [objets de modèle d’e-mail](#email-template-object). Les éléments n’incluent pas `data`.

```json
{
  "success": true,
  "requestId": "33c4#1900ab1402f",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "699d693f27db741b95231274",
        "name": "Cloned Email Template - 1",
        "description": "Clone of original",
        "appType": "marketo",
        "metadata": {
          "createdBy": "defaultUser",
          "createdAt": "2026-02-24T09:02:55Z+0000",
          "createdById": "apiuser@example.com",
          "createdByAepId": "defaultUser",
          "modifiedBy": "defaultUser",
          "modifiedAt": "2026-02-24T09:02:55Z+0000",
          "modifiedById": "apiuser@example.com",
          "modifiedByAepId": "defaultUser"
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "699d693f27db741b95231273",
        "associatedStates": [
          {
            "contentId": "699d693f27db741b95231274",
            "externalId": "1038",
            "state": "draft"
          }
        ],
        "version": 0,
        "appData": {
          "workspaceId": "1",
          "folderId": "1360"
        },
        "externalId": "1038",
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## Créer

Pour créer un modèle d’e-mail, envoyez une payload JSON. `name` et `appData` sont requis. `appData` doit inclure au moins l’un des éléments `folderId` ou `workspaceId`.

### Créer des champs

La requête accepte les champs suivants :

| Champ | Type | Description |
| --- | --- | --- |
| `name` | Chaîne | Obligatoire. Nom du modèle d’e-mail. |
| `description` | Chaîne | Description du modèle d’e-mail. |
| `appData` | objet | Obligatoire. Où le modèle est stocké et comment il est modifié : `editorType`, `folderId`, `workspaceId`. |
| `data` | objet | Contenu du modèle d&#39;e-mail : `html.body`, `text.body`, `text.syncFromHtml`. |
| `editorContext` | objet | Contexte de l&#39;éditeur : `dynamicContent`. |

### Requête

```http
POST /rest/asset/v2/emailtemplate
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Newsletter Template",
  "description": "Core responsive template",
  "appData": {
    "workspaceId": "1",
    "folderId": "1360"
  },
  "data": {
    "html": {
      "body": "<html><body><table><tr><td>Template content</td></tr></table></body></html>"
    },
    "text": {
      "syncFromHtml": true
    }
  }
}
```

### Réponse

Renvoie le modèle d’e-mail créé en tant qu’objet [modèle d’e-mail](#email-template-object), au même format que l’ID [By](#by-id).

## Mise à jour

Pour mettre à jour un modèle, spécifiez son identifiant de ressource et envoyez les champs à modifier. Toutes les propriétés sont facultatives. La requête accepte les champs suivants, comme décrit dans [Créer](#create) :

* `name`
* `description`
* `data`
* `editorContext`

### Requête

```http
POST /rest/asset/v2/emailtemplate/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Newsletter Template v2",
  "description": "Updated responsive template"
}
```

### Réponse

Renvoie le modèle d’e-mail mis à jour en tant qu’objet de modèle d’e-mail [&#128279;](#email-template-object)1&rbrace;, au même format que l’ID [By](#by-id).

## Gérer l’état

Les modèles d’e-mail utilisent un cycle de vie brouillon et approuvé. Pour modifier l’état d’approbation d’un modèle, utilisez le point d’entrée de transition d’état . `contentId` et `action` sont requis.

Les valeurs `action` valides sont :

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### Requête

```http
POST /rest/asset/v2/emailtemplate/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "699d693f27db741b95231274",
  "action": "approve"
}
```

### Réponse

Renvoie le modèle d’e-mail après la transition sous la forme d’un [objet de modèle d’e-mail](#email-template-object), au même format que [Par ID](#by-id).

## Cloner

Pour créer une copie d’un modèle existant, utilisez le point d’entrée de clone. `assetId`, `newAsset.name` et `newAsset.appData` sont requis. `newAsset.description` est facultatif.

`newAsset.appData` identifie le dossier ou l&#39;espace de travail de destination. Il doit inclure au moins l&#39;un des éléments suivants : `folderId` ou `workspaceId`. Lorsque les deux sont fournis, `workspaceId` doit correspondre à l’espace de travail du dossier.

### Requête

```http
POST /rest/asset/v2/emailtemplate/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d693f27db741b95231274",
  "newAsset": {
    "name": "Cloned Email Template - 2",
    "description": "Clone of original",
    "appData": {
      "workspaceId": "1",
      "folderId": "1360"
    }
  }
}
```

### Réponse

Renvoie le nouveau modèle d’e-mail en tant qu’objet [modèle d’e-mail](#email-template-object), au même format que l’ID [By](#by-id).

## Supprimer

Pour supprimer un modèle, spécifiez son identifiant de ressource.

### Requête

```http
POST /rest/asset/v2/emailtemplate/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

Ce point d’entrée prend l’identifiant du modèle dans le chemin d’accès et ne définit pas de corps de requête.

### Réponse

```json
{
  "success": true,
  "requestId": "5b2e#1900ab140d1"
}
```

### Suppression en bloc

Supprime plusieurs modèles d’e-mail par ID dans une seule demande. `assetIds` est obligatoire. Chaque requête accepte un maximum de 20 ressources.

Pour supprimer des ressources même si d’autres ressources y font référence, définissez `ignoreUsedBy` sur `true`.

#### Requête

```http
POST /rest/asset/v2/emailtemplate/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ],
  "ignoreUsedBy": false
}
```

#### Réponse

```json
{
  "success": true,
  "requestId": "7a3c#1900ab140e2"
}
```

## Utilisation par

Pour récupérer les ressources qui font référence à un modèle, utilisez le point d’entrée `usedby`. `assetId` est obligatoire. `pageIndex`, `pageSize` et `type` sont facultatifs.

### Requête

```http
POST /rest/asset/v2/emailtemplate/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d693f27db741b95231274",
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

```json
{
  "success": true,
  "requestId": "9d4f#1900ab140f3",
  "result": [
    {
      "id": "6a3d138255aab02cd7ace5fc",
      "name": "Test email",
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "channel": "email",
      "contentType": "email",
      "externalId": "146"
    }
  ],
  "pageDetails": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### En bloc utilisé par

Renvoie si chaque modèle d&#39;e-mail spécifié est utilisé et le nombre de lieux où il est utilisé (`count`). Elle ne renvoie pas les ressources de référence elles-mêmes. `assetIds` est obligatoire. Chaque requête accepte un maximum de 50 ressources.

#### Requête

```http
POST /rest/asset/v2/emailtemplate/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ]
}
```

#### Réponse

```json
{
  "success": true,
  "requestId": "b15e#1900ab14104",
  "result": [
    {
      "id": "699d693f27db741b95231274",
      "name": "Cloned Email Template - 1",
      "count": 1,
      "used": true
    },
    {
      "id": "699d693f27db741b95231280",
      "name": "Cloned Email Template - 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## Notes

* L’obtention et la suppression en bloc acceptent un maximum de 20 ressources par requête. Le lot utilisé par accepte un maximum de 50.
* La valeur maximale de `pageSize` du point d’entrée du filtre est de 50.
* Utilisez la [référence de point d’entrée](https://developer.adobe.com/marketo-apis/api/asset#tag/Email-Templates-(New)) pour le schéma complet des champs disponibles.
