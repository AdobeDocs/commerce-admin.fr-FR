---
title: Créer des catégories
description: Vous pouvez créer autant de sous-catégories supplémentaires que nécessaire, en fonction de la profondeur de menu maximale définie dans la configuration.
exl-id: 8ba5fc1a-3bf2-4a29-bbc3-709fc0ad7497
feature: Catalog Management, Categories
TQID: https://experienceleague.adobe.com/BZwvDT-VCy2JS9RpQT-IdG9s22genACydrfHcyWmCls
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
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
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f9328d84176d537c56109420039f13ef196f869f
workflow-type: tm+mt
source-wordcount: '1278'
ht-degree: 0%
---
# Créer des catégories

La structure des catégories de votre catalogue s’apparente à une arborescence inversée, avec la racine en haut. Chaque section de l’arborescence peut être développée et réduite. Toutes les catégories désactivées ou masquées sont grisées. Les catégories du premier niveau (sous la [racine](category-root.md)) apparaissent généralement sous forme d&#39;options dans le [menu principal](navigation-top.md). Vous pouvez créer autant de sous-catégories supplémentaires que nécessaire, en fonction de la profondeur de menu maximale définie dans la configuration. Vous pouvez faire glisser des catégories vers d’autres emplacements de l’arborescence. Le numéro d’ID de catégorie s’affiche entre parenthèses après le nom de la catégorie en haut de la page.

Pour un site web comportant plusieurs [magasins](../stores-purchase/stores.md#add-stores), vous pouvez créer une catégorie racine différente pour chaque magasin qui définit l’ensemble des catégories utilisées pour la [navigation supérieure](navigation-top.md).

![Arborescence des catégories](./assets/category-selected.png){width="700" zoomable="yes"}

## Bonnes pratiques

Utilisez ces bonnes pratiques lorsque vous planifiez et créez des catégories.

### Structure des catégories

La structure des catégories dans le menu principal peut avoir un impact sur l’expérience client et les performances. Il est recommandé d’identifier une catégorie de niveau supérieur globale et d’éviter de créer d’autres catégories portant le même nom. Par exemple, plutôt que d’avoir plusieurs catégories pour « Enfants » organisées sous différents services, comme `Clothing/Kids`, `Shoes/Kids`, `Accessories/Kids`. Il peut être plus efficace de créer la catégorie parente de niveau supérieur `Kids`, puis de créer des sous-catégories selon les besoins ci-dessous. Conservez la cohérence avec la structure des catégories et utilisez la même approche pour tous les types de produits de votre catalogue.

### Règles métier et automatisation

Tenez compte de la structure de catégories et des valeurs d’attribut disponibles lors de l’utilisation de la logique commerciale pour afficher des éléments similaires sur une page de catalogue ou pour configurer une promotion personnalisée, un processus automatisé ou des critères de recherche. Par exemple, si vous spécifiez « polo » comme catégorie parent, les résultats peuvent inclure des produits mixtes non appropriés en fonction du sexe et de l’âge. Cependant, si vous correspondez à une sous-catégorie spécifique de polos, les résultats sont plus étroits et sont susceptibles de plaire à un client spécifique. Les résultats peuvent être encore plus spécifiques lorsqu’ils sont combinés à d’autres valeurs d’attribut qui ciblent un client spécifique. Tenez compte du nombre de produits qui doivent être filtrés et récupérés lors du référencement d’un chemin de catégorie spécifique. La différence de résultats peut être spectaculaire. Tenez compte des différents résultats renvoyés par les chemins d’accès aux catégories suivants :

- `[Category:  All Products/Shirts/Father's Day/Polos/Sale]`
- `[Category Path: Men/Shirts/Polos]`
- `[Child Category: Polos]`

Il est important de définir clairement les relations catégorielles, telles que :

- catégorie parente
- sous-catégorie
- chemin d’accès de la catégorie

Définissez également les mots-clés et attributs associés, tels que :

- disponibilités
- prix de vente
- marque
- taille
- couleur

## Étape 1 : créer une catégorie

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Catalog]** > **[!UICONTROL Categories]**.

1. Pour déterminer où la nouvelle catégorie sera disponible, définissez **[!UICONTROL Store View]**.

1. Dans l’arborescence des catégories, sélectionnez la catégorie parent de la nouvelle catégorie.

   Le parent se trouve un niveau au-dessus de la nouvelle catégorie.

   Si vous commencez sans données, il se peut que la liste ne contienne que deux catégories : _Catégorie par défaut_, qui est la racine, et _Exemple de catégorie_

1. Cliquez sur **[!UICONTROL Add Subcategory]**.

## Étape 2 : compléter les informations de base

1. Pour que la catégorie soit immédiatement disponible dans le magasin, définissez **[!UICONTROL Enable Category]** sur `Yes`.

1. Pour inclure la catégorie dans la [navigation supérieure](navigation-top.md), définissez **[!UICONTROL Include in Menu]** sur `Yes`.

1. Saisissez **[!UICONTROL Category Name]**.

   ![Informations de base sur les catégories](./assets/catalog-categories-currently-active.png){width="500" zoomable="yes"}

1. cliquez sur **[!UICONTROL Save]** et continuez.

## Étape 3 : remplir le contenu de la catégorie

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Content]**.

   ![Contenu de la catégorie](./assets/category-content.png){width="600" zoomable="yes"}

1. Pour afficher un **[!UICONTROL Category Image]** en haut de la page, vous pouvez charger votre propre image ou utiliser une image qui existe dans le [espace de stockage multimédia](../content-design/media-storage.md).

   - Pour charger votre propre image, cliquez sur **[!UICONTROL Upload]** et choisissez l’image que vous souhaitez représenter dans la catégorie.

   - Pour utiliser des images du stockage multimédia, cliquez sur **[!UICONTROL Select from Gallery]** et sélectionnez l&#39;image que vous souhaitez représenter la catégorie.

   Dans la Galerie de médias, vous pouvez également utiliser l’[intégration d’Adobe Stock](../content-design/adobe-stock.md) pour rechercher une image appropriée en cliquant sur **[!UICONTROL Search Adobe Stock]**.

   >[!NOTE]
   >
   > Si AEM Assets est activé, consultez [Gérer les catégories](../content-design/aem-assets-manage.md) pour plus d’informations.

1. Pour **[!UICONTROL Description]**, saisissez le texte ou tout autre contenu que vous souhaitez afficher sur la page de destination de la catégorie.

   Pour plus d&#39;informations, voir [Contenu de la catégorie](categories-content-settings.md).

1. Pour inclure un bloc de contenu sur la page de destination de la catégorie, sélectionnez le **[!UICONTROL CMS Block]** que vous souhaitez afficher.

1. Cliquez sur **[!UICONTROL Save]** et continuez.

## Étape 4 : remplir les paramètres d&#39;affichage

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Display Setting]**.

   ![Paramètres d’affichage](./assets/category-display-settings.png){width="600" zoomable="yes"}

   Pour plus d&#39;informations sur ces options, voir Pour plus d&#39;informations sur ces options, voir [Paramètres d&#39;affichage](categories-display-settings.md).

1. Définissez **[!UICONTROL Display Mode]** sur l&#39;un des éléments suivants :

   - `Products Only`
   - `Static Block Only`
   - `Static Block and Products`

1. Si vous souhaitez que la page de catégorie inclue la section _`Filter by Attribute`_de la navigation superposée, définissez **[!UICONTROL Anchor]**&#x200B;sur `Yes`.

1. Pour les options **[!UICONTROL Available Product Listing Sort By]**, sélectionnez une ou plusieurs des valeurs disponibles pour que les clients puissent trier la liste. Ce paramètre ne s’applique pas au widget de page de liste de produits [!DNL Live Search] [&#128279;](https://experienceleague.adobe.com/en/docs/commerce/live-search/live-search-storefront/plp-styling).

   Par défaut, toutes les valeurs disponibles sont incluses. Pour modifier les sélections, désélectionnez la case **[!UICONTROL Use All]**. Par exemple, les valeurs peuvent inclure :

   - `Position`
   - `Product Name`
   - `Price`

1. Pour définir l&#39;ordre de tri par défaut pour la catégorie, choisissez la valeur **[!UICONTROL Default Product Listing Sort By]**. Ce paramètre ne s’applique pas au widget de page de liste de produits [!DNL Live Search] [&#128279;](https://experienceleague.adobe.com/en/docs/commerce/live-search/live-search-storefront/plp-styling).

1. Pour modifier le paramètre de navigation par couches par défaut [étape de prix](navigation-layered.md#configure-price-navigation), procédez comme suit :

   - Décochez la case **[!UICONTROL Use Config Settings]**.

   - Saisissez la valeur à utiliser comme étape de prix incrémentiel pour la navigation par couches.

1. Cliquez sur **[!UICONTROL Save]** et continuez.

## Étape 5 : définition des paramètres d’optimisation du moteur de recherche

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Search Engine Optimization Settings]**.

   ![Optimisation du moteur de recherche](./assets/categories-search-engine-optimization.png){width="600" zoomable="yes"}

   Pour plus d&#39;informations sur ces options, consultez [Optimisation du moteur de recherche](categories-search-engine-optimization.md).

1. Renseignez les [métadonnées](../merchandising-promotions/meta-data.md) suivantes pour la catégorie :

   - [!UICONTROL Meta Title]
   - [!UICONTROL Meta Keywords]
   - [!UICONTROL Meta Description]

1. Cliquez sur **[!UICONTROL Save]** et continuez.

## Etape 6 : sélection des produits dans la catégorie

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Products in Category]**.

   ![Produits dans la catégorie](./assets/category-products-in-category.png){width="600" zoomable="yes"}

   Pour plus d&#39;informations sur ces options, voir [Produits dans la catégorie](categories-product-assignments.md).

1. Si nécessaire, utilisez les [filtres](../getting-started/admin-grid-controls.md) pour rechercher les produits.

   Pour afficher tous les enregistrements qui ne sont pas encore inclus dans la catégorie, définissez le sélecteur d’enregistrements dans la première colonne sur `No` et cliquez sur **[!UICONTROL Search]**.

1. Dans la première colonne, cochez la case de chaque produit à inclure dans la catégorie.

1. Cliquez sur **[!UICONTROL Save]** et continuez.

## Étape 7 : définir les autorisations de catégorie

{{ee-feature}}

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Category Permissions]**.

1. Pour une installation multisite, choisissez **[!UICONTROL Website]** où les autorisations de catégorie s’appliquent.

1. Sélectionnez **[!UICONTROL Customer Group]** où les autorisations de catégorie s’appliquent.

   ![Adobe Commerce B2B](../assets/b2b.svg) ([Adobe Commerce B2B](../b2b/introduction.md) uniquement) Si nécessaire, vous pouvez choisir un **[!UICONTROL Shared Catalog]** à la place.

1. Définissez les autorisations suivantes selon vos besoins :

   - [!UICONTROL Browsing Category]
   - [!UICONTROL Display Product Prices]
   - [!UICONTROL Add to Cart]

1. Pour ajouter une autre règle d&#39;autorisation, cliquez sur **[!UICONTROL New Permission]** et répétez le processus.

   ![Autorisations de catégorie](./assets/category-create-permissions.png){width="600" zoomable="yes"}

## Étape 8 : Attribuer des valeurs d’attribut personnalisées

>[!NOTE]
>
>Cette fonctionnalité est disponible pour **Adobe Commerce sur le cloud ou sur site** intégré à Adobe Commerce Optimizer via [[!DNL Adobe Commerce Optimizer Connector]](https://experienceleague.adobe.com/en/docs/commerce/aco-optimizer-connector/overview).

Les attributs de catégorie sont des champs qui décrivent les catégories de votre catalogue. Par exemple, une catégorie peut avoir un sous-titre ou un résumé. Les attributs disponibles lorsque vous configurez une catégorie sont déterminés par la configuration de la vue du magasin.
Pour plus d’informations sur la création et la gestion de ces attributs, voir [Attributs de catégorie](categories-attributes.md).

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Custom Attributes]**.

1. Saisissez ou sélectionnez une valeur pour chaque attribut :

   - Saisissez du texte dans un champ [!UICONTROL Text Field] ou [!UICONTROL Text Area].
   - Select `Yes` ou `No` pour un attribut [!UICONTROL Yes/No].
   - Saisissez ou sélectionnez une date pour un attribut [!UICONTROL Date].

1. Cliquez sur **[!UICONTROL Save]**.

## Étape 9 : définition des paramètres de conception

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Design]**.

1. Définissez les paramètres de conception selon vos besoins :

   - ([Adobe Commerce B2B](../b2b/introduction.md) uniquement) Pour appliquer les paramètres de conception de catégorie parent à cette catégorie, définissez **[!UICONTROL Use Parent Category Settings]** sur `Yes`.

   - Pour modifier la conception des pages de catégorie, choisissez les **[!UICONTROL Theme]** à appliquer.

   - Pour modifier la disposition des colonnes des pages de catégorie, choisissez le **[!UICONTROL Layout]** à appliquer.

   - Pour saisir un code personnalisé, saisissez un code XML valide dans la zone **[!UICONTROL Layout Update XML]**.

   - Pour utiliser la même conception pour les pages de produit, définissez **[!UICONTROL Apply Design to Products]** sur `Yes`.

   ![Paramètres de conception](./assets/category-design.png){width="600" zoomable="yes"}

1. ![Magento Open Source](../assets/open-source.svg) (Magento Open Source uniquement) Pour planifier la mise à jour de la conception pour une période spécifique, procédez comme suit :

   - Développez la section _[!UICONTROL Schedule Design Update]_.

   - Utilisez le calendrier (![icône Calendrier](../assets/icon-calendar.png)) pour choisir les dates de mise à jour planifiée **[!UICONTROL from]** et **[!UICONTROL to]**.

   ![Mise à jour de conception planifiée](./assets/category-scheduled-design-update.png){width="600" zoomable="yes"}

1. Une fois terminé, cliquez sur **[!UICONTROL Save]**.
