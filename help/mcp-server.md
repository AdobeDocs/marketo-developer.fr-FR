---
title: Serveur MCP Marketo Engage
description: Découvrez comment connecter un assistant AI au serveur MCP Marketo Engage et configurer les informations d’identification du client.
exl-id: ab446e56-6250-4af5-b03e-162991d09a5c
autotag-review: '2026-06-02T13:31:15.329Z'
TQID: 'https://experienceleague.adobe.com/PJJm7yv8HmbwMB2fsnfDCXs8zprDJK5Q5z2uiiCJRZI'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c2dbad80-0f5c-4d96-a798-2a65f93b8721
    internal-label: Assets
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
  - id: e2290edd-b061-4880-9d79-dee306cf5aa9
    internal-label: Implementation
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
source-git-commit: 65731bff35cc3480b29193e745d0d38096696787
workflow-type: tm+mt
source-wordcount: '2622'
ht-degree: 2%
---

# [!DNL Marketo Engage] Serveur MCP

Le protocole MCP (Model Context Protocol) est une norme ouverte qui connecte les outils d’IA aux services externes. Le serveur MCP [!DNL Marketo Engage] connecte votre assistant IA à [!DNL Marketo]. Utilisez cette page pour configurer et vérifier la connexion. Pour découvrir les outils, connaître les exigences de disponibilité et obtenir des exemples d’invite marketing, consultez [Opérations MCP et exemples d’invite](mcp-server-operations.md).

Lorsque votre outil d’IA appelle le serveur MCP, le serveur utilise les informations d’identification contenues dans cette requête pour exécuter l’appel API REST correspondant. Vous n’avez pas besoin d’installer, de déployer ou d’exécuter un logiciel côté serveur.

>[!IMPORTANT]
>
>Le protocole MCP (Model Context Protocol) est une norme open source émergente qui présente des risques pour la sécurité ou la fiabilité. Les intégrations du serveur Adobe MCP et la documentation associée sont fournies « en l’état », sans garantie d’aucune sorte.
>La connexion des clients ou serveurs MCP aux produits Adobe est une configuration choisie par le client. Ce dernier est chargé d’évaluer la sécurité et l’adéquation de toute intégration MCP. Adobe n’est pas responsable des problèmes résultant d’une mauvaise configuration, d’une utilisation abusive de MCP, de vulnérabilités dans les mises en œuvre tierces ou d’actions involontaires effectuées par le biais de workflows compatibles avec le serveur MCP.
>Pour réduire les risques, Adobe encourage à tester les intégrations dans un environnement Sandbox avant une utilisation productive et à examiner et valider soigneusement toutes les actions et réponses initiées par MCP avant de les confirmer ou de s’y fier.

## Cas d’utilisation

Pour trouver une invite pour votre rôle, voir [Exemples d&#39;invite par persona](mcp-server-operations.md#prompt-examples).

Le serveur permet d&#39;accéder à [!DNL Marketo] données et opérations. Votre assistant d’IA utilise les données renvoyées pour analyser les résultats ou coordonner un workflow. Par exemple :

| Rôle | Objectif | Exemple de workflow |
| ---- | ---- | ---------------- |
| Utilisateur ou utilisatrice marketing | Comprendre l’instance | Inspectez les programmes, les dossiers, les canaux et les activités enregistrées d’un prospect. |
| Utilisateur ou utilisatrice marketing | Analyse des performances | Comparez l’engagement des e-mails dans une fenêtre de création de rapports définie et préparez un rapport téléchargeable. |
| Utilisateur ou utilisatrice marketing | Préparation des ressources marketing | Créez un programme, créez une audience ou préparez un formulaire d’enregistrement à réviser. |
| Administrateur | Gouverner les ressources partagées | Examinez les balises de programme, les copies de programme régional et les listes dynamiques utilisées par plusieurs campagnes avant de les modifier. |
| Développeur | Mise à jour de la configuration de la campagne | Inspectez les règles de liste dynamique ou les paramètres de flux de campagne et appliquez une modification approuvée. |
| Administrateur ou développeur | Combinaison de données sur plusieurs systèmes | Comparez l’activité marketing aux résultats du CRM ou préparez un résumé de prospect pour une destination [!DNL Slack] approuvée. |

L&#39;accès CRM, la messagerie [!DNL Slack] et la génération de fichiers nécessitent des outils et des autorisations distincts dans votre assistant d&#39;IA. Ce ne sont pas des fonctionnalités fournies par le serveur MCP [!DNL Marketo]. Découvrez les outils disponibles avant de tenter un workflow et passez en revue les modifications et les destinations de partage de données avant de les approuver.

## Ce que fait et ne fait pas [!DNL Marketo Engage] MCP

Comprendre la portée de MCP permet de définir les attentes avant de connecter votre outil d’IA.

**MCP fait :**

* Fournir un accès à [!DNL Marketo] données et fonctionnalités via les API REST standard
* Exécutez les appels API en votre nom à l’aide des informations d’identification fournies avec chaque requête
* Prise en charge de plusieurs utilisateurs simultanés, chacun connecté avec ses propres informations d’identification
* Gérer automatiquement l’actualisation du jeton OAuth. Vous n’avez pas besoin de gérer l’expiration des jetons
* Fonctionnent dans des environnements isolés du client afin que vos données n’interagissent jamais avec la session d’un autre utilisateur

**MCP ne :**

* Utilisez, hébergez ou exécutez des modèles d’IA ou de machine learning. Votre outil d’IA effectue tout le traitement d’IA, et non le MCP
* Apprenez-en plus sur les données, y compris les données de vos clients, ou tirez des leçons de ces données.
* générer des prédictions, des recommandations ou des décisions ; La prise de décision est de la responsabilité de l’outil d’IA ou de l’utilisateur en aval
* Stocker ou conserver les informations d’identification, les données de requête ou l’état de session entre les requêtes
* Nécessite l’installation, le déploiement ou la gestion de tout logiciel côté serveur

Les demandes et réponses du MCP peuvent inclure des données au niveau du lead et des informations personnelles. Demandez uniquement les champs nécessaires à votre tâche et suivez les politiques de votre organisation avant d’exporter des données ou de les partager avec un autre service.

## Conditions préalables

* Une instance [!DNL Marketo] avec accès à l’API REST activé
* Accès au MCP activé pour votre identifiant de compte Munchkin
* Accès administrateur à la création d&#39;informations d&#39;identification d&#39;API dans [!DNL Marketo] LaunchPoint
* Un client d’IA compatible avec MCP qui prend en charge les en-têtes de requête HTTP et personnalisés diffusables
* Accès réseau à l’URL du serveur MCP : `https://marketo-mcp.adobe.io/mcp`

## Obtention des informations d’identification Marketo

Vous avez besoin des valeurs suivantes de votre instance [!DNL Marketo] :

* **Identifiant du client**
* **Secret du client**
* **ID de compte Munchkin**

Si vous les avez déjà, passez à [Configurer votre outil d’IA](#configure-your-ai-tool).

### ID client et secret client

1. Accédez à **[!UICONTROL Admin]** > **[!UICONTROL LaunchPoint]**.
1. Sélectionnez votre service d’API. Si vous n’en avez pas, sélectionnez **[!UICONTROL Nouveau]** > **[!UICONTROL Nouveau service]**, choisissez **[!UICONTROL Personnalisé]** comme type de service et affectez un utilisateur d’API dédié.
1. Sélectionnez **[!UICONTROL Afficher les détails]** et copiez les valeurs **[!UICONTROL ID client]** et **[!UICONTROL Secret client]**.

### ID de compte Munchkin

1. Accédez à **[!UICONTROL Admin]** > **[!UICONTROL Munchkin]**.
1. Copiez l’**[!UICONTROL ID de compte Munchkin]**. Le format est `XXX-XXX-XXX` et correspond au préfixe de l&#39;URL de votre instance.

## Configuration de votre outil d’IA

Les configurations varient légèrement en fonction de l’outil. Cette section fournit des exemples de connexion pour les outils courants.

>[!TIP]
>
>Pour vous connecter à plusieurs instances [!DNL Marketo], ajoutez des entrées distinctes dans votre configuration MCP avec des noms uniques : `marketo-prod` et `marketo-staging`, chacun avec les informations d’identification correspondantes.

>[!BEGINTABS]

>[!TAB Bureau Claude]

### Claude Desktop/Web {#claude-desktop}

Claude se connecte directement au serveur MCP hébergé. Vous n’avez pas besoin d’installer Node.js, de télécharger un pont ou de modifier `claude_desktop_config.json`.

1. Accédez à **[!UICONTROL Personnaliser]** > **[!UICONTROL Connecteurs]**.
1. Select **[!UICONTROL Ajouter]** > **[!UICONTROL Ajouter un connecteur personnalisé]**.
1. Saisissez `https://marketo-mcp.adobe.io/mcp`, puis sélectionnez **[!UICONTROL Continuer]**.
1. Saisissez un nom de connecteur et sélectionnez **[!UICONTROL Aucune connexion]** pour la méthode de connexion.
1. Sous **[!UICONTROL Autres options]**, sélectionnez **[!UICONTROL Ajouter un en-tête supplémentaire]**, faites défiler l’écran jusqu’à En-tête personnalisé... et ajoutez chaque en-tête requis :

   | Header | Valeur |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | Votre identifiant client |
   | `X-Marketo-Client-Secret` | Votre Secret Client |
   | `X-Marketo-Munchkin-Id` | Identifiant de votre compte Munchkin |

1. Sélectionnez **[!UICONTROL Ajouter]**.

Pour les plans Équipe et Entreprise, un propriétaire ou un administrateur autorisé doit ajouter le connecteur sous **[!UICONTROL Paramètres de l&#39;organisation]** > **[!UICONTROL Connecteurs]** avant que les membres puissent s&#39;y connecter. Si Claude n’approuve pas un nom d’en-tête personnalisé, contactez le support technique d’Anthropic pour demander une approbation.

Après avoir ajouté le connecteur, activez-le à partir du compositeur de conversation pour chaque conversation dans laquelle vous souhaitez l’utiliser. Voir l&#39;aide du connecteur MCP distant de [Claude](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp){target="_blank"}.

>[!TAB Curseur]

### Curseur {#cursor}

Ajoutez l’entrée `marketo` sous `mcpServers` dans `~/.cursor/mcp.json` pour votre compte d’utilisateur ou `.cursor/mcp.json` dans votre répertoire de projet. Conservez les serveurs existants et remplacez les espaces réservés d’informations d’identification par vos valeurs :

```json
{
  "mcpServers": {
    "marketo": {
      "url": "https://marketo-mcp.adobe.io/mcp",
      "headers": {
        "X-Marketo-Client-Id": "YOUR-CLIENT-ID",
        "X-Marketo-Client-Secret": "YOUR-CLIENT-SECRET",
        "X-Marketo-Munchkin-Id": "YOUR-MUNCHKIN-ID"
      }
    }
  }
}
```

Vérifiez que le serveur est sous tension dans les paramètres MCP de votre client. Voir l&#39;aide MCP de [Cursor](https://docs.grok.com/build/agents-window/mcp){target="_blank"}.

>[!TAB Code Claude CLI]

### Claude Code (CLI) {#claude-code}

Exécutez la commande suivante dans votre terminal en remplaçant vos informations d’identification :

```bash
claude mcp add --transport http marketo \
  https://marketo-mcp.adobe.io/mcp \
  --header "X-Marketo-Client-Id: YOUR-CLIENT-ID" \
  --header "X-Marketo-Client-Secret: YOUR-CLIENT-SECRET" \
  --header "X-Marketo-Munchkin-Id: YOUR-MUNCHKIN-ID"
```

La commande ajoute le serveur pour le projet en cours et votre compte utilisateur. Pour le rendre disponible dans plusieurs projets, ajoutez `--scope user`. Pour vérifier la connexion dans le code Claude, exécutez `/mcp`. Voir l&#39;aide MCP de [Claude Code](https://code.claude.com/docs/en/mcp){target="_blank"}.

La commande stocke les valeurs d’en-tête fournies dans la configuration client.

>[!TAB Codex OpenAI]

### Codex OpenAI {#codex}

Ajoutez les éléments suivants à `~/.codex/config.toml`, en préservant toute configuration existante :

```toml
[mcp_servers.marketo]
url = "https://marketo-mcp.adobe.io/mcp"

[mcp_servers.marketo.env_http_headers]
X-Marketo-Client-Id = "MARKETO_CLIENT_ID"
X-Marketo-Client-Secret = "MARKETO_CLIENT_SECRET"
X-Marketo-Munchkin-Id = "MARKETO_MUNCHKIN_ID"
```

Définir `MARKETO_CLIENT_ID`, `MARKETO_CLIENT_SECRET` et `MARKETO_MUNCHKIN_ID` dans l’environnement du processus qui exécute le Codex. Les valeurs dans `env_http_headers` sont des noms de variables d’environnement, et non des informations d’identification.

Démarrez une nouvelle session Codex et exécutez `/mcp` pour vérifier la connexion. Voir l’aide du MCP Codex d’[OpenAI](https://learn.chatgpt.com/docs/extend/mcp?surface=cli){target="_blank"}.

>[!TAB Interface de ligne de commande Gemini]

### Interface de ligne de commande Gemini

Pour ajouter le serveur MCP [!DNL Marketo Engage] à votre configuration utilisateur, définissez `MARKETO_CLIENT_ID`, `MARKETO_CLIENT_SECRET` et `MARKETO_MUNCHKIN_ID` dans votre environnement shell. Exécutez ensuite la commande suivante :

```bash
gemini mcp add --transport http -s user marketo https://marketo-mcp.adobe.io/mcp \
  -H "X-Marketo-Client-Id: $MARKETO_CLIENT_ID" \
  -H "X-Marketo-Client-Secret: $MARKETO_CLIENT_SECRET" \
  -H "X-Marketo-Munchkin-Id: $MARKETO_MUNCHKIN_ID"
```

Les valeurs d’en-tête enregistrées sont des informations d’identification, et non des références de variables d’environnement. Protégez le fichier de configuration et ne le validez pas pour le contrôle de version.

Pour ajouter le serveur à un projet à la place, omettez `-s user` et exécutez la commande à partir du répertoire du projet. Pour configurer le serveur manuellement, ajoutez les mêmes valeurs de serveur et d’en-tête sous `mcpServers` dans `.gemini/settings.json` ou `~/.gemini/settings.json`.

Redémarrez la session et exécutez `/mcp` pour vérifier la connexion. Voir l’aide MCP de l’interface de ligne de commande Gemini [1&rbrace;.](https://geminicli.com/docs/tools/mcp-server/){target="_blank"}

>[!TAB VS Code avec Copilote GitHub]

### VS Code avec pilote GitHub {#vscode}

Pour ajouter le serveur à Copilot avec la configuration guidée :

1. Dans une session de chat Copilot, sélectionnez l&#39;interface Copilot.
1. Exécutez la conversation **[!UICONTROL Chat : ouvrez Personnalisations]**, puis sélectionnez **[!UICONTROL Serveurs MCP]** > **[!UICONTROL Ajouter un serveur]**.
1. Saisissez un nom de serveur et `https://marketo-mcp.adobe.io/mcp`.
1. Select **[!UICONTROL HTTP]** et choisissez **[!UICONTROL Global]** > **[!UICONTROL Copilote global]**.
1. Ajoutez les trois en-têtes requis :

   | Header | Valeur |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | `${MARKETO_CLIENT_ID}` |
   | `X-Marketo-Client-Secret` | `${MARKETO_CLIENT_SECRET}` |
   | `X-Marketo-Munchkin-Id` | `${MARKETO_MUNCHKIN_ID}` |

1. Définissez les trois variables d’environnement dans l’environnement qui exécute VS Code ou l’hôte distant.
1. Enregistrez la configuration et démarrez une nouvelle session Copilot.

Vérifiez les invites d&#39;approbation de serveur. Ensuite, demandez à Copilot de répertorier les canaux [!DNL Marketo] disponibles pour vérifier la connexion.

Pour configurer le serveur sans la configuration guidée, ajoutez cette entrée à `mcpServers` dans `~/.copilot/mcp-config.json` ou dans `$COPILOT_HOME/mcp-config.json` si vous avez défini `COPILOT_HOME`. Conserver les serveurs existants :

```json
{
  "mcpServers": {
    "marketo": {
      "type": "http",
      "url": "https://marketo-mcp.adobe.io/mcp",
      "tools": ["*"],
      "headers": {
        "X-Marketo-Client-Id": "${MARKETO_CLIENT_ID}",
        "X-Marketo-Client-Secret": "${MARKETO_CLIENT_SECRET}",
        "X-Marketo-Munchkin-Id": "${MARKETO_MUNCHKIN_ID}"
      }
    }
  }
}
```

La configuration Copilot native utilise les références `mcpServers` et `${MARKETO_CLIENT_ID}`. Les fichiers gérés par l’éditeur, tels que `.vscode/mcp.json`, utilisent le format `servers` distinct et les références `${env:MARKETO_CLIENT_ID}`. La configuration Copilot ne lit pas directement ces fichiers ; seules les définitions éligibles peuvent être transférées. Ne mélangez pas les deux formats. Voir l’aide à la configuration MCP de [VS Code](https://code.visualstudio.com/docs/agents/reference/mcp-configuration){target="_blank"}.

>[!TAB Copilot Studio]

### Copilot Studio

Activez l’orchestration générative pour votre agent avant d’ajouter des outils MCP. Utilisez un connecteur personnalisé pour définir les trois en-têtes [!DNL Marketo] obligatoires. L’en-tête de clé API unique de l’assistant d’intégration MCP ne fournit pas les trois valeurs.

Sur la page **[!UICONTROL Outils]** de votre agent, sélectionnez **[!UICONTROL Ajouter un outil]** > **[!UICONTROL Nouvel outil]** > **[!UICONTROL Connecteur personnalisé]**. Dans Power Apps, créez un connecteur personnalisé et utilisez l’**[!UICONTROL éditeur Swagger]** pour saisir la définition suivante :

```yaml
swagger: '2.0'
info:
  title: Marketo MCP Server
  description: Connect to the Marketo MCP server.
  version: 1.0.0
host: marketo-mcp.adobe.io
basePath: /
schemes:
  - https
paths:
  /mcp:
    post:
      summary: Marketo MCP Server
      description: Invoke the Marketo MCP server.
      operationId: InvokeServer
      x-ms-agentic-protocol: mcp-streamable-1.0
      parameters:
        - name: X-Marketo-Client-Id
          in: header
          description: Client ID.
          type: string
          required: true
        - name: X-Marketo-Client-Secret
          in: header
          description: Client secret.
          type: string
          required: true
        - name: X-Marketo-Munchkin-Id
          in: header
          description: Munchkin ID.
          type: string
          required: true
      responses:
        '200':
          description: Immediate Response
securityDefinitions: {}
security: []
```

Enregistrez ou mettez à jour le connecteur, puis revenez à Copilot Studio. Ajoutez le connecteur à votre agent, puis ouvrez la section **[!UICONTROL Entrées]** du connecteur. Ajoutez chaque en-tête comme entrée et indiquez sa valeur à partir de la connexion ou d’une expression Power Fx contrôlée. N’incluez pas d’informations d’identification dans la définition OpenAPI et les instructions de l’agent.

Si vous mettez à jour la définition OpenAPI d’un connecteur existant, supprimez et ajoutez à nouveau le connecteur dans chaque agent qui l’utilise. L’agent doit actualiser ses entrées de connecteur avant que les modifications ne soient disponibles.

>[!IMPORTANT]
>
>La prise en charge de l’en-tête personnalisé de Copilot Studio a rencontré des problèmes lors du transfert des noms d’en-tête commençant par `X-`. Vérifiez que les trois noms exacts d’en-tête Marketo atteignent le serveur. Si un en-tête n’est pas transféré, contactez l’assistance Microsoft ; ne le renommez pas, car le serveur MCP Marketo requiert ces noms.

Consultez l&#39;aide de [Microsoft pour connecter un agent à un serveur MCP existant](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent){target="_blank"} et [ajouter des en-têtes personnalisés aux connecteurs MCP dans Copilot Studio](https://microsoft.github.io/mcscatblog/posts/mcp-custom-headers/){target="_blank"}.

>[!TAB Glean]

### Glaner {#glean}

Pour ajouter `https://marketo-mcp.adobe.io/mcp`, suivez l’aide à la configuration du serveur MCP de [Glean](https://docs.glean.com/administration/tools/connect-remote-mcp-servers-to-glean){target="_blank"}. Consultez d’abord le catalogue **[!UICONTROL Connecteurs]**. Pour un serveur personnalisé ou non répertorié, utilisez **[!UICONTROL Admin Console]** > **[!UICONTROL Platform]** > **[!UICONTROL Outils]** > **[!UICONTROL Importer des outils depuis le serveur MCP]**.

L’équipe d’assistance de [Glean doit configurer les en-têtes personnalisés](https://docs.glean.com/administration/tools/mcp-custom-headers){target="_blank"} ci-dessous. Incluez le nom du serveur, l’URL et les noms d’en-tête requis dans votre demande d’assistance et coordonnez la gestion sécurisée des valeurs d’identification. Une connexion par clé API standard seule ne fournit pas les trois en-têtes.

| Header | Valeur |
| ------ | ----- |
| `X-Marketo-Client-Id` | Votre identifiant client |
| `X-Marketo-Client-Secret` | Votre Secret Client |
| `X-Marketo-Munchkin-Id` | Identifiant de votre compte Munchkin |

Une fois que Glean a confirmé que les en-têtes sont actifs, testez la connexion avec une requête en lecture seule avant de rendre les outils disponibles pour d’autres utilisateurs.

>[!TAB Autres outils]

### Autres outils {#other-tools}

Adobe héberge le serveur MCP [!DNL Marketo] et l’expose à une URL publique. Tout client MCP prenant en charge des serveurs distants via un transport HTTP en flux continu s’y connecte.
Les clients qui prennent en charge les connexions HTTP distantes directes n&#39;ont pas besoin d&#39;un pont ou d&#39;un logiciel serveur installé localement. Si votre outil n’est pas répertorié ci-dessus, utilisez les détails de connexion ci-dessous pour le configurer manuellement.

**Détails de la connexion :**

| Paramètre | Valeur |
| ------- | ----- |
| Transport | HTTP (flux HTTP) |
| URL du serveur | `https://marketo-mcp.adobe.io/mcp` |

**En-têtes d&#39;authentification :**

Envoyez les trois en-têtes avec chaque requête. L’emplacement où vous saisissez l’URL du serveur et les en-têtes dépend de votre outil. Consultez donc sa documentation MCP.

| Header | Valeur |
| ------ | ----- |
| `X-Marketo-Client-Id` | Votre identifiant client |
| `X-Marketo-Client-Secret` | Votre Secret Client |
| `X-Marketo-Munchkin-Id` | Identifiant de votre compte Munchkin |

Si votre outil accepte une configuration JSON, commencez par les exemples [Cursor](#cursor) ou [VS Code](#vscode), puis ajustez les clés et la syntaxe de la variable d’environnement pour qu’elles correspondent au schéma de votre outil.

>[!ENDTABS]

Après vous être connecté, demandez à votre assistant IA d’utiliser le serveur MCP [!DNL Marketo] pour répertorier les canaux disponibles sans modifier les données. Inspectez l’appel d’outil et sa réponse pour confirmer que la requête utilise le serveur prévu et renvoie des données sans erreur de connexion ou d’authentification.

## Opérations disponibles {#available-operations}

Utilisez votre assistant connecté pour découvrir les outils actuels plutôt que de vous fier à une liste de commandes fixe. Voir [Découvrir les opérations disponibles](mcp-server-operations.md#supported-operations) pour les invites de découverte et les restrictions d’informations d’identification du client.

Pour obtenir des exemples orientés tâche couvrant les programmes, les campagnes, les audiences, les formulaires et les rapports, voir [Exemples d&#39;invite](mcp-server-operations.md#prompt-examples).

## Dépannage

| Erreur | Cause | Corriger |
| ------- | ------- | ----- |
| « Informations d’identification Marketo non fournies » | Un ou plusieurs `X-Marketo-Client-Id`, `X-Marketo-Client-Secret` ou `X-Marketo-Munchkin-Id` sont manquants. | Vérifiez que tous les en-têtes d’informations d’identification du client Marketo sont présents dans votre configuration. |
| « 401 Non Autorisé » | Vos informations d’identification sont manquantes, non valides ou expirées. Avec les informations d’identification du client Marketo, l’ID client ou le secret client est incorrect. Avec un jeton IMS, le jeton n’est pas valide ou a expiré. | Vérifiez les informations d’identification de votre méthode d’authentification. Pour les informations d’identification du client, revérifiez l’**[!UICONTROL ID client]** et le **[!UICONTROL Secret client]** dans **[!UICONTROL Admin]** > **[!UICONTROL LaunchPoint]**. Pour un jeton IMS, générez un nouveau jeton et mettez à jour l’en-tête `Authorization`. |
| « 403 Interdit » | Vos informations d&#39;identification sont valides, mais votre instance [!DNL Marketo] n&#39;est pas activée pour l&#39;accès MCP. | Contactez votre administrateur [!DNL Marketo] MCP pour activer l’accès MCP pour votre ID de compte Munchkin. |
| « Trop de requêtes » (limite de taux) | Vous avez envoyé trop de requêtes en une courte période ou trop de requêtes au même moment et avez atteint les limites de l’API de votre instance [!DNL Marketo]. | Réduisez la fréquence et le nombre de requêtes que vous envoyez à la fois, et patientez quelques instants avant de réessayer. Utilisez un utilisateur d’API dédié pour suivre et gérer votre quota. |
| Timeout ou refus de la connexion | Le serveur MCP est inaccessible depuis votre réseau. | Vérifiez que vous pouvez accéder à l’URL du serveur à partir de votre environnement. Vérifiez les exigences VPN, le cas échéant. |
| Les appels d’outils renvoient des résultats vides | L’utilisateur de l’API ne dispose pas des autorisations pour le type de ressource demandé. | Demandez à votre administrateur [!DNL Marketo] de passer en revue le rôle et les autorisations de l’utilisateur API. |

## Considérations relatives à la sécurité

>[!IMPORTANT]
>
>Utilisez un utilisateur d’API dédié dans [!DNL Marketo] avec uniquement les autorisations requises pour votre travail. Ne réutilisez pas les informations d’identification d’administrateur pour l’accès à l’API.

* **Informations d’identification par demande.** L’ID client, le secret client et l’ID Munchkin sont transmis dans les en-têtes HTTP avec chaque requête. Le serveur ne conserve pas les informations d’identification du client.
* **Isolement multi-locataire.** Chaque requête utilise son propre jeu d’informations d’identification. Vos données n’interagissent avec aucune session d’un autre utilisateur.
* **Identifiant Munchkin.** Le serveur accepte uniquement les requêtes pour les instances [!DNL Marketo] approuvées. Les requêtes utilisant un ID Munchkin non autorisé sont rejetées avec une erreur 403.
* **Limites de débit d’API.** Le serveur MCP hérite des limites de débit d&#39;API de votre instance [!DNL Marketo]. Utilisez un utilisateur d’API dédié pour suivre et gérer la consommation des quotas.
* **Gardez les informations d&#39;identification hors du contrôle de version.** Utilisez la gestion des secrets ou la syntaxe des variables d’environnement prises en charge par votre client. La syntaxe diffère selon le client, et l’extension de shell dans une commande de configuration peut toujours enregistrer les informations d’identification littérales dans un fichier de configuration. Protégez les fichiers de configuration personnels ainsi que les fichiers du référentiel.

## Gouvernance et conservation des données

### Gestion des informations d’identification

* Le service ne conserve pas les informations d’identification du client, qui les fournit chaque demande, ce qui permet de limiter l’exposition aux informations d’identification dans le service.

### Modèle d’interaction API

* Utilisation des agents : les agents utilisent le serveur MCP pour appeler les API Marketo prises en charge.
* Alignement du modèle d’authentification : le service utilise le même modèle d’authentification API externe documenté pour les API Marketo.

### Authentification et autorisation

* Privilèges de moindre importance : les autorisations effectives sont héritées de l’utilisateur de l’API Marketo uniquement affecté au service LaunchPoint du client, ce qui permet l’administration avec les privilèges de moindre importance dans la configuration Marketo du client.
* Aucune persistance des jetons côté serveur : le service continue d’éviter le stockage côté serveur des informations d’identification du client ou des jetons.  

### Journalisation et surveillance

* Journalisation de sécurité : les journaux JSON structurés sont acheminés par le biais de Fluent Bit vers Splunk, avec le masquage des données sensibles et un filtrage supplémentaire pour prendre en charge les exigences de conformité.
* Support d’audit : ces contrôles prennent en charge la surveillance continue de la disponibilité du service, des événements liés à la sécurité et de la qualité opérationnelle.
* Aucun stockage secret côté serveur : le déploiement MCP ne stocke pas les informations d’identification des clients et les clients doivent les fournir par demande.
* Gestion des jetons : les jetons d’accès sont de courte durée, les réponses des jetons sont marquées comme étant hors magasin et les jetons sont acceptés par le biais de mécanismes d’autorisation standard plutôt que par la transmission de chaînes de requête.
* Accès opérationnel basé sur les rôles : l’accès au déploiement administratif est régi par les rôles de l’infrastructure Adobe et les contrôles basés sur les groupes, tandis que les autorisations relatives aux plans de données sont héritées de la configuration utilisateur de l’API Marketo du client.
* Audit et observabilité : la journalisation de la sécurité, le masquage, la surveillance et les alertes sont activés pour prendre en charge les enquêtes, le suivi de l’intégrité des services et la supervision opérationnelle.
