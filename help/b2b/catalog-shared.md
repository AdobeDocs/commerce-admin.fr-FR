---
title: Présentation du catalogue partagé
description: Découvrez les catalogues partagés fournis par Adobe Commerce B2B et comment les utiliser pour gérer des catalogues contrôlés avec une tarification personnalisée pour différents comptes de société.
exl-id: cf7c9099-9b7d-407b-adb9-06a4815624ee
feature: B2B, Companies, Catalog Management
TQID: 'https://experienceleague.adobe.com/9w%2D%2D%2DIjoMFMTgsCSfjp8E0W7Xlp0dxvExVyLMCAJw-c'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
subfeature_v2:
  - id: b01a71b7-d17a-42b2-a9ac-af4b8d9d2ef5
    internal-label: 2FA
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 25248751a94355dc814e4e554641f8157fcaa6b4
workflow-type: tm+mt
source-wordcount: '598'
ht-degree: 0%
---
# Présentation du catalogue partagé

Adobe Commerce B2B vous permet de gérer des catalogues _partagés_ avec des prix personnalisés pour différentes sociétés. Outre le catalogue de produits standard _principal_, il permet aux clients d’accéder à deux types de catalogues partagés avec des structures de tarification différentes.

Si la fonction de catalogue partagé [&#128279;](enable-basic-features.md) est activée dans la configuration, le catalogue principal d’origine reste visible par l’administrateur, mais seul le catalogue public partagé par défaut (général) est visible depuis le storefront. En outre, vous pouvez créer des catalogues personnalisés visibles uniquement pour les membres de comptes [société](account-companies.md) spécifiques.

Pour le catalogue public partagé `Default (General)`, vous devez affecter des produits pour afficher le catalogue sur le storefront. Par défaut, il est vide et ne contient aucun produit.

>[!NOTE]
>
>**[Version B2B 1.3.0](release-notes.md#b2b-v130) et versions ultérieures** — Lorsque vous créez un catalogue partagé, chaque autorisation de [catégorie](../catalog/category-permissions.md) pour le catalogue est définie sur _[!UICONTROL Allow for the Display Product Prices]_&#x200B;et&#x200B;_[!UICONTROL Add to Cart]_ pour les groupes de clients auxquels cet accès est affecté dans les paramètres d’autorisation du catalogue. Auparavant, ces paramètres étaient automatiquement définis sur `Deny` même lorsque les autorisations de catalogue étaient définies sur `Allow`.

>[!IMPORTANT]
>
>Tous les paramètres d’autorisation de groupe [existants](../configuration-reference/catalog/catalog.md#category-permissions) sont ignorés par les catégories **_all_** du catalogue lorsque la fonctionnalité **_[!UICONTROL Shared Catalog]_** est activée. [!UICONTROL Shared Catalog] contrôle entièrement toutes les autorisations de catégorie du catalogue lorsqu&#39;il est activé.

La page _[!UICONTROL Shared Catalogs]_&#x200B;permet d’accéder aux outils utilisés pour gérer vos catalogues partagés. La page est similaire à l’[espace de travail d’administration](../getting-started/admin-workspace.md) standard, avec des filtres et des commandes d’action. La grille répertorie tous les catalogues partagés, y compris le catalogue public partagé par défaut et tous les catalogues personnalisés que vous avez configurés.

![Catalogues Partagés](./assets/shared-catalogs-grid.png){width="700" zoomable="yes"}

## Accéder à la page [!UICONTROL Shared Catalogs]

Dans la barre latérale _Admin_, accédez à **[!UICONTROL Catalog]** > **[!UICONTROL Shared Catalogs]**.

## Contrôles des actions

Les commandes [actions](../getting-started/admin-actions-control.md) dans le coin supérieur gauche peuvent être utilisées avec la commande Actions en masse pour supprimer les catalogues partagés sélectionnés qui ne sont plus nécessaires. Dans la grille, la colonne _[!UICONTROL Actions]_&#x200B;contient la sélection complète d’outils pour gérer vos catalogues partagés.

![Actions De Catalogue Partagées](./assets/shared-catalog-grid-action-column-controls.png){width="350"}

| Contrôle | Description |
|------|-----------|
| [[!UICONTROL Set Pricing and Structure]](catalog-shared-pricing-structure.md) | Détermine la sélection de produits et la tarification personnalisée disponibles dans le catalogue partagé. |
| [[!UICONTROL Assign Companies]](catalog-shared-assign-companies.md) | Détermine quelles sociétés peuvent accéder à un catalogue partagé. |
| [[!UICONTROL General Settings]](catalog-shared-manage.md) | Détermine les informations détaillées du catalogue, notamment le nom, le type de catalogue, la classe de taxe du client et la description. |
| [!UICONTROL Delete] | Supprime les catalogues partagés sélectionnés. |

{style="table-layout:auto"}

## Descriptions des colonnes

| Titre | Description |
|--- |--- |
| [!UICONTROL Select] | Sélectionne les enregistrements de catalogue partagé pour appliquer une action. Le contrôle de l’en-tête peut être utilisé pour sélectionner tous les enregistrements de catalogue partagés de la grille ou pour les désélectionner. Pour sélectionner un catalogue partagé individuel, cochez la case. |
| [!UICONTROL ID] | Identifiant numérique unique attribué en séquence lors de la création du catalogue. |
| [!UICONTROL Name] | Nom du catalogue partagé. Par défaut, le catalogue partagé par défaut (Général) est disponible. |
| [!UICONTROL Type] | Identifie le type de catalogue partagé comme suit : <br/>**[!UICONTROL Public]**- Le catalogue partagé public par défaut est créé automatiquement lors de l’installation d’Adobe Commerce B2B. Il est initialement affecté aux groupes de clients `General` et `Not Logged In` et est visible par les invités et les clients individuels connectés qui ne sont pas associés à une entreprise. Le système ne prend en charge qu’un seul catalogue public partagé à la fois.<br/>**[!UICONTROL Custom]** - Un catalogue partagé personnalisé contient un prix qui n&#39;est visible que pour les associés connectés des comptes de société affectés. Vous pouvez créer autant de catalogues partagés personnalisés que nécessaire. |
| [!UICONTROL Customer Tax Class] | Classe de taxe affectée au groupe de clients correspondant. Cette colonne n’apparaît pas dans la grille par défaut, mais peut être ajoutée en modifiant la disposition des colonnes. |
| [!UICONTROL Created At] | Date et heure de création du catalogue partagé. |
| [!UICONTROL Created By] | Prénom et nom de l’administrateur du magasin qui a créé le catalogue partagé. |
| [!UICONTROL Action] | Répertorie les actions pouvant être appliquées aux catalogues sélectionnés. Options : `Set Pricing and Structure` / `Assign Companies` / `General Settings` / `Delete` |

{style="table-layout:auto"}
