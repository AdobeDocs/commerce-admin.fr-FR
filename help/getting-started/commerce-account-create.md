---
title: Création de votre compte Commerce et accès à celui-ci
description: Découvrez comment créer un compte [!DNL Commerce], vous connecter à l’aide d’un Adobe ID, lier votre ID MAGE, réinitialiser votre mot de passe et partager l’accès au compte avec des utilisateurs approuvés.
badgePaas: label="PaaS uniquement" type="Informative" url="https://experienceleague.adobe.com/fr/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."
exl-id: 45f938c8-9bd9-4bd3-ac12-cce722a61e03
feature: User Account
TQID: 'https://experienceleague.adobe.com/yLnMGRFDtzHhx0bEg5QhKJWc2cr-psvuq9RMEhbHX0s'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: 4560f5f5-d00c-5b5d-b61b-369d85ef7a26
    internal-label: User Account
subfeature_v2:
  - id: d41d3a54-9721-475c-abd6-295bebfba9e4
    internal-label: Login credentials and URLs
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
source-git-commit: 72e6f71abd46b4e89323275783659c03e9d69c49
workflow-type: tm+mt
source-wordcount: '1931'
ht-degree: 0%
---
# Créer votre compte [!DNL Commerce] et y accéder

pour les projets Adobe Commerce déployés sur les infrastructures cloud ou sur site, un compte [!DNL Commerce] est votre point d’accès central pour la gestion des services Adobe Commerce. Depuis le tableau de bord du compte, vous pouvez afficher les abonnements, gérer les clés API des services [!DNL Commerce], consulter les informations de facturation historiques et collaborer avec d’autres utilisateurs de votre entreprise.

Deux identifiants sont impliqués lorsque vous accédez à un compte [!DNL Commerce] :

- Adobe ID : nom d’utilisateur que vous utilisez pour vous connecter à votre compte [!DNL Commerce].
- Identifiant MAGE : identifiant de votre compte [!DNL Commerce] et de ses droits. Il est généré lors de la création du compte et lié à votre Adobe ID.

Cette rubrique vous aide à :

- Créez un compte [!DNL Commerce], connectez-vous et réinitialisez votre mot de passe.
- Comprendre les [scénarios Adobe ID et MAGE ID](#adobe-id-and-mage-id-scenarios) dans des situations courantes.
- Découvrez comment la propriété du compte [et les licences](#account-ownership-and-licenses) affectent vos droits d’accès et d’assistance, y compris comment trouver votre organisation [!DNL Commerce].
- Partagez l’accès à votre compte .

Pour [soumettre votre premier cas d’assistance](https://experienceleague.adobe.com/fr/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) ou gérer votre relation Adobe Commerce en dehors d’un storefront spécifique, commencez par créer votre compte [!DNL Commerce] ou y accéder.

Accédez à votre compte [!DNL Commerce] sur la page de connexion du compte [[!DNL Commerce] &#x200B;](https://account.magento.com/customer/account/login). Les informations et services disponibles dépendent de la propriété du compte, des autorisations et des droits de votre entreprise.

Par exemple, seul le [Propriétaire de la licence](#account-ownership-and-licenses) peut générer les clés d’API de services [!DNL Commerce] requises pour connecter les services [!DNL Commerce] à vos espaces de données SaaS. Par défaut, chaque projet comprend un espace de données de production et deux espaces de données de test. Les utilisateurs partagés ne peuvent pas générer de clés au nom du propriétaire de la licence. Le propriétaire de la licence peut partager des clés avec l’équipe de développement selon les besoins.

La capture d’écran suivante présente le tableau de bord du compte.

![Votre compte [!DNL Commerce]](./assets/home-acct.png){width="700"}

>[!NOTE]
>
>Le compte [!DNL Commerce] ne permet plus d&#39;accéder aux enregistrements de facturation actuels. La section [!UICONTROL Billing History] affiche uniquement les anciennes factures créées avant qu’Adobe ne déplace la facturation vers un système distinct. Pour les factures émises après décembre 2024, contactez votre responsable du succès client (CSM). Ces factures ne sont pas disponibles à partir de la page du compte [!DNL Commerce].

Le nom d&#39;utilisateur de votre compte [!DNL Commerce] est distinct de celui de votre administrateur de boutique. En règle générale, vous utilisez des informations d’identification différentes pour chacun d’eux et l’accès à chaque système est géré indépendamment. Pour utiliser votre Adobe ID afin de vous connecter également à l’administrateur du magasin, consultez [Configurer l’ [!DNL Commerce] intégration d’administrateur à Adobe ID](/help/getting-started/adobe-ims-config.md) dans le *Guide d’intégration de l’IMS pour[!DNL Commerce]*.

## Créer un compte [!DNL Commerce] {#create-a-commerce-account}

Tout le monde peut créer un compte [!DNL Commerce] gratuit. L&#39;adresse e-mail que vous utilisez ne peut être associée qu&#39;à un seul compte [!DNL Commerce].

>[!NOTE]
>
>Utilisez un Adobe ID pour créer un compte [!DNL Commerce] et y accéder.
>
>Si vous êtes un nouveau propriétaire de licence ou un titulaire de compte existant qui ne s’est pas connecté depuis août 2022, vous devez créer ou vous connecter à l’aide d’un Adobe ID en utilisant la même adresse e-mail que votre ID MAGE. Avant de pouvoir accorder un [accès partagé](#providing-shared-access-to-your-commerce-account) ou générer des clés API de services [!DNL Commerce], vous devez lier votre Adobe ID à votre ID MAGE. Voir [Connexion à votre [!DNL Commerce] compte](#sign-in-to-your-commerce-account).

1. Accédez à la page de connexion au compte [[!DNL Commerce] &#x200B;](https://account.magento.com/customer/account/login/).

1. Cliquez sur **[!UICONTROL Sign in with Adobe ID]**.

1. Si vous ne disposez pas d&#39;Adobe ID, cliquez sur **[!UICONTROL Create an account]**. Sinon, passez à la dernière étape.

   ![Créer un lien de compte](./assets/account-create-link.png){width="700"}

1. Remplissez le formulaire d’inscription.

   ![Informations sur le compte](./assets/account-create.png){width="700"}

1. Cliquez sur **[!UICONTROL Create account]**.

1. Saisissez le code de vérification envoyé à votre adresse e-mail.

   ![Saisir le code de vérification](./assets/verification-code.png){width="700"}

1. Une fois votre Adobe ID créée et vérifiée, revenez à la page de connexion du compte [[!DNL Commerce] &#x200B;](https://account.magento.com/customer/account/login).

   Un MAGE ID est généré et automatiquement lié à votre Adobe ID.

>[!NOTE]
>
>Une fois votre compte créé, Adobe vous recommande de configurer la vérification en deux étapes [&#x200B; de votre Adobe ID](https://helpx.adobe.com/fr/account/individual/sign-in-and-security/security-and-recovery/set-up-two-step-verification.html).

## Se connecter à votre compte [!DNL Commerce] {#sign-in-to-your-commerce-account}

Un Adobe ID est requis pour accéder à votre compte [!DNL Commerce]. Vous devez lier une Adobe ID à l’aide de la même adresse e-mail que votre MAGEID si vous appartenez à l’un des groupes suivants :
- **Nouveaux propriétaires de licence** : votre licence Commerce a récemment été configurée avec un MAGEID et vous ne l’avez pas encore liée à une Adobe ID.
- **Titulaires de compte hérité** : vous disposez d’un compte MAGEID plus ancien et ne vous êtes pas connecté depuis août 2022.

1. Accédez à la page de connexion au compte [[!DNL Commerce] &#x200B;](https://account.magento.com/customer/account/login/).

1. Cliquez sur **[!UICONTROL Sign in with Adobe ID]**.

   ![Se connecter avec l&#39;écran de connexion Adobe](./assets/sign-in-with-adobe.png){width="700"}

1. Saisissez votre adresse e-mail et cliquez sur **[!UICONTROL Continue]**.

1. Pour terminer la connexion, suivez les invites.

   Le tableau de bord de votre compte [!DNL Commerce] s’ouvre.

## Réinitialiser votre mot de passe

Réinitialisez le mot de passe de votre Adobe ID.

1. Accédez à la page de connexion au compte [[!DNL Commerce] &#x200B;](https://account.magento.com/customer/account/login/).

1. Cliquez sur **[!UICONTROL Sign in with Adobe ID]**.

1. Cliquez sur **[!UICONTROL Get help signing in]**.

   ![Obtenir de l&#39;aide pour se connecter](./assets/sign-in-get-help.png){width="700"}

1. Cliquez sur **[!UICONTROL Reset your password]**.

   ![Modifier votre mot de passe](./assets/change-password.png){width="700"}

1. Saisissez votre adresse e-mail.

1. Cliquez sur **[!UICONTROL Continue]**.

   Pour terminer la réinitialisation, suivez les invites.

## Scénarios Adobe ID et MAGE ID {#adobe-id-and-mage-id-scenarios}

Un compte [!DNL Commerce] classique, également appelé compte Magento, est le compte qui détient votre MAGE ID et ses droits. Vous le gérez à partir de la [[!DNL Commerce] page de connexion du compte](https://account.magento.com/customer/account/login) et vous vous connectez avec un Adobe ID lié à l’ID MAGE. Il est distinct de l’accès à votre projet cloud.

Le tableau ci-dessous indique ce qu’il faut faire avec votre Adobe ID et votre MAGE ID dans chaque situation et ce à quoi s’attendre par la suite.

| Scénario | Ce qui se passe | Que faire avec Adobe ID | Que faire pour l’ID MAGE / le compte [!DNL Commerce] | Résultat |
| --- | --- | --- | --- | --- |
| Débutant avec Adobe et [!DNL Commerce] | Pas d’Adobe ID, pas d’ID MAGE | Créez une Adobe ID lorsque vous y êtes invité lors de la connexion à la page de connexion du compte [[!DNL Commerce] &#x200B;](https://account.magento.com/customer/account/login). | Une fois l’Adobe ID créé, reconnectez-vous. | Un compte [!DNL Commerce] est créé et un ID MAGE est généré et lié à l’Adobe ID |
| Dispose d’Adobe ID, mais pas encore d’ID MAGE | Utilise uniquement d&#39;autres produits Adobe ou ne s&#39;est jamais connecté à partir de la page de connexion du compte [!DNL Commerce]. | Connectez-vous au [compte Adobe Commerce](https://account.magento.com/customer/account/login) à l’aide d’une Adobe ID. | La première connexion réussie crée le compte [!DNL Commerce] et l’ID MAGE | L’ID d’image est automatiquement créé et lié. |
| Client [!DNL Commerce] hérité avec l’ancien ID MAGE | A un ID MAGE historique mais pas d’Adobe ID | Créez un Adobe ID sur <https://account.adobe.com> en utilisant le même e-mail que l’ID MAGE existant | Connectez-vous sur la page de connexion du compte [[!DNL Commerce] &#x200B;](https://account.magento.com/customer/account/login) à l’aide de **[!UICONTROL Sign in with Adobe ID]** | L’ID d’image existant est lié au nouvel Adobe ID |
| Transfert de compte vers un nouveau propriétaire ou adresse e-mail | Le chemin d’accès approprié dépend du fait que le propriétaire actuel et le nouveau propriétaire possèdent déjà des Adobe ID et des MAGE ID | Identifiez votre type de transfert dans [Transférer un compte Adobe Commerce](commerce-account-transfer.md). Certains chemins de transfert utilisent une adresse e-mail temporaire. | Une fois les modifications apportées à l’e-mail Adobe ID, le nouveau propriétaire soumet une demande d’assistance afin que l’assistance puisse mettre à jour les enregistrements du compte. | Le nouveau propriétaire possède le compte [!DNL Commerce]. La propriété du projet cloud ne change pas. |
| Utilise uniquement la connexion au projet cloud (accounts.magento.cloud) | Peut accéder au projet cloud, mais pas au compte [!DNL Commerce] classique. | Continuer à utiliser Adobe ID pour le projet cloud | Si vous avez besoin de licences Marketplace, connectez-vous également à la [[!DNL Commerce] page de connexion au compte](https://account.magento.com/customer/account/login) avec la même Adobe ID. | Un compte [!DNL Commerce] classique et un ID MAGE sont créés et associés à Adobe ID. L’accès aux projets cloud reste distinct. Pour connecter vos connexions aux comptes.magento.cloud et Magento.com, voir [Lier les connexions aux comptes Magento.com et comptes.magento.cloud](https://experienceleague.adobe.com/fr/docs/commerce-knowledge-base/kb/faq/linking-magento-com-and-accounts-magento-cloud-account-logins). |
| Nouveau propriétaire de licence avec un MAGEID nouvellement configuré | Une nouvelle licence [!DNL Commerce] et un MAGEID ont été créés pour votre adresse e-mail, mais vous ne vous êtes pas encore connecté ou lié à Adobe ID. | Connectez-vous sur la page de connexion du compte [Commerce](https://account.magento.com) à l’aide de **[!UICONTROL Sign in with Adobe ID]**. | Saisissez l’adresse e-mail qui correspond à celle figurant sur la licence ou créez un nouvel Adobe ID à l’adresse account.adobe.com en utilisant cette même adresse e-mail. | Votre Adobe ID est lié au MAGEID nouvellement configuré, ce qui déverrouille vos droits de compte [!DNL Commerce] et vous permet d’accorder un accès partagé. |

Si vous prévoyez [!DNL Commerce] droits mais que vous ne voyez pas d’ID MAGE, connectez-vous au [[!DNL Commerce] compte](https://account.magento.com/customer/account/login) avec l’Adobe ID qui utilise l’adresse e-mail associée à ces droits. Si l’ID d’image ou les droits ne s’affichent toujours pas, contactez l’assistance ou le propriétaire du compte.

## Propriété du compte et licences {#account-ownership-and-licenses}

La propriété du compte et votre licence [!DNL Commerce] déterminent ce que vous pouvez faire avec votre compte et si les droits d’assistance sont disponibles.

Le titulaire du compte, également appelé propriétaire de la licence, gère le compte Commerce classique et les responsabilités commerciales associées à sa licence. Le propriétaire du compte peut accorder l’accès partagé.

Une organisation [!DNL Commerce] est l’entité dans l’assistance Adobe Experience League à laquelle votre compte [!DNL Commerce] et vos droits d’assistance sont associés. Select l’organisation lorsque vous envoyez ou gérez [!DNL Commerce] cas d’assistance.

- Si vous n’êtes pas le propriétaire du compte, [créez d’abord votre [!DNL Commerce] compte](#create-a-commerce-account), puis demandez au propriétaire du compte de vous accorder [l’accès partagé](#providing-shared-access-to-your-commerce-account), ce qui vous donne un accès limité au compte.
- Si le titulaire du compte ne s’est pas connecté depuis août 2022, il doit créer une Adobe ID avec la même adresse e-mail que son identifiant MAGE. Avant de pouvoir accorder l’accès partagé, ils doivent lier l’Adobe ID à l’ID MAGE. Voir [Connexion à votre [!DNL Commerce] compte](#sign-in-to-your-commerce-account).
- Si le titulaire du compte a quitté la société, n’a plus accès au compte ou si vous devez transférer le compte vers une autre adresse e-mail, utilisez le [processus de transfert de compte](commerce-account-transfer.md) pour déplacer la propriété vers un nouveau contact ou une nouvelle adresse e-mail.
- Si vous ne trouvez pas votre organisation [!DNL Commerce] lors de la soumission d’un [cas d’assistance](https://experienceleague.adobe.com/fr/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case), vérifiez les points suivants :
  - Confirmez que vous avez sélectionné la bonne organisation.
  - Vérifiez que votre compte dispose des droits d’assistance requis.
  - Si les deux sont corrects, contactez le support ou le propriétaire du compte pour examiner l’association entre votre compte et l’organisation.
- Si la licence a expiré, les droits d’assistance ne sont pas disponibles tant que la licence n’a pas été renouvelée.
- Si la licence est reréservée dans le cadre d’un nouveau contrat ou transférée à une autre organisation, le nouveau propriétaire de licence doit lier son Adobe ID à l’ID MAGE associé à la nouvelle licence et accorder à nouveau l’accès partagé. L’accès partagé depuis l’ID d’IMAGE précédent n’est pas transféré automatiquement.

  Si la nouvelle réservation a également créé une nouvelle organisation [!DNL Commerce], les utilisateurs doivent soumettre des cas d’assistance dans la nouvelle organisation, car l’organisation précédente n’accepte plus les nouveaux cas.

## Partager l&#39;accès à votre compte [!DNL Commerce] {#providing-shared-access-to-your-commerce-account}

Les propriétaires de compte peuvent accorder un accès partagé aux employés et aux fournisseurs de services de confiance pour travailler avec les fonctions d’assistance et liées au compte, y compris l’ouverture et le suivi des cas d’assistance. L&#39;accès partagé fournit un accès limité à votre compte [!DNL Commerce]. Il ne transfère pas la propriété ni n’accorde l’accès au projet de la console Cloud.

- Si vous n&#39;êtes pas le propriétaire du compte, [créez votre [!DNL Commerce] compte](#create-a-commerce-account) avant de demander au propriétaire du compte d&#39;accorder l&#39;accès partagé.

- Si le titulaire du compte a quitté la société ou n’a plus accès au compte, utilisez le [processus de transfert de compte](commerce-account-transfer.md) pour déplacer la propriété vers un nouveau contact. Le propriétaire du compte configure l&#39;accès partagé. La prise en charge ne le configure pas.

>[!NOTE]
>
>Les utilisateurs partagés ne peuvent pas accorder ni transférer l’accès partagé à d’autres utilisateurs.

Pour obtenir des instructions détaillées, voir [Partager un [!DNL Commerce] compte](/help/getting-started/commerce-account-share.md).

>[!MORELIKETHIS]
>
>- [Partager un [!DNL Commerce] compte](commerce-account-share.md)—Accorder un accès limité à des utilisateurs approuvés
>- [Transférer un compte Adobe Commerce](commerce-account-transfer.md)—Déplacer la propriété vers un nouveau contact ou une nouvelle adresse e-mail
>- [Sécuriser votre  [!DNL Commerce] compte](commerce-account-secure.md)—Activer l&#39;authentification à deux facteurs
>- [Guide de l’utilisateur de l’assistance Experience League pour Adobe Commerce](https://experienceleague.adobe.com/fr/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide) : envoi et gestion des cas d’assistance
