---
title: Codes de coupon
description: Découvrez comment utiliser des codes de coupons avec des règles de prix de panier pour appliquer une remise lorsqu’un ensemble de conditions est rempli.
exl-id: 4f2e6203-0de2-44eb-a5f7-edd7b5f714d1
feature: Merchandising, Price Rules, Shopping Cart
TQID: 'https://experienceleague.adobe.com/axmELQfcYT3VH7GBKMh-Z3xdN1v6eROpIp9FDYb6zBg'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fe1b5eaa3b540d86c6657616eaa7d16accb9116e
workflow-type: tm+mt
source-wordcount: '2736'
ht-degree: 0%
---
# Codes de coupon

Les codes coupons sont utilisés avec [règles de prix de panier](price-rules-cart.md) pour appliquer une remise lorsqu’un ensemble de conditions est rempli. Par exemple, un code coupon peut être créé pour un groupe de clients spécifique ou pour toute personne qui effectue un achat dépassant un certain montant. Pour appliquer le coupon à un achat, le client peut saisir le code de coupon dans le panier, ou éventuellement à la caisse de votre _boutique physique_. Voici quelques façons d’utiliser les coupons dans votre boutique :

- Envoyer les coupons par e-mail aux clients
- Produire des coupons imprimés
- Créer des coupons en magasin pour les utilisateurs mobiles

Les codes promotionnels peuvent être envoyés par e-mail ou inclus dans des newsletters, des catalogues et des publicités. La liste des codes de coupon peut être exportée et envoyée à un imprimeur. Vous pouvez également créer des coupons en magasin avec un code de réponse rapide que les acheteurs peuvent numériser avec leur téléphone intelligent. Le code QR peut renvoyer vers une page de votre site contenant plus d’informations sur la promotion.

Depuis Commerce 2.4.7, les acheteurs peuvent appliquer plusieurs coupons à un panier. Les commerçants peuvent également appliquer plusieurs coupons à l&#39;aide de l&#39;aide à l&#39;achat.

>[!NOTE]
>
>Les règles de prix de panier ayant la même priorité n’entraînent pas de remise combinée. Chaque règle (coupon) est appliquée séparément aux produits correspondants, un par un, en fonction de l’identifiant de règle de prix de panier dans la base de données. Pour contrôler l’ordre dans lequel les remises sont appliquées, Adobe recommande de définir une priorité différente pour chaque règle de prix de panier ajoutée.

## Configuration des codes coupon

>[!BEGINSHADEBOX]

Par défaut, Commerce prend en charge deux méthodes de création de codes de coupon :

1. Création d’un code de coupon spécifique unique
1. Génération de plusieurs _codes de coupon aléatoires_

Si vous disposez déjà d’une liste de codes de coupon que vous souhaitez importer et associer à une règle de prix de panier, vous devez envisager d’utiliser une extension du [Commerce Marketplace](https://marketplace.magento.com/).

>[!ENDSHADEBOX]

La longueur et le format des codes coupon générés automatiquement sont contrôlés par la configuration. Les caractères peuvent être définis sur tous les nombres, toutes les lettres ou une combinaison de ces éléments. Vous pouvez insérer un tiret à intervalles réguliers pour faciliter la lecture et ajouter un préfixe et un suffixe pour associer le code à une campagne ou une initiative spécifique.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. Dans le panneau de gauche, développez **[!UICONTROL Customers]** et choisissez **[!UICONTROL Promotions]**.

   ![Configuration des clients - codes de coupon spécifiques générés automatiquement](../configuration-reference/customers/assets/promotions-auto-generated-specific-coupon-codes.png){width="600" zoomable="yes"}

1. Développez la section **[!UICONTROL Auto Generated Specific Coupon Codes]**.

   ![Configuration des clients - codes de coupon spécifiques générés automatiquement](../configuration-reference/customers/assets/promotions-auto-generated-specific-coupon-codes.png){width="600" zoomable="yes"}

1. Entrez **[!UICONTROL Code Length]**, y compris le préfixe, le suffixe et les séparateurs.

1. Définissez **[!UICONTROL Code Format]** sur l’une des valeurs suivantes :

   - `Alphanumeric`
   - `Alphabetical`
   - `Numeric`

1. Pour **[!UICONTROL Code Prefix]**, saisissez la valeur que vous souhaitez afficher au début de tous les codes coupon.

1. Pour **[!UICONTROL Code Suffix]**, saisissez la valeur que vous souhaitez afficher à la fin de tous les codes coupon.

1. Pour **[!UICONTROL Dash Every X Characters]**, saisissez le nombre de caractères entre chaque tiret.

   Les codes coupon avec des tirets différents sont considérés comme des codes différents, même si les nombres sont identiques.

1. Une fois terminé, cliquez sur **[!UICONTROL Save Config]**.

## Créer des coupons

>[!NOTE]
>
>[!BADGE PaaS uniquement]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."} Avant de créer des coupons, utilisez la commande `bin/magento cron:run` pour vérifier que cron est en cours d’exécution. Voir [Exécuter cron à partir de la ligne de commande](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs#run-cron-from-the-command-line) dans le _Guide de configuration_ pour plus d&#39;informations.

### Méthode 1 : créer un coupon spécifique

1. Suivez les instructions pour créer une [règle de prix de panier](price-rules-cart.md).

1. Dans la section **[!UICONTROL Rule Information]**, définissez **[!UICONTROL Coupon]** sur `Specific Coupon`.

1. Saisissez un **[!UICONTROL Coupon Code]** à utiliser avec la promotion.

   Le format du code (numérique, alphanumérique ou alphabétique) est déterminé par la [configuration](#configure-coupon-codes).

1. Pour limiter le nombre de fois où le coupon peut être utilisé, procédez comme suit :

   - Saisissez le nombre de **[!UICONTROL Uses per Coupon]**.
   - Saisissez le nombre de **[!UICONTROL Uses per Customer]**.

   Pour une utilisation illimitée, laissez ces champs vides.

   ![Règle de prix du panier - informations sur le coupon](./assets/coupon-info.png){width="600" zoomable="yes"}

   >[!NOTE]
   >
   >Si plusieurs clients utilisent simultanément le même coupon en même temps, il est possible que la limite d’utilisation définie soit dépassée en raison du retard du traitement des coupons.

1. Pour rendre le coupon valide pour une période donnée, procédez comme suit :

   - ![Magento Open Source](../assets/open-source.svg) (Magento Open Source uniquement) a terminé les dates **De** et **À**. Pour sélectionner la date, cliquez sur l’icône **Calendrier** (![Icône de calendrier](../assets/icon-calendar.png)) en regard de chaque champ. Si vous laissez la période vide, la règle n’expire pas.

   - ![Adobe Commerce](../assets/adobe-logo.svg) (Adobe Commerce uniquement) Effectuez l’une des opérations suivantes :

     **Option 1 :** Planifier une nouvelle mise à jour

     - Cliquez sur **[!UICONTROL Schedule New Update]** dans le coin supérieur droit de la page.

       ![Planifier La Mise À Jour](./assets/coupon-schedule-new-update.png){width="600" zoomable="yes"}

     - Saisissez **[!UICONTROL Update Name]** et **[!UICONTROL Description]**.

     - Choisissez la **date de début** et la **[!UICONTROL End Date]** dans le calendrier ( ![icône de calendrier](../assets/icon-calendar.png) ). Si vous laissez la période vide, la règle n’expire pas.

     - Une fois terminé, cliquez sur **[!UICONTROL Save]**.

       ![Règle de prix du panier - modification planifiée](./assets/coupon-scheduled-change.png){width="600" zoomable="yes"}

     **Option 2:** Affecter à une mise à jour existante :

     - Select **[!UICONTROL Assign to Another Update]**.

     - Recherchez la mise à jour dans la liste, puis cliquez sur **[!UICONTROL Select]**.

1. Renseignez la règle de prix de [panier](price-rules-cart.md) selon vos besoins.

### Méthode 2 : générer un lot de coupons

La génération des coupons de remise est une opération asynchrone, qui s’exécute en arrière-plan afin que vous puissiez continuer à travailler dans l’administration sans attendre que l’opération se termine. Le système affiche un message lorsque la tâche est terminée.

1. Suivez les instructions pour créer une [règle de prix de panier](price-rules-cart.md).

1. Sous **[!UICONTROL Coupon Code]**, cochez la case **[!UICONTROL Use Auto Generation]**.

1. Pour limiter le nombre de fois où chaque client peut utiliser le coupon, saisissez le nombre de **[!UICONTROL Uses per Customer]**.

   ![Règle de prix du panier - Générer des coupons numérotés automatiquement](./assets/coupon-auto.png){width="600" zoomable="yes"}

   >[!NOTE]
   >
   >Si plusieurs clients utilisent simultanément le même coupon en même temps, il est possible que la limite d’utilisation définie soit dépassée en raison du retard du traitement des coupons.

1. Faites défiler vers le bas et développez le ![sélecteur d’extension](../assets/icon-display-expand.png) dans la section **[!UICONTROL Manage Coupon Codes]** et procédez comme suit :

   ![Règle de prix du panier - Gérer les codes coupon](./assets/manage-coupon-codes.png){width="600" zoomable="yes"}

   - Pour **[!UICONTROL Coupons Qty]**, saisissez le nombre de coupons que vous souhaitez générer.

   - Entrez **[!UICONTROL Code Length]**, sans inclure le préfixe, le suffixe ou les séparateurs.

   - Définissez **[!UICONTROL Code Format]** sur l’une des valeurs suivantes :

     - `Alphanumeric`
     - `Alphabetical`
     - `Numeric`

   - (Facultatif) Saisissez un élément **[!UICONTROL Code Prefix]** à ajouter au début du code.

   - (Facultatif) Saisissez un **[!UICONTROL Code Suffix]** à ajouter à la fin du code.

   - (Facultatif) Pour **[!UICONTROL Dash Every X Characters]**, saisissez le nombre de caractères entre chaque tiret. Par exemple, si le code comporte 12 caractères et qu’il y a un tiret tous les quatre caractères, il ressemble à `xxxx-xxxx-xxxx`. Les tirets facilitent la lecture et la saisie des codes.

1. Une fois terminé, cliquez sur **[!UICONTROL Generate]**.

   Le système affiche `Message is added to queue, wait to get your coupons soon`.

   Une fois la tâche cron terminée, la liste des codes générés s’affiche.

   | Champ | Description |
   |-------------|-------------|
   | [!UICONTROL Coupon Code] | Code de coupon unique créé et pouvant être utilisé pour la réception de conditions spéciales. |
   | [!UICONTROL Created] | Date de création du code coupon. |
   | [!UICONTROL Used] | Indique si le coupon a été utilisé. |
   | [!UICONTROL Times Used] | Indique le nombre de fois où le code coupon a été utilisé. |

   {style="table-layout:auto"}

Vous pouvez exporter des codes de coupon dans un fichier CSV ou XML Excel en sélectionnant le format de fichier et en cliquant sur **[!UICONTROL Export]**.

Pour supprimer des codes coupon, sélectionnez un ou plusieurs codes dans la liste. Select `Delete` à partir du sélecteur **[!UICONTROL Actions]**, puis cliquez sur **[!UICONTROL Submit]**.

### Méthode 3 : codes coupon personnalisés

[!BADGE SaaS uniquement]{type=Positive url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce as a Cloud Service et Adobe Commerce Optimizer (infrastructure SaaS gérée par Adobe)."}

Après avoir créé une [règle de prix de panier](price-rules-cart.md), vous pouvez ajouter manuellement des codes de coupon personnalisés à la règle.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Marketing]** > _[!UICONTROL Promotions]_>**[!UICONTROL Cart Price Rules]**&#x200B;et sélectionnez la règle à laquelle vous souhaitez ajouter des codes de coupon personnalisés.

1. Développez la section **[!UICONTROL Manage Coupon Codes]**, puis cliquez sur **[!UICONTROL Add Custom Coupon]**.

   La grille comprend une colonne **[!UICONTROL Expiration]** qui indique la date d’expiration de chaque coupon dans le fuseau horaire du magasin. Vous pouvez filtrer et trier la grille en fonction de cette colonne.

   ![codes coupon personnalisés](./assets/custom-coupon-codes.png){width="600" zoomable="yes"}

1. Dans la boîte de dialogue **[!UICONTROL Add Custom Coupon]**, saisissez le code de coupon que vous souhaitez utiliser pour la règle de prix de panier.

1. (Facultatif) Si **[!UICONTROL Use individual coupon expiration dates]** est activé pour la règle, utilisez le _Calendrier_ (![icône de calendrier](../assets/icon-calendar.png)) pour choisir un **[!UICONTROL Expiration Date]** pour le coupon. La date et l’heure se trouvent dans le fuseau horaire du magasin. Laissez le champ vide pour un coupon sans sa propre date d’expiration.

1. Cliquez sur **[!UICONTROL Save]**.

   ![ajouter des codes coupon](./assets/add-custom-coupon.png){width="600" zoomable="yes"}

1. Cliquez sur **[!UICONTROL Save]** pour mettre à jour la règle de prix de panier.

Pour supprimer des codes de coupon personnalisés, sélectionnez les codes à supprimer dans la grille, puis sélectionnez **[!UICONTROL Delete]** dans le sélecteur **[!UICONTROL Actions]**.

Pour modifier des codes de coupon personnalisés, modifier leurs dates d’expiration ou consulter les détails d’utilisation, cliquez sur **[!UICONTROL Edit]** dans la colonne **[!UICONTROL Actions]**.

<InlineAlert variant="info" slots="text"/>

Le code de coupon principal qui appartient à la règle de prix du panier ne peut pas être modifié ni supprimé.

![modifier les codes coupon](./assets/edit-coupon-code.png){width="600" zoomable="yes"}

Lorsque vous exportez des codes de coupon, le fichier inclut une colonne `Expiration (UTC)` avec la date d’expiration de chaque coupon en UTC.

#### Dates d’expiration des coupons

Par défaut, tous les codes coupon d’une règle de prix de panier expirent à la date **[!UICONTROL To]** de la règle. Pour envoyer des codes de coupon personnalisés individuels à différents moments (par exemple, un code pour une campagne par e-mail qui se termine avant un code pour les médias sociaux), activez **[!UICONTROL Use individual coupon expiration dates]** dans les [paramètres de règle](price-rules-cart-create.md#step-1-add-a-rule). Cette option est disponible pour les règles dont la valeur **[!UICONTROL Coupon]** est définie sur `Specific Coupon` et la valeur **[!UICONTROL Use Auto Generation]** est désactivée.

![Utiliser les dates d&#39;expiration des coupons individuels](./assets/price-rule-cart-coupon-settings-ee.png){width="600" zoomable="yes"}

Lorsque l’option est activée :

- Chaque code de coupon personnalisé cesse de fonctionner à sa propre date d’expiration ou à la date **[!UICONTROL To]** de la règle, selon la première échéance. Une date d’expiration postérieure à la date **[!UICONTROL To]** de la règle n’a aucun effet.
- Un code de coupon sans date d’expiration suit les dates **[!UICONTROL From]** et **[!UICONTROL To]** de la règle.
- Les dates d’expiration dans le passé ne peuvent pas être enregistrées.
- Le code coupon principal de la règle n’a pas sa propre date d’expiration.

Lorsque l’option est désactivée, les dates d’expiration des coupons sont stockées, mais pas appliquées, et tous les codes coupon suivent les dates de la règle.

#### Importer en bloc des codes de coupon personnalisés

Si vous disposez d’une liste de codes de coupon prédéfinis, vous pouvez les joindre à la règle de prix du panier à partir d’un fichier CSV au lieu d’ajouter chaque code individuellement. Le fichier CSV peut se composer d’une seule colonne avec les codes de coupon ou inclure une date d’expiration facultative pour chaque code.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Marketing]** > _[!UICONTROL Promotions]_>**[!UICONTROL Cart Price Rules]**&#x200B;et sélectionnez la règle dans laquelle vous souhaitez importer des codes de coupon personnalisés.

1. Développez la section **[!UICONTROL Manage Coupon Codes]**, puis cliquez sur **[!UICONTROL Import]**.

   >[!NOTE]
   >
   >Le bouton **[!UICONTROL Import]** est disponible sur les règles de prix de panier enregistrées avec **[!UICONTROL Coupon]** défini sur `Specific Coupon` et **[!UICONTROL Use Auto Generation]** désactivé.

1. Dans la boîte de dialogue **[!UICONTROL Import Coupons]**, cliquez sur **[!UICONTROL Choose File]** et sélectionnez le fichier CSV contenant les codes coupon à importer.

   Le fichier CSV doit répondre aux exigences suivantes :

   | Exigence | Valeur |
   |-------------|-------|
   | Nombre maximal de codes par fichier | 1,000 |
   | Taille de fichier maximale | 512 KO |
   | Longueur maximale du code | 255 caractères par code |
   | Codes en double | Non autorisé dans le même fichier |

   {style="table-layout:auto"}

   Pour définir des dates d’expiration, ajoutez une ligne d’en-tête avec une colonne `code` et une colonne `expiration_date`. Un fichier comportant plusieurs colonnes doit inclure une ligne d’en-tête. Les autres colonnes sont ignorées.

   | Colonne | Description |
   |--------|-------------|
   | `code` | Obligatoire. Code de coupon. |
   | `expiration_date` | Facultatif. Date d’expiration au format UTC, au format `YYYY-MM-DD` ou `YYYY-MM-DD HH:MM:SS`. Une date sans heure expire à la fin de ce jour (`23:59:59` UTC). Laissez la valeur vide pour un coupon sans sa propre date d’expiration. |

   {style="table-layout:auto"}

   Exemple :

   ```csv
   code,expiration_date
   NEWSLETTER10,2027-04-15
   INFLUENCER10,2027-04-30 18:00:00
   VIP10,
   ```

   >[!NOTE]
   >
   >Les dates d&#39;expiration ne sont appliquées que lorsque **[!UICONTROL Use individual coupon expiration dates]** est activé pour la règle. Lorsque l’option est désactivée, les dates sont importées, mais pas appliquées, et le résultat de l’importation affiche un avis.
   >
   >Les lignes comportant une date dans le passé ne sont pas importées et sont signalées comme non valides. Les lignes dont le format de date n’est pas valide ne sont pas importées non plus. Les codes existants sont ignorés et leurs dates d’expiration ne sont pas mises à jour.

   Une fois le fichier sélectionné, la boîte de dialogue affiche un **[!UICONTROL Preview]** qui indique le nombre de codes prêts à importer et un exemple des premiers codes du fichier.

   Boîte de dialogue ![Importer des coupons](./assets/import-custom-coupons.png){width="600" zoomable="yes"}

1. Cliquez sur **[!UICONTROL Import]**. La boîte de dialogue affiche un résumé avec le nombre de codes mis en file d’attente pour l’importation et une liste de tous les codes existants qui ont été ignorés.

   ![Importer le résultat des coupons](./assets/import-coupons-result.png){width="600" zoomable="yes"}

Pour surveiller la progression et les résultats détaillés de l’importation, cliquez sur **[!UICONTROL View progress in Bulk Actions Log]** ou accédez à **[!UICONTROL System]** > _[!UICONTROL Action Log]_>**[!UICONTROL Bulk Actions]**. Chaque importation apparaît comme une seule entrée dans **[!UICONTROL Bulk Actions]**&#x200B;et sélectionnez une entrée.

## Rapport Coupons

Le rapport _Coupons_ agrège les données de chaque coupon utilisé au cours d’une période spécifique. Comme les coupons sont appliqués à partir du panier, le rapport inclut des données de tous les coupons échangés, quel que soit le statut de la commande [1&rbrace;. &#x200B;](../stores-purchase/order-status.md)Par conséquent, le rapport peut inclure à la fois les totaux prévus et les totaux réels. Le rapport peut être filtré pour une vue de magasin, une période, un statut de commande et une règle de prix de panier spécifiques.

Dans l’exemple suivant, le code de coupon « H20 » a été utilisé par deux clients. Une des commandes est facturée, mais l&#39;autre est toujours _en attente_. Les colonnes Sous-total ventes prévisionnel, Remise vente et Total vente affichent les montants agrégés des deux commandes, mais seule la commande facturée réelle apparaît dans les colonnes Sous-total, Remise et Total. Chaque ligne du rapport représente une promotion de coupon unique.

![Rapport Coupons](./assets/reports-coupons.png){width="600" zoomable="yes"}

### Exécuter le rapport

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Reports]** > _[!UICONTROL Sales]_>**[!UICONTROL Coupons]**.

1. Si vous disposez de plusieurs vues de magasin, définissez **[!DNL Store View]** dans le coin supérieur gauche pour établir la portée du rapport.

1. Pour actualiser les [statistiques](../getting-started/sales-reports.md#refresh-statistics) des ventes pour la journée, cliquez sur le message _Dernière mise à jour_ en haut de l’espace de travail.

   Cliquez ensuite pour sélectionner la case à cocher **[!UICONTROL Coupons]** et cliquez sur **[!UICONTROL Refresh]**.

   ![Rapport Coupons - Actualisation des statistiques](./assets/reports-coupons-refresh-statistics.png){width="600" zoomable="yes"}

1. Pour filtrer les données, procédez comme suit :

   ![Rapport Coupon - filtres](./assets/reports-coupons-filters.png){width="600" zoomable="yes"}

   - Définissez **[!UICONTROL Date Used]** sur l&#39;un des éléments suivants :

     - `Order Created`
     - `Order Updated`

     Le rapport _Commande mise à jour_ est créé en temps réel et ne nécessite pas d&#39;actualisation.

   - Pour définir la période couverte par le rapport, définissez **[!UICONTROL Period]** sur l&#39;une des valeurs suivantes :

     - `Day`
     - `Month`
     - `Year`

   - Pour définir la période du rapport, saisissez les dates **De** et **À** au format M/J/AA.

   - Pour imprimer un rapport pour un [statut de commande](../stores-purchase/order-status.md) spécifique, définissez **[!UICONTROL Order Status]** sur `Specified` et choisissez le statut de la commande dans la liste.

   - Pour omettre les lignes sans données du rapport, définissez **[!UICONTROL Empty Rows]** sur `No`.

   - Pour définir l’activité de coupon incluse dans le rapport, effectuez l’une des opérations suivantes :

     - Pour inclure toutes les activités de coupon de toutes les règles de prix, définissez **[!UICONTROL Cart Price Rule]** sur `Any`.
     - Pour inclure uniquement l’activité liée à une règle de prix spécifique, définissez **[!UICONTROL Cart Price Rule]** sur `Specified` et sélectionnez la règle de prix de panier dans la liste.

1. Une fois prêt à exécuter le rapport, cliquez sur **[!UICONTROL Show Report]**.

   Le rapport s’affiche au bas de la page.

### Options de filtre

| Champ | Description |
|--- |--- |
| [!UICONTROL Date Used] | Identifie le champ de date utilisé comme base du rapport. Options : <br/>**[!UICONTROL Order Created]**: génère le rapport en fonction de la date à laquelle la commande a été passée par le client. Pour vous assurer que les données les plus récentes sont incluses, cliquez sur le lien dans le message pour actualiser les statistiques.<br/>**[!UICONTROL Order Updated]** : génère le rapport en fonction de la date de la dernière mise à jour des commandes. Ce rapport utilise des données en temps réel et ne nécessite pas d’actualisation des statistiques. |
| [!UICONTROL Period] | Détermine le type de période utilisé pour le rapport. Options : `Day` / `Month` / `Year` |
| [!UICONTROL From] | Indique la première date de la plage de données de commande incluse dans l&#39;état. |
| [!UICONTROL To] | Indique la dernière date de la plage de données de commande incluse dans l&#39;état. |
| [!UICONTROL Order Status] | Filtre le rapport par statut de commande. L&#39;état peut être généré pour toutes les commandes ou peut être limité à un statut de commande spécifique. Options : <br/>**[!UICONTROL Any]**: inclut toutes les commandes, quel que soit leur statut.<br/>**[!UICONTROL Specified]** : inclut uniquement les commandes avec le statut spécifié. Les commandes annulées ne sont pas incluses dans l&#39;état. |
| [!UICONTROL Empty Rows] | Détermine si le rapport inclut des lignes de données vides qui pourraient être récupérées. Options : `Yes` / `No` |
| [!UICONTROL Cart Price Rules] | Détermine les promotions de coupon incluses dans le rapport. Options :<br/>**[!UICONTROL Any]**: inclut des informations de commande pour toute promotion de coupon utilisée pendant la période spécifiée.<br/>**[!UICONTROL Specified]** : inclut uniquement des informations de commande pour la promotion de coupon sélectionnée pendant la période spécifiée. |

{style="table-layout:auto"}

### Colonnes du rapport

| Colonne | Description |
|--- |--- |
| [!UICONTROL Interval] | Indique la période d’utilisation des coupons à inclure dans le rapport. L’intervalle peut être un jour, un mois, une année spécifique ou une plage de dates spécifique. La date de l’intervalle est formatée comme dans les exemples suivants, en fonction de la valeur définie dans le paramètre **[!UICONTROL Period]** : <br/>`Day` : 6/21/19<br/>`Month`: 6/2019<br/>`Year`: 2019 |
| [!UICONTROL Coupon Code] | Code remise saisi par les clients dans le panier pour recevoir la remise. |
| [!UICONTROL Price Rule] | Nom de la règle de prix associée au coupon. |
| [!UICONTROL Uses] | Nombre de fois où le coupon a été utilisé pendant la période spécifiée pour le rapport. |
| [!UICONTROL Sales Subtotal] | Sous-total prévisionnel de toutes les commandes passées avec le coupon. <br/>Le sous-total des ventes représente le sous-total agrégé de toutes les commandes admissibles et inclut `Pending` commandes client qui ne sont pas encore facturées. |
| [!UICONTROL Sales Discount] | Montant de remise prévu pour toutes les commandes passées avec le coupon. <br/>La remise représente le montant de remise agrégé de toutes les commandes admissibles et inclut `Pending` commandes client qui ne sont pas encore facturées. |
| [!UICONTROL Sales Total] | Total général prévisionnel de toutes les commandes passées avec le coupon. Le total des ventes inclut tous les frais d’expédition et de manutention, moins le montant de la remise. <br/>Le total des ventes représente le montant total global agrégé de toutes les commandes admissibles et inclut `Pending` commandes client qui ne sont pas encore facturées. La valeur inclut le sous-total plus les frais d&#39;expédition et de manutention, moins la remise, plus les taxes. <br/> Calculé par : `((Subtotal + Shipping & Handling) - Discount) + Tax` |
| [!UICONTROL Subtotal] | Sous-total agrégé de toutes les commandes facturées qui ont utilisé le coupon. |
| [!UICONTROL Discount] | Remise agrégée de toutes les commandes facturées qui ont utilisé le coupon. |
| [!UICONTROL Total] | Total de commande agrégé de toutes les commandes facturées qui ont utilisé le coupon. |

{style="table-layout:auto"}
