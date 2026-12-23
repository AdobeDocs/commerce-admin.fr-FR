---
title: '[!UICONTROL Customers] > [!UICONTROL Wish List]'
description: Vérifiez les paramètres de configuration sur la page [!UICONTROL Customers] > [!UICONTROL Wish List] de l’administrateur Commerce.
exl-id: 33ff428c-03e3-4698-a01e-f007b4e1688e
feature: Configuration, Customers, Storefront
TQID: 'https://experienceleague.adobe.com/Qtxe8KavYOeudVvJe1ojXj6ZStlNVeAtAUtZOkRox8E'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 6a973605e6ddafea6237509e28d0b42b699d3355
workflow-type: tm+mt
source-wordcount: '288'
ht-degree: 3%
---
# [!UICONTROL Customers] > [!UICONTROL Wish List]

{{config}}

>[!NOTE]
>
>Une liste de souhaits permet aux clients enregistrés de créer leurs propres collections de produits qu&#39;ils souhaitent acheter à l&#39;avenir. Les listes de souhaits peuvent être partagées entre les clients.

## [!UICONTROL General Options]

![Options Générales](./assets/wishlist-general-options.png)<!-- zoom -->

<!--[General Options](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| Champ | [Portée](../../getting-started/websites-stores-views.md#scope-settings) | Description |
|--- |--- |--- |
| [!UICONTROL Enabled] | Affichage de la boutique | Active le module de liste de souhaits pour votre boutique. Options : `Yes` / `No` |
| [!UICONTROL Show in Sidebar] | Affichage de la boutique | Indique la visibilité des listes de souhaits dans la barre latérale. <br/>Options : `Yes` / `No` |
| [!UICONTROL Allow Out-of-Stock Products in Wish Lists] | Site internet | ![Adobe Commerce](../../assets/adobe-logo.svg) (Adobe Commerce as a Cloud Service uniquement) Détermine si les acheteurs peuvent ajouter des produits en rupture de stock aux listes de souhaits. Ce paramètre affecte uniquement le comportement de la liste de souhaits. Cela ne modifie pas la visibilité du catalogue ni la disponibilité des produits. Options : `Yes` / `No` |
| [!UICONTROL Enable Multiple Wish Lists] | Affichage de la boutique | ![Adobe Commerce](../../assets/adobe-logo.svg) (Adobe Commerce uniquement) Lorsqu’il est défini sur `Yes`, permet aux clients de créer et de gérer plusieurs listes de souhaits. Options : `Yes` / `No` |
| [!UICONTROL Number of Multiple Wish Lists] | Affichage de la boutique | ![Adobe Commerce](../../assets/adobe-logo.svg) (Adobe Commerce uniquement) Si plusieurs listes de souhaits sont activées, détermine le nombre maximal de listes de souhaits que les clients peuvent avoir associées à leur compte. |

{style="table-layout:auto"}

## [!UICONTROL Share Options]

![Options De Partage](./assets/wishlist-share-options.png)<!-- zoom -->

<!-- [Share Options](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| Champ | [Portée](../../getting-started/websites-stores-views.md#scope-settings) | Description |
|--- |--- |--- |
| [!UICONTROL Email Sender] | Affichage de la boutique | Détermine le contact du magasin qui apparaît comme l&#39;expéditeur du message envoyé lorsqu&#39;une liste de souhaits est partagée. Contact par défaut : `General Contact` |
| [!UICONTROL Email Template] | Affichage de la boutique | Détermine le modèle d’e-mail utilisé pour le message envoyé lorsqu’une liste de souhaits est partagée. Modèle par défaut : `Share Wishlist` |
| [!UICONTROL Max Emails Allowed to be Sent] | Affichage de la boutique | Détermine le nombre maximal d&#39;e-mails pouvant être envoyés dans un lot. La définition d’une limite maximale peut contribuer à réduire la charge sur le serveur. Le nombre maximal autorisé est de 10 000. Valeur par défaut : `10` |
| [!UICONTROL Email Text Length Limit] | Affichage de la boutique | Détermine le nombre maximal de caractères pouvant être inclus dans le message. Le nombre maximal autorisé est de 10 000. Valeur par défaut : `255` |

{style="table-layout:auto"}

## [!UICONTROL My Wish List Link]

![Lien de ma liste de souhaits](./assets/wishlist-my-wishlist-link.png)<!-- zoom -->

<!--[My Wish List Link](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| Champ | [Portée](../../getting-started/websites-stores-views.md#scope-settings) | Description |
|--- |--- |--- |
| [!UICONTROL Display Wish List Summary] | Site internet | Configure l’affichage du Résumé de la liste de souhaits dans le tableau de bord du compte client. Options : `Display number of items in wish list` / `Display item quantities` |

{style="table-layout:auto"}
