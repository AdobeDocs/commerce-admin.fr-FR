---
title: PayPal Payments Pro
description: Découvrez comment configurer PayPal Payments Pro en tant que solution de paiement en ligne sur votre boutique.
exl-id: 9cc5c3a6-d471-4198-85a2-c4cf9dfd378b
feature: Payments
badgePaas: label="PaaS uniquement" type="Informative" url="https://experienceleague.adobe.com/fr/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."
TQID: 'https://experienceleague.adobe.com/MbyNmKyZsbvHP9t7GI6nxn73HQVSWKCtb8p-Zo0DaUs'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 9d3fe9829bb5a7f2a75ad3c89edd38010f816a0c
workflow-type: tm+mt
source-wordcount: '2314'
ht-degree: 0%
---
# PayPal Payments Pro

[PayPal Payments Pro](https://developer.paypal.com/docs/paypal-payments-pro/) vous offre tous les avantages d&#39;un compte marchand et d&#39;une passerelle de paiement en un seul, ainsi que la possibilité de créer votre propre expérience de paiement entièrement personnalisée. PayPal Express Checkout est automatiquement activé avec PayPal Payments Pro, ce qui vous permet de consulter plus de 110 millions d&#39;utilisateurs actifs de PayPal.

![PayPal Payments Pro affiché dans le mini panier](./assets/storefront-mini-cart-payments-pro-racer-tank.png){width="700" zoomable="yes"}

>[!IMPORTANT]
>
>**Configuration Requise Pour PSD2 :** <br/>
>À compter du 14 septembre 2019, les banques européennes pourraient refuser les paiements qui ne répondent pas aux exigences de [PSD2](../getting-started/compliance-payment-services-directive.md). Pour se conformer à PSD2, PayPal Payments Pro doit être intégré à un plug-in tiers.

>[!NOTE]
>
>Actuellement, PayPal Payments Pro est disponible aux États-Unis, au Royaume-Uni et au Canada.

## Conditions requises

- [Compte marchand PayPal](https://www.paypal.com/webapps/mpp/how-to-sell-online) (avec paiement direct activé)

## Workflow de passage en caisse

1. **Le client passe en caisse** - Le client ajoute des produits au panier et clique/appuie sur _Passer en caisse_.|
1. **Le client choisit le mode de paiement** - Lors du passage en caisse, le client choisit l&#39;option _Paiement direct PayPal_ et saisit les informations de carte de crédit.
   - Si vous payez avec PayPal Payments Pro, le client reste sur votre site pendant le processus de paiement.
   - Si vous payez avec PayPal Express Checkout, le client est redirigé vers le site PayPal pour effectuer la transaction.

À la demande du client, l&#39;administrateur du magasin peut également créer une commande auprès de l&#39;administrateur et traiter la transaction avec PayPal Payments Pro.

## Workflow de traitement des commandes

1. **Commande passée** - La commande peut être traitée soit par l&#39;administrateur de votre boutique, soit à partir de votre compte marchand PayPal.

1. **[!UICONTROL Payment Action]** - L&#39;action de paiement spécifiée dans la configuration est appliquée à la commande. Les options incluent :

   - **Autoriser** - Commerce crée une commande client avec le statut _Traitement_. Dans ce cas, le montant à autoriser est en attente d&#39;approbation.
   - **Vente** - Commerce crée une commande client et une facture.
   - **Capturer** - PayPal transfère le montant de la commande du solde client, du compte bancaire ou de la carte de crédit vers le compte marchand.

1. **Facturation** - Une facture est créée dans Commerce après l&#39;envoi par PayPal d&#39;un message de notification de paiement instantané à Commerce.

   Assurez-vous que les notifications de paiement instantané sont activées sur votre compte marchand PayPal.

   >[!NOTE]
   >
   >Si nécessaire, une commande peut être partiellement facturée pour une quantité spécifiée de produits. Pour chaque facture partielle soumise, une transaction Capture distincte avec un ID unique est disponible et une facture distincte est générée.

   Les transactions de paiement soumises à autorisation uniquement ne sont clôturées qu&#39;après la saisie du montant total de la commande.

   Une commande peut être annulée en ligne à tout moment jusqu’à ce que le montant de la commande soit entièrement facturé.

1. **Renvoie** - Si le client renvoie les produits achetés et demande un remboursement, comme pour la saisie du montant de la commande et la création de facture, vous pouvez créer un remboursement en ligne à partir de l&#39;administrateur ou de votre compte commercial PayPal.

## Configuration de votre compte PayPal

Avant de configurer PayPal Payments Pro dans Commerce, vous devez configurer votre compte marchand sur le site Web PayPal.

1. Connectez-vous à votre [compte professionnel PayPal](https://manager.paypal.com/).

1. Dans le menu Gestionnaire PayPal, choisissez **[!UICONTROL Service Settings]**.

1. Sous **[!UICONTROL Hosted Checkout Pages]**, cliquez sur **[!UICONTROL Set Up]**.

1. Sous **[!UICONTROL Choose your settings]**, définissez **[!UICONTROL Transaction Process Mode]** sur `Live`.

1. Sous **[!UICONTROL Display options on payment page]**, définissez **[!UICONTROL Cancel URL Method]** sur `POST`.

1. Sous **[!UICONTROL Billing Information]**, cochez les cases du code de sécurité de carte **[!UICONTROL CSC]** pour les champs obligatoires et modifiables.

1. Sous **[!UICONTROL Payment Confirmation]**, définissez **[!UICONTROL Return URL Method]** sur `POST`.

1. Sous **[!UICONTROL Security Options]**, configurez les éléments suivants :

   - **[!UICONTROL AVS]**: `No`
   - **[!UICONTROL CSC]**: `No`
   - **[!UICONTROL Enable Secure Token]**: `Yes`

1. Cliquez sur **[!UICONTROL Save Changes]**.

1. Dans le menu _Gestionnaire PayPal_, choisissez **[!UICONTROL Service Settings]** et sous _Pages de paiement hébergées_, choisissez **[!UICONTROL Customize]**.

1. Choisissez **[!UICONTROL Layout C]**.

   La disposition C affiche uniquement les champs de carte de crédit et de débit. Ils peuvent soit être encadrés sur votre site, soit être utilisés comme une fenêtre contextuelle autonome. La taille est fixée à 490 x 565 pixels, avec un espace supplémentaire pour les messages d’erreur. Sur certains systèmes, ce paramètre corrige un problème de redirection transparente.

1. Cliquez sur **[!UICONTROL Save and Publish]**.

1. Dans le menu Gestionnaire PayPal, choisissez **[!UICONTROL Account Administration]**. Sous **[!UICONTROL Manage Security]**, cliquez sur **[!UICONTROL Transaction Settings]**.

1. Définir **[!UICONTROL Allow reference transactions]** sur `Yes`.

1. Cliquez sur **[!UICONTROL Confirm]**.

   >[!NOTE]
   >
   >Si vous disposez de plusieurs sites Web Commerce, vous devez créer un compte PayPal Payments Pro distinct pour chacun d&#39;eux.

1. Configurer un autre utilisateur (recommandé par PayPal) :

   - Dans la deuxième ligne du menu principal, cliquez sur **[!UICONTROL Manage Users]**.

   - Pour ajouter un autre utilisateur au compte, cliquez sur **[!UICONTROL Add User]**. Le lien se trouve juste au-dessus du titre Gérer les utilisateurs .

   - Renseignez les champs obligatoires des sections suivantes du formulaire _[!UICONTROL Add User]_:

     - [!UICONTROL Admin Confirmation]
     - [!UICONTROL User Information]
     - [!UICONTROL User Login Information]
     - [!UICONTROL Assign Privilege to User]

   - Cliquez sur **[!UICONTROL Update]**.

1. Veillez à vous déconnecter de votre compte PayPal.

## Configuration de PayPal Payments Pro dans Commerce

>[!NOTE]
>
>Vous pouvez avoir deux solutions PayPal actives en même temps : [PayPal Express Checkout](paypal-express-checkout.md), plus l&#39;une des [solutions tout-en-un](paypal.md#paypal-all-in-one-payment-solutions). Si vous modifiez les solutions de paiement, celle utilisée précédemment est automatiquement désactivée.

>[!TIP]
>
>Cliquez sur **[!UICONTROL Save Config]** à tout moment pour enregistrer votre progression.

### Étape 1 : Commencer la configuration

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > **[!UICONTROL Configuration]**.

1. Dans le panneau de gauche, développez **[!UICONTROL Sales]** et choisissez **[!UICONTROL Payment Methods]**.

1. Si votre installation Commerce comporte plusieurs sites web, boutiques ou affichages, définissez **[!UICONTROL Store View]** sur la vue de la boutique dans laquelle vous souhaitez appliquer cette configuration.

1. Dans la section _[!UICONTROL Merchant Location]_, sélectionnez le **[!UICONTROL Merchant Country]**&#x200B;où se trouve votre entreprise.

   Ce paramètre détermine la sélection des solutions PayPal qui apparaissent dans la configuration.

   ![Pays commerçant](../configuration-reference/sales/assets/payment-methods-merchant-location.png){width="600" zoomable="yes"}

1. Développez **[!UICONTROL PayPal All-in-One Payment Solution]** et cliquez sur **[!UICONTROL Configure]** pour **[!UICONTROL Payments Pro]**.

   ![PayPal Payments Pro](./assets/paypal-payments-pro.png){width="600" zoomable="yes"}

### Étape 2 : remplir les paramètres PayPal requis

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Payments Pro and Express Checkout]**.

   ![Paramètres requis de PayPal Payments Pro](../configuration-reference/sales/assets/payment-methods-paypal-payments-pro-required.png){width="600" zoomable="yes"}

1. (Facultatif) Saisissez le **[!UICONTROL Email Associated with your PayPal Merchant Account]**.

   >[!IMPORTANT]
   >
   >Les adresses e-mail respectent la casse. Pour recevoir le paiement, l&#39;adresse e-mail doit correspondre à l&#39;adresse e-mail indiquée dans votre compte marchand PayPal.

   Si vous ne disposez pas d&#39;un compte PayPal, cliquez sur **[!UICONTROL Start accepting payments via PayPal]**.

1. Saisissez l&#39;une des informations d&#39;identification suivantes que vous utilisez pour vous connecter à votre compte marchand PayPal :

   - **[!UICONTROL Partner]** - Votre identifiant de partenaire PayPal.
   - **[!UICONTROL Vendor]** - Votre nom d&#39;utilisateur PayPal.
   - **[!UICONTROL User]** - ID d&#39;un autre utilisateur configuré sur votre compte PayPal.

1. Saisissez le **[!UICONTROL Password]** associé à votre compte PayPal.

1. Pour exécuter des transactions de test, définissez **[!UICONTROL Test Mode]** sur `Yes`.

   Lors du test de la configuration dans un sandbox, utilisez uniquement [les numéros de carte de crédit](https://www.paypalobjects.com/en_AU/vhelp/paypalmanager_help/credit_card_numbers.htm) recommandés par PayPal. Lorsque vous êtes prêt à passer en production, revenez à la configuration et définissez le Mode Test sur `No`.

1. Si votre système utilise un serveur proxy pour établir la connexion au système PayPal, définissez **[!UICONTROL Use Proxy]** sur `Yes` et procédez comme suit :

   - Saisissez l&#39;adresse IP de **[!UICONTROL Proxy Host]**.

   - Saisissez le numéro de port de **[!UICONTROL Proxy Port]**.

   Un proxy est utilisé lorsque le pare-feu du serveur empêche l’accès direct au serveur PayPal. Dans ce cas, un serveur tiers est utilisé pour relayer le trafic.

1. Définir **[!UICONTROL Enable this Solution]** sur `Yes`.

1. Si vous souhaitez offrir [du crédit PayPal](paypal.md#paypal-credit-and-pay-later) à vos clients, définissez **[!UICONTROL Enable PayPal Credit]** sur `Yes`.

1. Si vous souhaitez stocker en toute sécurité les informations de paiement/carte de crédit du client, afin que les clients n&#39;aient pas à saisir à nouveau les informations de paiement à chaque fois, définissez **[!UICONTROL Vault Enabled]** sur `Yes`.

### Étape 3 : Configurer le crédit PayPal publicitaire / Annoncer PayPal PayLater (facultatif)

À partir de la version 2.4.3, PayPal PayLater est pris en charge dans les déploiements qui incluent PayPal. Cette fonctionnalité permet aux acheteurs de payer une commande par versements bimensuels au lieu de payer le montant total au moment de l’achat. L&#39;expérience de crédit PayPal est obsolète.

Définissez **[!UICONTROL Enable PayPal PayLater Experience]** sur l&#39;un des éléments suivants :

- `Yes` - Pour configurer Advertiser PayPal PayLater
- `No` - Pour configurer le crédit PayPal publicitaire

#### Annoncer le crédit PayPal

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Advertise PayPal Credit]**.

   ![Annoncer un crédit PayPal](../configuration-reference/sales/assets/payment-methods-paypal-payments-advanced-advertise-paypal-credit.png){width="600" zoomable="yes"}

1. Pour obtenir les informations de votre compte, cliquez sur **[!UICONTROL Get Publisher ID from PayPal]** et suivez les instructions.

1. Saisissez votre **[!UICONTROL Publisher ID]**.

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Home Page]**.

   ![Annoncer les paramètres de la page d&#39;accueil du crédit PayPal](../configuration-reference/sales/assets/payment-methods-paypal-payments-advanced-advertise-paypal-credit-home-page.png){width="600" zoomable="yes"}

1. Pour placer une bannière sur la page, définissez **[!UICONTROL Display]** sur `Yes`.

1. Définissez **[!UICONTROL Position]** sur l&#39;un des éléments suivants :

   - `Header (center)`
   - `Sidebar (right)`

1. Définissez **[!UICONTROL Size]** sur l&#39;un des éléments suivants :

   - `190 x 100`
   - `234 x 60`
   - `300 x 50`
   - `468 x 60`
   - `728 x 90`
   - `800 x 66`

1. Développez le ![sélecteur d’extension](../assets/icon-display-expand.png) dans les sections restantes et répétez les étapes précédentes :

   - **[!UICONTROL Catalog Category Page]**
   - **[!UICONTROL Catalog Product Page]**
   - **[!UICONTROL Checkout Cart Page]**

#### Annoncer PayPal PayLater

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Advertise PayPal PayLater]**.

1. Définir **[!UICONTROL Enable PayPal PayLater]** sur `Yes`.

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Home Page]**.

   ![Annoncer les paramètres de la page d&#39;accueil du crédit PayPal](../configuration-reference/sales/assets/payment-methods-paypal-payments-advanced-advertise-paypal-paylater-home-page.png){width="600" zoomable="yes"}

1. Pour placer une bannière sur la page, définissez **[!UICONTROL Display]** sur `Yes`.

1. Définissez **[!UICONTROL Position]** sur l&#39;un des éléments suivants :

   - `Header (center)`
   - `Sidebar`

1. Définissez **[!UICONTROL Style Layout]** sur l&#39;un des éléments suivants :

   - `Text`
   - `Flex`

1. Pour [!UICONTROL Style Layout] **[!UICONTROL Text]** uniquement, définissez **[!UICONTROL Logo Type]** sur l’une des valeurs suivantes :

   - `Primary`
   - `Alternative`
   - `Inline`
   - `None`

1. Pour [!UICONTROL Style Layout] **[!UICONTROL Text]** uniquement, définissez **[!UICONTROL Logo Position]** sur l’une des valeurs suivantes :

   - `Left`
   - `Right`
   - `Top`

1. Pour [!UICONTROL Style Layout] **[!UICONTROL Text]** uniquement, définissez **[!UICONTROL Text Color]** sur l’une des valeurs suivantes :

   - `Black`
   - `White`
   - `Monochrome`
   - `Grayscale`

1. Pour [!UICONTROL Style Layout] **[!UICONTROL Text]** uniquement, définissez **[!UICONTROL Text Size]** sur l’une des valeurs suivantes :

   - `10px`
   - `11px`
   - `12px`
   - `13px`
   - `14px`
   - `15px`
   - `16px`

1. Pour [!UICONTROL Style Layout] **[!UICONTROL Flex]** uniquement, définissez **[!UICONTROL Ratio]** sur l’une des valeurs suivantes :

   - `1x1`
   - `1x4`
   - `8x1`
   - `20x1`

1. Pour [!UICONTROL Style Layout] **[!UICONTROL Flex]** uniquement, définissez **[!UICONTROL Color]** sur l’une des valeurs suivantes :

   - `Blue`
   - `Black`
   - `White`
   - `White No Border`
   - `Gray`
   - `Monochrome`
   - `Grayscale`

1. Développez le ![sélecteur d’extension](../assets/icon-display-expand.png) dans les sections restantes et répétez les étapes précédentes :

   - **[!UICONTROL Catalog Product Page]**
   - **[!UICONTROL Checkout Cart Page]**
   - **[!UICONTROL Checkout Payment Step]**
   - **[!UICONTROL Catalog Category Page]**

### Étape 4 : définition des paramètres de base

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Basic Settings - PayPal Payments Pro]**.

   ![Paramètres de base de PayPal Payment Pro](../configuration-reference/sales/assets/payment-methods-paypal-payments-pro-basic-settings.png){width="600" zoomable="yes"}

1. Pour **[!UICONTROL Title]**, saisissez un titre qui identifie PayPal Payments Pro lors du passage en caisse.

   Il est recommandé d&#39;utiliser le titre _Carte de débit ou de crédit_.

1. Si vous proposez plusieurs modes de paiement, saisissez un nombre pour **[!UICONTROL Sort Order]** afin de déterminer l&#39;ordre dans lequel PayPal Payments Pro apparaît lorsqu&#39;il est répertorié avec d&#39;autres modes de paiement lors de la commande.

   Ce nombre est relatif aux autres modes de paiement. (`0` = premier, `1` = seconde, `2` = troisième, etc.)

1. Définissez **[!UICONTROL Payment Action]** sur l&#39;un des éléments suivants :

   - `Authorization` - Approuve l&#39;achat, mais bloque les fonds. Le montant n&#39;est pas retiré tant qu&#39;il n&#39;est pas _capturé_ par le commerçant.
   - `Sale` - Le montant de l&#39;achat est autorisé et immédiatement retiré du compte client.

1. Pour **[!UICONTROL Credit Card Settings]**, sélectionnez les cartes de crédit que vous acceptez pour paiement dans votre boutique.

   Pour sélectionner plusieurs cartes, maintenez la touche Ctrl (PC) ou Commande (Mac) enfoncée et cliquez sur chacune d’elles.

   >[!NOTE]
   >
   >American Express nécessite un accord supplémentaire.

### Étape 5 : définition des paramètres avancés

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Advanced Settings]**.

   ![Paramètres avancés de PayPal Payments Pro](./assets/paypal-payments-pro-advanced-settings.png){width="600" zoomable="yes"}

1. Définissez **[!UICONTROL Payment Applicable From]** sur l&#39;un des éléments suivants :

   - `All Allowed Countries` - Les clients de l’ensemble des [pays](../getting-started/store-details.md#country-options) spécifiés dans la configuration de votre boutique peuvent utiliser ce mode de paiement.
   - `Specific Countries` - Après avoir choisi cette option, la liste _[!UICONTROL Payment from Specific Countries]_&#x200B;s’affiche. Maintenez la touche Ctrl (PC) ou Commande (Mac) enfoncée et sélectionnez chaque pays dans la liste où les clients peuvent effectuer des achats dans votre boutique.

1. Pour écrire des communications avec le système de paiement dans le fichier journal, définissez **[!UICONTROL Debug Mode]** sur `Yes`.

   >[!NOTE]
   >
   >Conformément aux normes PCI Data Security, les informations de carte de crédit ne sont pas enregistrées dans le fichier journal.

1. Pour activer la vérification de l&#39;authenticité de l&#39;hôte, définissez **[!UICONTROL Enable SSL Verification]** sur `Yes`.

1. Pour demander aux clients de saisir un code CVV, définissez **[!UICONTROL Require CVV Entry]** sur `Yes`.

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL CVV and AVS Settings]**.

1. Pour déterminer quand une transaction doit être rejetée lorsque le système de vérification des adresses identifie une discordance, spécifiez comment gérer chacun des scénarios suivants :

   - Pour rejeter une transaction en fonction d&#39;une incohérence de rue, définissez **[!UICONTROL AVS Street Does Not Match]** sur `Yes`.

   - Pour rejeter une transaction basée sur un code postal incompatible, définissez **[!UICONTROL AVS Zip Does Not Match]** sur `Yes`.

   - Pour rejeter une transaction en fonction d&#39;un identifiant de pays incompatible, définissez **[!UICONTROL International AVS Indicator Does Not Match]** sur `Yes`.

   - Pour rejeter une transaction basée sur un code CVV incompatible, définissez **[!UICONTROL International Card Security Code Does Not Match]** sur `Yes`.

   ![Paramètres requis de PayPal Payments Pro - CVV et AVS](./assets/paypal-payments-pro-cvv-avs-settings.png){width="600" zoomable="yes"}

1. Renseignez les sections suivantes, selon les besoins de votre boutique :

   - [Paramètres du rapport de règlement](#settlement-report-settings)
   - [Paramètres de l’expérience front-end](#frontend-experience-settings)

#### Paramètres du rapport de règlement

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Settlement Report Settings]**.

   ![Paramètres du rapport de règlement PayPal](../configuration-reference/sales/assets/payment-methods-paypal-payments-advanced-settlement-report-settings.png){width="600" zoomable="yes"}

1. Pour **[!UICONTROL SFTP Credentials]**, procédez comme suit :

   - Si vous vous êtes inscrit au serveur FTP sécurisé de PayPal, saisissez les informations d&#39;identification SFTP suivantes :

     - Login
     - Mot de passe

   - Pour exécuter des rapports de test avant la mise en ligne avec Payments Pro sur votre site, définissez **[!UICONTROL Sandbox Mode]** sur `Yes`.

   - Saisissez **[!UICONTROL Custom Endpoint Hostname or IP Address]**.

     Par défaut, la valeur est `reports.paypal.com`.

   - Saisissez l’**[!UICONTROL Custom Path]** emplacement d’enregistrement des rapports.

     Par défaut, la valeur est `/ppreports/outgoing`.

1. Pour générer des rapports selon un planning, renseignez les paramètres **[!UICONTROL Scheduled Fetching]** :

   - Définir **[!UICONTROL Enable Automatic Fetching]** sur `Yes`.

   - Définissez **[!UICONTROL Schedule]** sur l&#39;un des éléments suivants :

     - `Daily`
     - `Every 3 Days`
     - `Every 7 Days`
     - `Every 10 Days`
     - `Every 14 Days`
     - `Every 30 Days`
     - `Every 40 Days`

     PayPal conserve chaque rapport pendant 45 jours.

   - Définissez **[!UICONTROL Time of Day]** sur l’heure, la minute et la seconde auxquelles vous souhaitez que les rapports soient générés.

#### Paramètres de l’expérience front-end

Utilisez _[!UICONTROL Frontend Experience Settings]_&#x200B;pour choisir les logos PayPal qui apparaîtront sur votre site et personnaliser l&#39;apparence de vos pages marchandes PayPal.

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Frontend Experience Settings]**.

   ![Paramètres De L’Expérience Frontend](../configuration-reference/sales/assets/payment-methods-paypal-payments-advanced-frontend-experience-settings1.png){width="600" zoomable="yes"}

1. Select les **[!UICONTROL PayPal Product Logo]** que vous souhaitez voir apparaître dans le bloc PayPal de votre boutique.

   Les logos PayPal sont disponibles en quatre styles et deux tailles :

   - `No Logo`
   - `We Prefer PayPal (150 x 60 or 150 x 40)`
   - `Now Accepting PayPal (150 x 60 or 150 x 40)`
   - `Payments by PayPal (150 x 60 or 150 x 40)`
   - `Shop Now Using PayPal (150 x 60 or 150 x 40)`

1. Pour personnaliser l&#39;apparence de vos pages marchandes PayPal, procédez comme suit :

   - Saisissez le nom du **[!UICONTROL Page Style]** que vous souhaitez appliquer à vos pages marchandes PayPal :

     - `paypal` - Utilise le style de page PayPal.
     - `primary` - Utilise le style de page que vous avez identifié comme style _principal_ dans le profil de votre compte.
     - `your_custom_value` - Utilise un style de page de paiement personnalisé, spécifié dans le profil de votre compte.

   - Pour **[!UICONTROL Header Image URL]**, saisissez l&#39;URL de l&#39;image que vous souhaitez afficher dans le coin supérieur gauche de la page de paiement. La taille de fichier maximale est de 750 pixels de large sur 90 pixels de haut.

     >[!NOTE]
     >
     >PayPal recommande que l&#39;image réside sur un serveur sécurisé (https). Sinon, un navigateur peut vous avertir que _la page contient des éléments sécurisés et non sécurisés_.

   - Pour définir la couleur de vos pages, saisissez le code hexadécimal à six caractères, sans le symbole `#`, pour chacun des éléments suivants :

     - **[!UICONTROL Header Background Color]** - Couleur d’arrière-plan de l’en-tête de la page de paiement.
     - **[!UICONTROL Header Border Color]** - Couleur de la bordure de deux pixels autour de l’en-tête.
     - **[!UICONTROL Page Background Color]** - Couleur d’arrière-plan de la page de passage en caisse et autour de l’en-tête et du formulaire de paiement.

### Étape 6 : Définissez les paramètres de base de PayPal Express Checkout

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Basic Settings - PayPal Express Checkout]**.

   ![Paramètres De Base Du Paiement Express](../configuration-reference/sales/assets/payment-methods-paypal-payments-pro-express-checkout-basic-settings.png){width="600" zoomable="yes"}

1. Pour **[!UICONTROL Title]**, saisissez un titre qui identifie ce mode de paiement lors du passage en caisse.

   Il est recommandé de définir le titre sur _PayPal_ pour chaque affichage du magasin.

1. Si vous proposez plusieurs modes de paiement, saisissez un nombre pour **[!UICONTROL Sort Order]** afin de déterminer l&#39;ordre dans lequel PayPal Express Checkout apparaît lorsqu&#39;il est répertorié avec les autres modes de paiement.

   Ce nombre est relatif aux autres modes de paiement. (`0` = premier, `1` = seconde, `2` = troisième, etc.)

1. Définissez **[!UICONTROL Payment Action]** sur l&#39;un des éléments suivants :

   - `Authorization` - Approuve l&#39;achat et met un blocage sur les fonds. Le montant n&#39;est pas retiré tant qu&#39;il n&#39;est pas _capturé_ par le commerçant.
   - `Sale` - Le montant de l&#39;achat est autorisé et immédiatement retiré du compte du client.

1. Pour afficher le bouton _[!UICONTROL Check out with PayPal]_&#x200B;sur la page produit, définissez **[!UICONTROL Display on Product Details Page]**&#x200B;sur `Yes`.

### Étape 7 : Définissez les paramètres avancés de PayPal Express Checkout

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Advanced Settings]**.

   ![Paramètre Avancé De Paiement Express](../configuration-reference/sales/assets/payment-methods-paypal-payments-pro-express-checkout-advanced-settings.png){width="600" zoomable="yes"}

1. Définir **[!UICONTROL Display on Shopping Cart]** sur `Yes`.

1. Définissez **[!UICONTROL Payment Applicable From]** sur l&#39;un des éléments suivants :

   - `All Allowed Countries` - Les clients de l’ensemble des [pays](../getting-started/store-details.md#country-options) spécifiés dans la configuration de votre boutique peuvent utiliser ce mode de paiement.
   - `Specific Countries` - Après avoir choisi cette option, la liste _[!UICONTROL Payment from Specific Countries]_&#x200B;s’affiche. Pour sélectionner plusieurs pays, maintenez la touche Ctrl (PC) ou Commande (Mac) enfoncée et cliquez sur chaque élément.

1. Pour écrire des communications avec le système de paiement dans le fichier journal, définissez **[!UICONTROL Debug Mode]** sur `Yes`.

   >[!NOTE]
   >
   >Conformément aux normes PCI Data Security, les informations de carte de crédit ne sont pas enregistrées dans le fichier journal.

1. Pour activer la vérification de l&#39;authenticité de l&#39;hôte, définissez **[!UICONTROL Enable SSL Verification]** sur `Yes`.

1. Pour afficher un résumé complet de la commande client par ligne à partir du site PayPal, définissez **[!UICONTROL Transfer Cart Line Items]** sur `Yes`.

1. Pour permettre au client de terminer la transaction à partir du site PayPal sans retourner à votre magasin pour la révision de commande, définissez **[!UICONTROL Skip Order Review Step]** sur `Yes`.

1. Une fois terminé, cliquez sur **[!UICONTROL Save Config]**.
