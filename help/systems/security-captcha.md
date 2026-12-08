---
title: CAPTCHA
description: Découvrez comment configurer CAPTCHA pour l’accès administrateur et les différentes actions de storefront initiées par les clients enregistrés.
exl-id: b2867ad5-7d48-4e9f-b84e-3cf0a14ec16f
role: Admin
feature: Configuration, Security
badgePaas: label="PaaS uniquement" type="Informative" url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."
TQID: https://experienceleague.adobe.com/w7DLKLlK4MsGrK9kOw3-dsgEUqsGhszgjiZ7F9Vr0ak
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b9626700040bdf9de5aa9a987dec28a08243a9e1
workflow-type: tm+mt
source-wordcount: '992'
ht-degree: 0%
---
# CAPTCHA

Un CAPTCHA est un appareil visuel qui garantit qu’un être humain, plutôt qu’un ordinateur (ou « robot »), interagit avec le site. CAPTCHA est un acronyme pour _Test public de Turing entièrement automatisé destiné à distinguer les ordinateurs des humains_. Il peut être utilisé pour l’accès administrateur et diverses actions de storefront initiées par les clients enregistrés. Adobe Commerce et Magento Open Source prennent en charge le CAPTCHA standard décrit dans cette rubrique et le [reCAPTCHA Google](security-google-recaptcha.md).

Vous pouvez recharger le CAPTCHA autant de fois que nécessaire en cliquant sur l’icône Recharger dans le coin supérieur droit de l’image. Le CAPTCHA est entièrement configurable et peut être défini pour apparaître à chaque fois, ou uniquement après un nombre défini d’échecs de tentatives de connexion.

![Connexion avec CAPTCHA](./assets/customer-account-login-captcha.png){width="700" zoomable="yes"}

## Configuration de CAPTCHA pour l’administrateur

Pour un niveau de sécurité supplémentaire, vous pouvez ajouter un CAPTCHA à la page Connexion administrateur et mot de passe oublié . Les utilisateurs administrateurs peuvent recharger le CAPTCHA affiché en cliquant sur l’icône _Recharger_ ![icône de rechargement](./assets/CAPTCHA-icon-reload.png) dans le coin supérieur droit de l’image. Le nombre de rechargements est illimité.

![Administrateur - Se connecter avec CAPTCHA](./assets/security-captcha-admin.png){width="300"}

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. Dans le panneau de gauche, développez **[!UICONTROL Advanced]** et choisissez **[!UICONTROL Admin]**.

1. Dans le coin supérieur droit, définissez **[!UICONTROL Store View]** sur `Default`.

   Si la [portée](../getting-started/websites-stores-views.md#scope-settings) de votre installation Commerce comprend plusieurs sites web, choisissez les sites web auxquels vous souhaitez appliquer la configuration CAPTCHA.

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL CAPTCHA]**.

1. Définir **[!UICONTROL Enable CAPTCHA in Admin]** sur `Yes`. Renseignez ensuite les options restantes comme suit :

   ![Administrateur - Configuration CAPTCHA](../configuration-reference/advanced/assets/admin-captcha.png){width="600" zoomable="yes"}

   - Saisissez le nom du **[!UICONTROL Font]** à utiliser pour les symboles CAPTCHA (par défaut : `LinLibertine`).

     Pour ajouter votre propre police, le fichier de police doit résider dans le même répertoire que votre installation Commerce et doit être déclaré dans le fichier `config.xml` du module Captcha à l’emplacement `app/code/Magento/Captcha/etc`.

   - Select l’un des **[!UICONTROL Forms]** suivants où le CAPTCHA doit être utilisé. Pour choisir plusieurs formulaires, maintenez la touche Ctrl (PC) ou Commande (Mac) enfoncée.

     - `Admin Login`
     - `Admin Forgot Password`

   - Définissez **[!UICONTROL Displaying Modes]** sur l&#39;un des éléments suivants :

     - `Always` - CAPTCHA est toujours nécessaire pour se connecter à l&#39;administrateur.
     - `After number of attempts to login` — Cette option s&#39;applique uniquement au formulaire de connexion de l&#39;administrateur. Lorsque cette option est sélectionnée, le champ _[!UICONTROL Number of Unsuccessful Attempts to Login]_&#x200B;s’affiche. Saisissez le nombre de tentatives de connexion que vous souhaitez autoriser. Une valeur de 0 (zéro) est similaire à la définition du mode d&#39;affichage sur `Always`.

     Pour suivre le nombre de tentatives de connexion infructueuses, chaque tentative de connexion sous une adresse e-mail et à partir d’une adresse IP est comptabilisée. Le nombre maximal de tentatives de connexion autorisées à partir de la même adresse IP est de 1 000. Cette limitation s’applique uniquement lorsque le CAPTCHA est activé.

   - Pour **[!UICONTROL Number of Unsuccessful Attempts to Login]**, saisissez le nombre de fois où l’administrateur peut essayer de se connecter avant l’affichage du CAPTCHA. S&#39;il est défini sur zéro (`0`), le CAPTCHA est toujours requis.

   - Pour **[!UICONTROL CAPTCHA Timeout (minutes)]**, saisissez le nombre de minutes avant l&#39;expiration du CAPTCHA. Lorsque le CAPTCHA expire, l’administrateur ou l’administratrice doit recharger la page.

   - Saisissez l’élément **[!UICONTROL Number of Symbols]** à afficher dans le CAPTCHA. Vous pouvez utiliser jusqu&#39;à huit symboles (`8`). Pour un nombre variable de symboles qui change avec chaque CAPTCHA, saisissez une plage (par exemple `5-8`).

   - Pour **[!UICONTROL Symbols Used in CAPTCHA]**, saisissez les lettres (a-z et A-Z) et les chiffres (0-9) que vous souhaitez afficher de manière aléatoire dans le CAPTCHA. Les symboles difficiles à distinguer des autres symboles, tels que `i`, `l` ou `1`, ne sont pas inclus dans l’ensemble par défaut des symboles CAPTCHA.

   - Définissez **[!UICONTROL Case Sensitive]** sur `Yes` si vous souhaitez que les administrateurs saisissent les caractères en majuscules ou en minuscules exactement comme indiqué dans le CAPTCHA.

1. Une fois terminé, cliquez sur **[!UICONTROL Save Config]**.

## Configuration de CAPTCHA pour le storefront

Les clients peuvent être amenés à saisir un CAPTCHA à chaque connexion à leur compte ou après plusieurs tentatives infructueuses de connexion. En outre, de nombreux formulaires utilisés dans l’ensemble du storefront peuvent être configurés pour nécessiter une vérification par CAPTCHA.

![CAPTCHA lors du passage en caisse](./assets/storefront-checkout-payment-captcha.png){width="700" zoomable="yes"}

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. Dans le panneau de gauche, développez **[!UICONTROL Customers]** et choisissez **[!UICONTROL Customer Configuration]**.

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL CAPTCHA]**.

![Configuration du CAPTCHA du client](../configuration-reference/customers/assets/customer-configuration-captcha.png){width="600" zoomable="yes"}

1. Définir **[!UICONTROL Enable CAPTCHA on Storefront]** sur `Yes`. Renseignez ensuite les options restantes comme suit :

   - Saisissez le nom du **[!UICONTROL Font]** à utiliser pour les symboles CAPTCHA (par défaut : `LinLibertine`).

     Pour ajouter votre propre police, le fichier de police doit résider dans le même répertoire que votre installation Commerce et doit être déclaré dans le fichier `config.xml` du module CAPTCHA.

   - Select l’un des **[!UICONTROL Forms]** suivants où le CAPTCHA doit être utilisé. Pour choisir plusieurs formulaires, maintenez la touche Ctrl (PC) ou Commande (Mac) enfoncée.

     - `Applying coupon code`
     - `Checkout/Placing Order`
     - `Create user`
     - `Login`
     - `Forgot password`
     - `Contact Us`
     - `Change password`
     - `Share Wishlist Form`
     - `Payflow Pro` (voir l’article [correctif de sécurité](https://experienceleague.adobe.com/docs/commerce-knowledge-base/kb/troubleshooting/payments/paypal-payflow-pro-active-carding-activity.html) _Base de connaissances_)
     - `Send to Friend Form` ![Magento Open Source](../assets/open-source.svg) (Magento Open Source uniquement)
     - `Add Gift Card Code` ![Adobe Commerce](../assets/adobe-logo.svg) (Adobe Commerce uniquement)
     - `Create company` ![Adobe Commerce B2B](../assets/b2b.svg) (disponible avec Adobe Commerce B2B uniquement)

   - Définissez **[!UICONTROL Displaying Mode]** sur l&#39;un des éléments suivants :

     - `Always` - CAPTCHA est toujours nécessaire pour accéder aux formulaires sélectionnés.
     - `After number of attempts to login` — Saisissez le nombre de tentatives de connexion avant l&#39;affichage du CAPTCHA. Une valeur de 0 (zéro) est similaire à « Toujours ». Lorsque cette option est sélectionnée, le nombre de tentatives de connexion infructueuses s’affiche. Cette option ne s’applique pas au formulaire Mot de passe oublié qui, s’il est activé, affiche toujours le CAPTCHA.

   - Pour **[!UICONTROL Number of Unsuccessful Attempts to Login]**, saisissez le nombre de fois où un client peut se connecter sans succès avant l&#39;affichage du CAPTCHA. S&#39;il est défini sur zéro (`0`), le CAPTCHA est toujours utilisé.

   - Pour **[!UICONTROL CAPTCHA Timeout (minutes)]**, saisissez le nombre de minutes avant l&#39;expiration du CAPTCHA. Lorsque le CAPTCHA expire, le ou la client(e) doit recharger la page pour générer un nouveau CAPTCHA.

   - Saisissez l’élément **[!UICONTROL Number of Symbols]** à afficher dans le CAPTCHA. Vous pouvez utiliser jusqu&#39;à huit symboles (`8`). Pour un nombre variable de symboles qui change avec chaque CAPTCHA, saisissez une plage (par exemple `5-8`).

   - Pour **[!UICONTROL Symbols Used in CAPTCHA]**, saisissez les lettres (a-z et A-Z) et les chiffres (0-9) que vous souhaitez afficher de manière aléatoire dans le CAPTCHA. Le jeu de caractères par défaut n&#39;inclut pas de symboles similaires tels que `I` ou `1`. Pour de meilleurs résultats, utilisez des symboles que les utilisateurs peuvent identifier facilement.

   - Définissez **[!UICONTROL Case Sensitive]** sur `Yes` si vous souhaitez que les clients saisissent les caractères en majuscules ou en minuscules exactement comme indiqué dans le CAPTCHA.

1. Une fois terminé, cliquez sur **[!UICONTROL Save Config]**.
