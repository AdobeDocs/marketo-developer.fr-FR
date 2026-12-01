---
title: Types de champs
feature: REST API
description: Liste complète des types de champs Marketo avec des définitions, des exemples et des formats, y compris la date-heure ISO 8601, les limites de zone de texte, la devise et la valeur booléenne.
exl-id: a0ba9e02-ed42-4be3-9cdd-a97fee9a726e
TQID: 'https://experienceleague.adobe.com/Q-L1NCCS1caYip-niSrBAkp6k37ErzmsLCFvn7fRJW0'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
subfeature_v2:
  - id: ad89fb33-8541-4339-afe7-bb13d1633714
    internal-label: Flow Step
  - id: cf1396d8-ab85-4e93-b35d-d9b573024abf
    internal-label: REST APIs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: bff6d0849a64e77586d23687e70b085d829d2557
workflow-type: tm+mt
source-wordcount: '463'
ht-degree: 7%
---
# Types de champs

Le tableau suivant décrit les types de champs disponibles dans Marketo. Pour plus d&#39;informations, consultez le glossaire des [limites de champs personnalisés](https://experienceleague.adobe.com/fr/docs/marketo/using/product-docs/administration/field-management/custom-field-type-glossary) et [limites de champs Marketo par type de champ](https://nation.marketo.com/t5/knowledgebase/marketo-field-limits-by-field-type/ta-p/251613).

| Type de champ | Description | Exemple |
| --- | --- | --- |
| Datetime | Utilisé pour saisir une date et une heure. Suit le format [W3C](https://www.w3.org/TR/NOTE-datetime) (ISO 8601). Il est recommandé d’inclure le décalage du fuseau horaire. Date de fin plus les heures et les minutes : `YYYY-MM-DDThh:mm:ssTZD` où TZD est `+hh:mm` ou `-hh:mm` Remarque : certaines API de ressources renvoient « Z+0000 » au format TZD pour `updatedAt` et `createdAt`. | 2010-05-07T15:41:32-05:00 |
| E-mail | Un champ de chaîne qui accepte les adresses e-mail | `<example@example.com>` |
| Flottante | Champ numérique contenant des nombres réels et pouvant utiliser une décimale. | 10,4 |
| Nombre entier | Nombre entier | 10 |
| Formule | Champs dont les valeurs sont générées en manipulant les données d’autres champs présents sur un enregistrement de prospect. Elles ne sont pas exportées et ne peuvent pas être utilisées dans des campagnes intelligentes. | Voir cet [article](https://experienceleague.adobe.com/fr/docs/marketo/using/product-docs/administration/field-management/create-and-use-a-concatenated-string-formula-field) |
| Pourcentage | Un pourcentage exprimé sous la forme d’un entier | 30 |
| URL | Champ de texte qui limite la saisie aux URL, y compris le protocole de l’URL. | `<http://example.com/>` |
| Téléphone | Numéro de téléphone | 111-111-1111 |
| Zone de texte | Texte plus long. | Prend en charge jusqu’à 30 000 octets. Les caractères ASCII standard utilisent 1 octet par caractère (jusqu’à 30 000 caractères). Les caractères Unicode peuvent utiliser jusqu’à 4 octets par caractère (ce qui réduit le nombre de caractères autorisés à moins de 30 000 caractères). |
| Chaîne | Texte plus court | Texte jusqu’à 255 caractères |
| Score | Champ entier qui peut être manipulé avec l’étape Modifier le flux de score | 10 |
| Booléen (précédemment Case à cocher) | Permet aux utilisateurs de sélectionner une valeur True (cochée) ou False (non cochée). | True |
| Devise | Champ flottant représentant le type de devise par défaut sélectionné pour l’abonnement Marketo | 10,40 |
| Date | Utilisé pour la date. Suit le format W3C. | 2010-05-07 |
| Référence | Champ de chaîne contenant une clé vers un autre enregistrement (clé étrangère). | Contact de la société |

Les valeurs Date et DateTime doivent être comprises entre `1000-01-01` et `9999-12-31`.
La plage DateTime incluse est comprise entre `1000-01-01T00:00:00` et `9999-12-31T23:59:59`, après la conversion en Amérique/Chicago. Les valeurs de date ne sont pas converties selon le fuseau horaire.

Sur les écritures du service d’objet direct, les valeurs `Date` et `DateTime` en forme d’ISO en dehors de cette plage sont ignorées.
Les mises à jour conservent la valeur existante et les créations utilisent la valeur par défaut.
D’autres valeurs incorrectes conservent leur gestion existante. L&#39;envoi de `null` explicite définit uniquement cet attribut sur SQL `NULL` et ne supprime pas l&#39;enregistrement.
Pour les écritures MktSync, les valeurs hors plage `Date` et `DateTime` sont envoyées comme `null` explicites.
