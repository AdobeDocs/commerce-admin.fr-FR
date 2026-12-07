---
title: Votre compte utilisateur d’administrateur
description: Découvrez votre compte d’administrateur et comment utiliser l’authentification à deux facteurs pour vous connecter à l’administrateur.
exl-id: ad576533-5914-49d1-8e73-3f59c55543a5
feature: Admin Workspace, User Account
TQID: 'https://experienceleague.adobe.com/p40Sr3TPKp2QrTiMdwzmGL04lO6f8xK8fCLcbOebV7M'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 4560f5f5-d00c-5b5d-b61b-369d85ef7a26
    internal-label: User Account
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: b01a71b7-d17a-42b2-a9ac-af4b8d9d2ef5
    internal-label: 2FA
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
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
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: eec5be4541c143c34dd75cda1903990ac4b74f8c
workflow-type: tm+mt
source-wordcount: '1270'
ht-degree: 0%
---
# Votre compte d’administrateur

>[!NOTE]
>
>Pour Adobe Commerce as a Cloud Service, connectez-vous via Adobe Experience Cloud et ouvrez une instance à partir de Commerce Cloud Manager. Consultez [Administration de Commerce dans l’expérience unifiée Adobe](admin-unified-experience.md#open-the-commerce-admin) pour obtenir des informations d’accès et [Gestion des utilisateurs](https://experienceleague.adobe.com/fr/docs/commerce/cloud-service/user-management) pour gérer les utilisateurs et les rôles d’Adobe Commerce as a Cloud Service. Le compte basé sur l’installation et les instructions de connexion locale ci-dessous ne décrivent pas le flux de connexion à Adobe Commerce as a Cloud Service.

Le compte administrateur principal a été initialement configuré lors de l’installation et peut contenir des informations initiales d’espace réservé ou des informations d’exemples de données. Le propriétaire désigné de ce compte peut personnaliser le nom d’utilisateur et le mot de passe et mettre à jour le prénom, le nom et l’adresse e-mail à tout moment. Ce compte, un _super utilisateur_ disposant par défaut de toutes les autorisations, crée généralement les comptes utilisateur d’administration nécessaires à l’entreprise.

- Voir [Créer un utilisateur](../systems/permissions-users-all.md#create-a-user) pour plus d&#39;informations sur l&#39;ajout ou la modification d&#39;utilisateurs.

- Voir [Autorisations](../systems/permissions.md) et [Rôles utilisateur](../systems/permissions-user-roles.md) pour plus d’informations sur les rôles administrateur et utilisateur.

{{ims-admin-note}}

## Connexion administrateur

L’[!DNL Commerce] _administrateur_ est protégé par plusieurs couches de mesures de sécurité pour empêcher tout accès non autorisé à vos données de magasin, de commande et de client. La première fois que vous vous connectez à l’_administrateur_, vous devez saisir votre nom d’utilisateur et votre mot de passe et configurer l’[authentification à deux facteurs](../systems/security-two-factor-authentication.md) (2FA).

Selon la configuration de votre boutique, il peut y avoir un défi [CAPTCHA](../systems/security-google-recaptcha.md) à résoudre, tel que la saisie d’une série de caractères du clavier, la résolution d’un puzzle ou le clic sur une série d’images avec un thème commun. Ces tests sont conçus pour vous identifier en tant qu’humain, plutôt qu’en tant que robot automatisé.

Pour plus de sécurité, vous pouvez déterminer à quelles parties de l’_administrateur_ chaque utilisateur a l’autorisation [d’accéder](../systems/permissions.md) et également limiter le nombre de [tentatives de connexion](../configuration-reference/advanced/admin.md). Par défaut, après six tentatives, le compte est verrouillé et l’utilisateur ou l’utilisatrice doit attendre quelques minutes avant de réessayer. [Les comptes verrouillés](../systems/permissions-users-all.md#locked-users) peuvent également être réinitialisés à partir de l’_administrateur_.

>[!NOTE]
>
>La première fois que vous vous connectez à l’_administrateur_, vous êtes invité à _Autoriser la collecte de données d’utilisation par l’administrateur_. Voir [Collecte de données d’utilisation](admin.md#usage-data-collection) pour plus d’informations.

![Connexion administrateur](./assets/admin-login.png){width="400"}

### Étape 1 : configurer l’authentification à deux facteurs

Avant de pouvoir vous connecter à _Admin_ de votre boutique, vous devez disposer d’une solution d’authentification à deux facteurs configurée et prête à l’emploi. Pour en savoir plus sur le processus d&#39;authentification utilisé par chaque solution, consultez [Utilisation de l&#39;authentification à deux facteurs](../systems/security-two-factor-authentication-use.md). Par défaut, [!DNL Commerce] prend en charge [l’authentificateur Google](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2&hl=en_US).

Demandez à votre administrateur système [!DNL Commerce] quelles solutions 2FA sont prises en charge pour le magasin. Ensuite, effectuez la configuration de votre solution 2FA préférée conformément aux instructions du fournisseur.

### Étape 2 : Se connecter à l’administrateur

1. Saisissez l’URL _Admin_ spécifiée lors de l’installation de [!DNL Commerce].

   L’URL _Admin_ par défaut ressemble à `https://www.yourdomain.com/your-custom-admin-domain`.

   >[!NOTE]
   >
   >Bien que cette documentation utilise `admin` comme URL de base dans la plupart des exemples, il est recommandé de choisir une [URL personnalisée](../stores-purchase/store-urls.md) unique et difficile à deviner pour l’_administrateur_ de votre boutique.

   Vous pouvez ajouter un signet pour la page ou enregistrer un raccourci sur votre bureau pour un accès plus facile.

1. Saisissez votre _administrateur_ **[!UICONTROL Username]** et **[!UICONTROL Password]**.

1. (Facultatif) Si un CAPTCHA est activé pour votre boutique, suivez les instructions à l’écran pour résoudre le problème.

   Pour en savoir plus, voir [CAPTCHA](../systems/security-captcha.md) et [reCAPTCHA](../systems/security-google-recaptcha.md).

1. Cliquez sur **[!UICONTROL Sign in]**.

   Si c’est la première fois que vous vous connectez à l’_administrateur_ à partir du compte, vous devriez recevoir un e-mail contenant un lien vers les instructions de configuration.

### Étape 3 : terminer la configuration 2FA

L’exemple suivant montre comment associer votre compte _Admin_ à l’authentificateur Google.

1. Lorsque le code QR apparaît, utilisez l’une des méthodes suivantes pour capturer le code et associer l’authentificateur Google à votre compte _Admin_.

   ![Configurer l’authentificateur Google](./assets/admin-login-google-auth-setup.png){width="400"}

   - Capturer le code QR à l’aide d’un téléphone intelligent

     Sur votre téléphone intelligent, lancez l’authentificateur Google. Appuyez sur le _signe plus_ (+) dans le coin supérieur droit de l’application. Ensuite, au bas de l’écran, appuyez sur **[!UICONTROL Scan Barcode]** et prenez une photo du code QR.

   - Capturer le code QR à partir du navigateur

     Si Google Authenticator est installé en tant qu’extension dans votre navigateur, cliquez sur l’icône **Authenticator** de la barre d’outils et capturez la page.

   - Saisir manuellement le code QR

     Copiez la chaîne de texte sous le code QR. Lancez l’authentificateur Google à l’aide de votre téléphone intelligent ou de votre navigateur, puis cliquez sur le signe plus (+). Choisissez ensuite **[!UICONTROL Manual Entry]**. Sous **[!UICONTROL Account]**, saisissez l’adresse e-mail associée à votre compte _Admin_ et collez la chaîne de code QR dans le champ **[!UICONTROL Key]**.

1. Pour vous connecter à _Admin_ avec l’authentification à deux facteurs, saisissez le code à six chiffres généré par l’authentificateur Google dans le champ **[!UICONTROL Authenticator code]**, puis cliquez sur **[!UICONTROL Confirm]**.

   ![Entrez le code d&#39;authentification](./assets/admin-login-2fa-google.png){width="400"}

## Réinitialiser votre mot de passe

La réutilisation des quatre derniers mots de passe attribués au compte n’est pas autorisée.

1. Saisissez le **[!UICONTROL Email Address]** associé au compte _Admin_.

   ![Mot de passe oublié](./assets/admin-sign-in-forgot-password.png){width="400"}

1. Cliquez sur **[!UICONTROL Retrieve Password]**.

   Si un compte est associé à l’adresse e-mail, un e-mail est envoyé pour réinitialiser votre mot de passe.

   >[!NOTE]
   >
   >Un mot de passe _Admin_ doit comporter au moins sept caractères (par défaut) et inclure des lettres et des chiffres. La longueur minimale du mot de passe peut être configurée dans les paramètres de sécurité d’administration. Voir [Configuration de la sécurité _Admin_](../systems/security-admin.md) pour plus d&#39;informations sur les options de mot de passe.

## Déconnectez-vous de l’administrateur

1. Dans le coin supérieur droit, cliquez sur l’icône _Compte_ (![Compte](../assets/icon-admin-user.png)).

1. Cliquez sur **[!UICONTROL Sign Out]**.

   ![Se déconnecter](./assets/admin-sign-out.png){width="700" zoomable="yes"}

La page _[!UICONTROL Sign In]_&#x200B;affiche un message indiquant que vous êtes déconnecté. Déconnectez-vous de_ Admin _chaque fois que vous laissez votre ordinateur sans surveillance.

## Modifier les informations du compte

1. Cliquez sur l’icône _Compte_ (![Icône de compte](../assets/icon-admin-user.png)).

1. Cliquez sur **[!UICONTROL Account Setting]**.

   ![Informations Sur Le Compte](./assets/admin-account-information.png){width="700" zoomable="yes"}

1. Apportez les modifications nécessaires aux informations de votre compte.

   Si vous modifiez vos identifiants de connexion, veillez à les stocker dans un emplacement sécurisé.

1. Entrez votre mot de passe de compte actuel.

1. Cliquez sur **[!UICONTROL Save Account]**.

## Autoriser plusieurs connexions d’administrateur

Admin permet d’accéder à la gestion des fonctionnalités de commandes, de clients, de produits, d’expédition et de paiements. La configuration par défaut est définie pour interdire les connexions multiples pour un compte utilisateur administrateur en tant que bonne pratique en matière de sécurité. Cependant, vous pouvez modifier ce paramètre pour permettre aux utilisateurs administrateurs d’être connectés à partir de plusieurs appareils afin de s’adapter à vos workflows d’entreprise.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. Dans le panneau de navigation de gauche, développez **[!UICONTROL Advanced]** et choisissez **[!UICONTROL Admin]**.

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Security]**.

1. Pour le **Partage de compte d&#39;administrateur**, sélectionnez `Yes`.

   ![Autoriser le partage de compte d&#39;administrateur](./assets/multiple-admin-login.png){width="700" zoomable="yes"}

1. Cliquez sur **[!UICONTROL Save Config]**.

## Définissez les noms de connexion des utilisateurs administrateurs en respectant la casse

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. Dans le panneau de navigation de gauche, développez **[!UICONTROL Advanced]** et choisissez **[!UICONTROL Admin]**.

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Security]**.

1. Définissez le champ **[!UICONTROL Login is Case Sensitive]** sur `Yes`.

1. Cliquez sur **[!UICONTROL Save Config]**.


## Conserver un accès sécurisé à l’administrateur

Pour assurer la sécurité de votre administrateur, effectuez des audits réguliers des utilisateurs et des rôles disposant d’un accès administrateur.

En outre, envisagez de [mettre à jour la configuration de l’URL de base d’administration](/help/configuration-reference/advanced/admin.md#admin-base-url) pour remplacer le point d’entrée par défaut `/admin` par un chemin d’accès personnalisé. La configuration d’un chemin personnalisé offre les avantages de sécurité suivants :

**Sécurité renforcée** : le chemin d’accès « admin » par défaut est largement connu et souvent ciblé par des acteurs malveillants qui tentent des attaques par force brute. En la modifiant à une valeur personnalisée unique, vous réduisez considérablement le risque de tentatives d’accès non autorisées.

**Vulnérabilité réduite** : les robots automatisés recherchent fréquemment des chemins d’accès courants tels que « admin » pour exploiter les vulnérabilités. Un chemin personnalisé rend plus difficile, pour ces robots, la localisation de votre page de connexion d’administrateur, réduisant ainsi la probabilité d’attaques.

**Confidentialité améliorée** : un chemin d’administration personnalisé ajoute une couche d’obscurité supplémentaire, ce qui rend plus difficile, pour les attaquant potentiels, l’identification et le ciblage de votre page de connexion d’administrateur.

**Conformité aux bonnes pratiques** : le respect des bonnes pratiques de sécurité, telles que la personnalisation du chemin d’accès de l’administrateur, démontre une approche proactive de la protection de votre site d’e-commerce et des données des clients.

>[!NOTE]
>
>Si une violation est suspectée, assurez-vous de supprimer tous les utilisateurs administrateurs inconnus, de réinitialiser tous les mots de passe administrateurs et de consulter le [plan d&#39;action de sécurité](/help/systems/security.md) pour d&#39;autres étapes.
