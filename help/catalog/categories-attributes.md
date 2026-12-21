---
title: Attributs de catégorie
description: Créez et gérez des attributs de catégorie dans votre catalogue.
autotag-review: '2026-12-14T23:47:34.083Z'
TQID: 'https://experienceleague.adobe.com/TtBd7BGUk32u-6FIu-09zmtrYPjTV8Ow0wQIVCjYWyw'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: ad53064dbb044b80ef61937b7507fda1f9ab0573
workflow-type: tm+mt
source-wordcount: '302'
ht-degree: 1%
---

# Attributs de catégorie

>[!NOTE]
>
>Cette fonctionnalité est disponible pour **Adobe Commerce sur le cloud ou sur site** intégré à Adobe Commerce Optimizer via [[!DNL Adobe Commerce Optimizer Connector]](https://experienceleague.adobe.com/en/docs/commerce/aco-optimizer-connector/overview).

Les attributs de catégorie sont des champs supplémentaires utilisés pour décrire les catégories de votre catalogue. Par exemple, vous pouvez ajouter des champs pour un sous-titre de catégorie ou un résumé. La configuration du magasin définit les attributs disponibles lorsque vous configurez une catégorie.

Vous pouvez définir un attribut de catégorie comme l’un des types suivants :

* `Text Field` : champ d’une seule ligne permettant de saisir du texte, tel qu’un sous-titre.
* `Text Area` : champ de plusieurs lignes permettant de saisir un texte plus long, tel qu’un résumé.
* `Yes/No` : une sélection avec des valeurs `Yes` et `No` prédéfinies
* `Date` : champ permettant de sélectionner ou de saisir une date, indiquant le moment où un événement se produit.

## Gérer les attributs de catégorie

La page _[!UICONTROL Category Attributes]_&#x200B;affiche les attributs disponibles pour les catégories.

![Grille des attributs de catégorie](./assets/category-attributes-grid.png){width="600" zoomable="yes"}

La grille contient les informations suivantes :

| Colonne | Description |
|--- |--- |
| [!UICONTROL ID] | Identifiant unique attribué à l’attribut . |
| [!UICONTROL Attribute Code] | Nom interne utilisé pour identifier l’attribut. |
| [!UICONTROL Default Label] | Libellé qui identifie l’attribut. |
| [!UICONTROL Data Type] | Type d’informations que l’attribut contient. |

{style="table-layout:auto"}

Utilisez les [contrôles de filtre](../getting-started/admin-grid-controls.md) pour trouver un attribut de catégorie dans la grille. Utilisez le menu **[!UICONTROL Select]** de la colonne _[!UICONTROL Action]_&#x200B;pour gérer un attribut.

## Création d’un attribut de catégorie

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > [!UICONTROL Attributes] > **[!UICONTROL Category]**.

1. Dans le coin supérieur droit, cliquez sur **[!UICONTROL Add New Attribute]**.

   ![Propriétés de l’attribut de catégorie](./assets/category-attribute-properties.png){width="600" zoomable="yes"}

1. Pour **[!UICONTROL Default Label]**, saisissez un libellé qui identifie l&#39;attribut.

1. Saisissez un **[!UICONTROL Attribute Code]** unique.

   Le code d’attribut doit utiliser des lettres minuscules et des chiffres, les traits de soulignement étant autorisés. Le code doit commencer par une lettre et ne peut pas contenir d’espaces.

1. Définissez **[!UICONTROL Data Type]** sur le type d&#39;informations que l&#39;attribut contient.

   | Type de données | Description |
   |--- |--- |
   | [!UICONTROL Text Field] | Champ d’une seule ligne permettant de saisir du texte. |
   | [!UICONTROL Text Area] | Champ de plusieurs lignes permettant de saisir du texte plus long. |
   | [!UICONTROL Yes/No] | Une sélection avec des valeurs `Yes` et `No` prédéfinies. |
   | [!UICONTROL Date] | Champ de sélection ou de saisie d’une date. |

   {style="table-layout:auto"}

1. Cliquez sur **[!UICONTROL Save]**.
