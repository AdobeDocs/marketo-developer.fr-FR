---
title: Fragments
feature: REST API
description: Utilisez l’API REST Marketo Asset pour récupérer les fragments, gérer leur contenu et leur statut d’approbation, et inspecter les dépendances.
exl-id: 9dd532d1-1dd7-4581-86dd-1943fab66cbb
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
source-wordcount: '1401'
ht-degree: 8%
---
# Fragments

Les fragments sont des ressources de contenu réutilisables qui peuvent être référencées par d’autres ressources, telles que des e-mails.

Consultez la [référence de point d’entrée de fragment](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New)) pour le schéma d’API complet.

Les fragments créés avec le nouveau concepteur d’e-mail peuvent apparaître dans les réponses de point d’entrée de fragment de code v1, telles que [Obtenir des fragments de code](https://developer.adobe.com/marketo-apis/api/asset#operation/getSnippetUsingGET) (`GET /rest/asset/v1/snippets.json`). Certains champs peuvent être nuls ou incomplets. Pour obtenir des détails complets sur les ressources, utilisez les points d’entrée de cet article. Pour répertorier les fragments, utilisez le point d’entrée [filter](#filter) (`GET /rest/asset/v2/fragment/filter`).

Les fragments sont identifiés par leur ressource `id` (par exemple, `699d6a06ee4ffd32f6a3604a`). Utilisez cet identifiant dans le chemin d’accès et dans les champs suivants :

* `contentId`
* `assetId`
* `assetIds`

L’identifiant Marketo du fragment est renvoyé dans `externalId`.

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
| [Obtenir le fragment par ID](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_fragment) | Assets en lecture seule ou Assets en lecture-écriture dans l’espace de travail du fragment |
| [Obtention En Masse De Fragments](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_fragment) | Assets en lecture seule ou Assets en lecture-écriture dans l’espace de travail de chaque fragment |
| [Liste Des Fragments](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_fragment) | Assets en lecture seule ou Assets en lecture-écriture dans l&#39;espace de travail demandé (ou dans l&#39;espace de travail de `folderId`) |
| [Créer Un Fragment](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_fragment) | Assets en lecture-écriture dans l’espace de travail de destination |
| [Mettre À Jour Le Fragment](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_fragment) | Assets en lecture-écriture dans l’espace de travail du fragment |
| [Cloner Le Fragment](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_fragment) | Lecture-écriture d’Assets dans l’espace de travail du fragment source et dans l’espace de travail de destination |
| [Mettre À Jour Le Statut Du Fragment](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_fragment) | Assets en lecture-écriture dans l’espace de travail du fragment |
| [Supprimer le fragment](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_fragment) | Assets en lecture-écriture dans l’espace de travail du fragment |
| [Supprimer En Bloc Des Fragments](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_fragment) | Assets en lecture-écriture dans l’espace de travail de chaque fragment |
| [Obtenir Le Fragment Utilisé Par](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_fragment) | Assets en lecture seule ou Assets en lecture-écriture |
| [Obtenir En Masse Les Fragments Utilisés Par](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_fragment) | Assets en lecture seule ou Assets en lecture-écriture |

Lorsqu’une requête fournit `workspaceId` avec un `folderId`, le `workspaceId` doit correspondre à l’espace de travail de ce dossier.

## Réponses

Les réponses réussies contiennent `success`, `requestId` et, pour la plupart des points d’entrée, un `result`. La plupart des points d’entrée renvoient `result` sous la forme d’un tableau de [objets de fragment](#fragment-object). Le point d’entrée du filtre renvoie plutôt un [objet de page](#filter), et les points d’entrée supprimés ne renvoient pas de `result`.

### Objet fragment

Les objets Fragment contiennent les champs suivants :

| Champ | Type | Description |
| --- | --- | --- |
| `id` | Chaîne | ID de ressource du fragment. |
| `name` | Chaîne | Nom du fragment. |
| `description` | Chaîne | Description du fragment. |
| `appType` | Chaîne | Type d’application de la ressource. |
| `metadata` | objet | Informations d’audit pour la ressource. Voir [Métadonnées](#metadata). |
| `settings` | objet | Paramètres de fragment. Contient `fragmentType` (chaîne), `fragmentSubType` (chaîne) et `supportedChannels` (tableau de chaînes). |
| `thumbnail` | objet | Contient `url` : la miniature, généralement un URI de données codé en base64. |
| `status` | Chaîne | Statut du fragment. |
| `state` | Chaîne | État de cette version du fragment. |
| `virtualId` | Chaîne | Identifiant commun à toutes les versions du fragment. |
| `associatedStates` | tableau | Versions/états de la ressource (par exemple, brouillon ou approuvé). Chaque entrée contient `contentId`, `externalId` et `state`. |
| `appData` | objet | Emplacement du fragment. Contient `editorType`, `folderId` et `workspaceId`. |
| `externalId` | Chaîne | Identifiant Marketo du fragment. |
| `editorContext` | objet | Contexte de l’éditeur. Contient `dynamicContent` (objet). |
| `scriptEngine` | Chaîne | Moteur de script utilisé pour le fragment. |
| `themeId` | Chaîne | Identifiant du thème associé au fragment. |
| `data` | objet | Contenu du fragment. Contient `html.body` (chaîne), `text.body` (chaîne) et `text.syncFromHtml` (booléen). Renvoyé par :<ul><li>Obtenir par ID</li><li>Obtention en bloc</li><li>Créer</li><li>Mise à jour</li><li>Cloner</li><li>Mettre à jour le statut du fragment</li></ul>Non renvoyé par le filtre. |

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

Vous pouvez récupérer des métadonnées de fragment par identifiant de ressource, par une liste d’identifiants ou avec le point d’entrée de filtre.

### Par ID

Renvoie un seul fragment, y compris son contenu.

#### Requête

```http
GET /rest/asset/v2/fragment/{id}
x-app-type: marketo
```

#### Réponse

```json
{
  "success": true,
  "requestId": "fa0f#1900ab15001",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "description": "Test fragment",
      "appType": "marketo",
      "metadata": {
        "createdBy": "defaultUser",
        "createdAt": "2026-02-24T09:06:14Z+0000",
        "createdById": "apiuser@example.com",
        "createdByAepId": "defaultUser",
        "modifiedBy": "defaultUser",
        "modifiedAt": "2026-02-24T09:06:14Z+0000",
        "modifiedById": "apiuser@example.com",
        "modifiedByAepId": "defaultUser"
      },
      "settings": {
        "fragmentType": "visual",
        "supportedChannels": [
          "email"
        ]
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "699d6a06ee4ffd32f6a36049",
      "associatedStates": [
        {
          "contentId": "699d6a06ee4ffd32f6a3604a",
          "externalId": "1",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "1364"
      },
      "externalId": "1",
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<div><h1>Fragment content</h1></div>"
        },
        "text": {
          "body": "Fragment content",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### Obtention en bloc

Récupère plusieurs fragments par identifiant dans une seule requête, y compris leur contenu. `assetIds` est obligatoire. Chaque requête accepte un maximum de 20 ressources.

#### Requête

```http
POST /rest/asset/v2/fragment/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### Réponse

La réponse a le même format que [Par ID](#by-id), avec un [objet de fragment](#fragment-object) par ressource dans `result`.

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
| `name` | Chaîne | Filtre les résultats par nom de fragment. |
| `fragmentType` | Chaîne | Filtre les résultats par type de fragment. |
| `sortKey` | Chaîne | Sélectionne le champ utilisé pour trier les résultats. |
| `sortOrder` | Chaîne | Définit le sens du tri : `ASC` ou `DESC`. |
| `isCreatedByMe` | boolean | Limite les résultats aux ressources créées par l’utilisateur actuel. |
| `isModifiedByMe` | boolean | Limite les résultats aux ressources modifiées en dernier par l’utilisateur actuel. |
| `scriptEngine` | Chaîne | Filtre les résultats en fonction de la configuration du moteur de script. |
| `isValueNonNullable` | Chaîne | Filtres basés sur si la valeur ne peut pas contenir la valeur null. |
| `includeArchived` | boolean | Inclut les ressources archivées dans les résultats. |

Pour rechercher un fragment par nom, utilisez le paramètre `name`.

#### Requête

```http
GET /rest/asset/v2/fragment/filter?workspaceId=1&fragmentType=visual&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### Réponse

`result` est un objet de page contenant `totalItems`, `pageSize`, `currentPage` et un tableau `items` de [objets de fragment](#fragment-object). Les éléments n’incluent pas `data`.

```json
{
  "success": true,
  "requestId": "f9cc#1900ab1504a",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "699d6a06ee4ffd32f6a3604a",
        "name": "Test Fragment - 1",
        "description": "Test fragment",
        "appType": "marketo",
        "metadata": {
          "createdBy": "defaultUser",
          "createdAt": "2026-02-24T09:06:14Z+0000",
          "createdById": "apiuser@example.com",
          "createdByAepId": "defaultUser",
          "modifiedBy": "defaultUser",
          "modifiedAt": "2026-02-24T09:06:14Z+0000",
          "modifiedById": "apiuser@example.com",
          "modifiedByAepId": "defaultUser"
        },
        "settings": {
          "fragmentType": "visual",
          "supportedChannels": [
            "email"
          ]
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "699d6a06ee4ffd32f6a36049",
        "associatedStates": [
          {
            "contentId": "699d6a06ee4ffd32f6a3604a",
            "externalId": "1",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "1364"
        },
        "externalId": "1",
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## Créer

Pour créer un fragment, envoyez une payload JSON. `name`, `appData` et `settings` sont requis. `appData` doit inclure au moins l’un des éléments `folderId` ou `workspaceId`, et `settings` doit inclure `fragmentType` et `supportedChannels`.

### Créer des champs

La requête accepte les champs suivants :

| Champ | Type | Description |
| --- | --- | --- |
| `name` | Chaîne | Obligatoire. Nom du fragment. |
| `description` | Chaîne | Description du fragment. |
| `appData` | objet | Obligatoire. Où le fragment est stocké et comment il est modifié : `editorType`, `folderId`, `workspaceId`. |
| `settings` | objet | Obligatoire. `fragmentType` (obligatoire) identifie la catégorie de fragment. `fragmentSubType` définit plus en détail le format du fragment. `supportedChannels` (obligatoire) répertorie les canaux où le fragment peut être utilisé. |
| `data` | objet | Contenu du fragment : `html.body`, `text.body`, `text.syncFromHtml`. |
| `editorContext` | objet | Contexte de l&#39;éditeur : `dynamicContent`. |

### Requête

```http
POST /rest/asset/v2/fragment
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1",
  "description": "Test fragment",
  "appData": {
    "workspaceId": "1",
    "folderId": "1364"
  },
  "settings": {
    "fragmentType": "visual",
    "supportedChannels": [
      "email"
    ]
  },
  "data": {
    "html": {
      "body": "<div><h1>Fragment content</h1></div>"
    }
  }
}
```

### Réponse

Renvoie le fragment créé en tant qu’[objet de fragment](#fragment-object), au même format que l’ID [By](#by-id).

## Mise à jour

Pour mettre à jour un fragment, spécifiez son identifiant de ressource et envoyez les champs à modifier. Toutes les propriétés sont facultatives et aucun champ `settings` n’est obligatoire. La requête accepte les champs suivants, comme décrit dans [Créer](#create) :

* `name`
* `description`
* `data`
* `editorContext`
* `settings`

### Requête

```http
POST /rest/asset/v2/fragment/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1 v2",
  "description": "Updated test fragment",
  "data": {
    "html": {
      "body": "<div><h1>Updated fragment content</h1></div>"
    }
  }
}
```

### Réponse

Renvoie le fragment mis à jour sous la forme d’un [objet de fragment](#fragment-object), au même format que l’ID [By](#by-id).

## Gérer l’état

Les fragments utilisent un cycle de vie en version brouillon et approuvé. Pour modifier l’état d’approbation d’un fragment, utilisez le point d’entrée de transition d’état . `contentId` et `action` sont requis.

Les valeurs `action` valides sont :

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### Requête

```http
POST /rest/asset/v2/fragment/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "699d6a06ee4ffd32f6a3604a",
  "action": "approve"
}
```

### Réponse

Renvoie le fragment après la transition en tant qu’[objet de fragment](#fragment-object), au même format que l’ID [By](#by-id).

## Cloner

Pour créer une copie d’un fragment existant, utilisez le point d’entrée de clone . `assetId`, `newAsset.name` et `newAsset.appData` sont requis. `newAsset.description` est facultatif.

`newAsset.appData` identifie le dossier ou l&#39;espace de travail de destination. Il doit inclure au moins l&#39;un des éléments suivants : `folderId` ou `workspaceId`. Lorsque les deux sont fournis, `workspaceId` doit correspondre à l’espace de travail du dossier.

### Requête

```http
POST /rest/asset/v2/fragment/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
  "newAsset": {
    "name": "Test Fragment - 1 copy",
    "description": "Cloned fragment",
    "appData": {
      "workspaceId": "1",
      "folderId": "1364"
    }
  }
}
```

### Réponse

Renvoie le nouveau fragment sous la forme d’un [objet de fragment](#fragment-object), au même format que l’ID [By](#by-id).

## Supprimer

Pour supprimer un fragment, spécifiez son identifiant de ressource.

### Requête

```http
POST /rest/asset/v2/fragment/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

Ce point d’entrée prend l’identifiant de fragment dans le chemin d’accès et ne définit pas de corps de requête.

### Réponse

```json
{
  "success": true,
  "requestId": "2e6b#1900ab15112"
}
```

### Suppression en bloc

Supprime plusieurs fragments par identifiant dans une seule requête. `assetIds` est obligatoire. Chaque requête accepte un maximum de 20 ressources.

Pour supprimer des ressources même si d’autres ressources y font référence, définissez `ignoreUsedBy` sur `true`.

#### Requête

```http
POST /rest/asset/v2/fragment/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ],
  "ignoreUsedBy": false
}
```

#### Réponse

```json
{
  "success": true,
  "requestId": "4f8d#1900ab15123"
}
```

## Utilisation par

Pour récupérer les ressources qui font référence à un fragment, utilisez le point d’entrée `usedby`. `assetId` est obligatoire. `pageIndex`, `pageSize` et `type` sont facultatifs.

### Requête

```http
POST /rest/asset/v2/fragment/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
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
  "requestId": "6a1c#1900ab15134",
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

Renvoie si chaque fragment spécifié est utilisé et le nombre d&#39;emplacements où il est utilisé (`count`). Elle ne renvoie pas les ressources de référence elles-mêmes. `assetIds` est obligatoire. Chaque requête accepte un maximum de 50 ressources.

#### Requête

```http
POST /rest/asset/v2/fragment/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### Réponse

```json
{
  "success": true,
  "requestId": "8c3e#1900ab15145",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "count": 1,
      "used": true
    },
    {
      "id": "699d6a06ee4ffd32f6a36050",
      "name": "Test Fragment - 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## Notes

* L’obtention et la suppression en bloc acceptent un maximum de 20 ressources par requête. Le lot utilisé par accepte un maximum de 50.
* La valeur maximale de `pageSize` du point d’entrée du filtre est de 50.
* Utilisez la [référence de point d’entrée](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New)) pour le schéma complet des champs disponibles.
