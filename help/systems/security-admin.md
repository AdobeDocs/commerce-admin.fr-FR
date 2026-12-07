---
title: Configuration de la sécurité de l’administrateur
description: Découvrez comment configurer la sécurité pour l’administrateur de votre boutique.
exl-id: 931fd8ad-96b7-42e5-9c3e-4bb9ca85b1ba
role: Admin
feature: Admin Workspace, Configuration, Security
badgePaas: label="PaaS uniquement" type="Informative" url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."
TQID: 'https://experienceleague.adobe.com/UFK-C-W5E0DngIy4VncIVRzM2f6tNS5RgNqaNVk9GJc'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: e8818fe6-9c8b-4bc0-9ef8-377a10b7bc75
    internal-label: Architecture
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: b01a71b7-d17a-42b2-a9ac-af4b8d9d2ef5
    internal-label: 2FA
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: acc7571574eb9c7e96911266897350a77913488e
workflow-type: tm+mt
source-wordcount: '865'
ht-degree: 0%
---
# Configuration de la sécurité de l’administrateur

Nous vous recommandons d’adopter une approche multidimensionnelle pour protéger la sécurité de votre magasin. Vous pouvez commencer par utiliser une [URL d’administration personnalisée](../stores-purchase/store-urls.md#use-a-custom-admin-url) qui n’est pas facile à deviner, plutôt que l’évidente « Administration » ou « Serveur principal ». Par défaut, les mots de passe utilisés pour [se connecter](../getting-started/admin-signin.md) à l&#39;administrateur doivent comporter sept caractères ou plus et inclure des lettres et des chiffres. Vous pouvez configurer la longueur minimale requise pour le mot de passe afin d’améliorer la sécurité en fonction des besoins de votre entreprise. [bonne pratique](https://experienceleague.adobe.com/en/docs/commerce-operations/implementation-playbook/best-practices/launch/security-best-practices) : utilisez uniquement des mots de passe d’administration forts qui incluent une combinaison de lettres, de chiffres et de symboles. Adobe Commerce et Magento Open Source n’autorisent pas la réutilisation des quatre derniers mots de passe attribués au compte.

La configuration de sécurité d’administration vous permet d’effectuer les opérations suivantes :

- Ajout d’une clé secrète aux URL
- Exiger que les mots de passe respectent la casse
- Configurer la longueur minimale requise pour le mot de passe
- Limiter la durée des sessions Admin
- Limiter la durée de vie des mots de passe
- Limitez le nombre de tentatives de connexion avant que le compte utilisateur administrateur ne soit [verrouillé](permissions-users-all.md#locked-users).

Pour une sécurité renforcée, vous pouvez configurer la durée d’inactivité du clavier avant l’expiration de la session en cours et exiger que le nom d’utilisateur et le mot de passe soient sensibles à la casse.

Outre les paramètres de sécurité de cette section, l’[authentification à deux facteurs](security-two-factor-authentication.md) (2FA) est nécessaire pour vérifier l’identité des utilisateurs à l’aide d’un mot de passe à usage unique généré par une application ou un appareil. La première fois que vous vous connectez à l’administrateur, vous êtes invité à configurer 2FA. Pour plus de sécurité, la connexion d’administrateur peut également être configurée pour nécessiter un [CAPTCHA](security-captcha.md).

>[!NOTE]
>
>Les magasins qui ont activé l’authentification [!DNL Adobe Identity Management Services] (IMS) ont Adobe Commerce et Magento Open Source 2FA natifs désactivés. Les utilisateurs administrateurs connectés à leur instance Commerce avec leurs informations d’identification Adobe n’ont pas besoin de s’authentifier à nouveau pour de nombreuses tâches d’administration. L’authentification est gérée par Adobe IMS lorsque l’utilisateur administrateur se connecte à sa session en cours. Voir Présentation de l’intégration [[!DNL Adobe Identity Management Service] (IMS)](../getting-started/adobe-ims-integration-overview.md).

Pour obtenir des informations techniques, voir [Présentation de la sécurité](https://developer.adobe.com/commerce/php/architecture/basics/security){:target="_blank"} dans la documentation destinée aux développeurs.

![Sécurité de l’administrateur](../configuration-reference/advanced/assets/admin-security.png){width="600" zoomable="yes"}

## Configuration de la sécurité de l’administrateur

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. Dans le panneau de gauche sous _[!UICONTROL Advanced]_, choisissez **[!UICONTROL Admin]**.

1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL Security]**.

1. Pour empêcher les utilisateurs administrateurs de se connecter à partir du même compte sur différents appareils, définissez **[!UICONTROL Admin Account Sharing]** sur `No`.

1. Pour déterminer la méthode utilisée pour gérer les demandes de réinitialisation de mot de passe, définissez **[!UICONTROL Password Reset Protection Type]** sur l’une des méthodes suivantes :

   - `By IP and Email` — Le mot de passe peut être réinitialisé en ligne après réception d&#39;une réponse de la notification envoyée à l&#39;adresse e-mail associée au compte d&#39;administrateur.
   - `By IP` — Le mot de passe peut être réinitialisé en ligne sans confirmation supplémentaire.
   - `By Email` — Le mot de passe ne peut être réinitialisé qu&#39;en répondant par e-mail à la notification envoyée à l&#39;adresse e-mail associée au compte Administrateur.
   - `None` — Seul l&#39;administrateur du magasin peut réinitialiser le mot de passe.

1. Définissez les options de sécurité de connexion :

   - Pour **[!UICONTROL Recovery Link Expiration Period (hours)]**, saisissez le nombre d&#39;heures pendant lesquelles un lien de récupération de mot de passe reste valide.

   - Pour déterminer le nombre maximal de demandes de mot de passe qui peuvent être envoyées par heure, saisissez le nombre pour **[!UICONTROL Max Number of Password Reset Requests]**.

   - Pour **[!UICONTROL Min Time Between Password Reset Requests]**, saisissez le nombre minimum de minutes qui doit s&#39;écouler entre les demandes de réinitialisation de mot de passe.

   - Pour ajouter une clé secrète à l’URL d’administration par mesure de précaution contre les exploits, définissez **[!UICONTROL Add Secret Key to URLs]** sur `Yes`. Ce paramètre est activé par défaut.

   - Pour exiger que l&#39;utilisation de caractères majuscules et minuscules dans toutes les informations d&#39;identification saisies corresponde à ce qui est stocké dans le système, définissez **[!UICONTROL Login is Case Sensitive]** sur `Yes`.

   - Pour déterminer la durée d’une session d’administrateur avant qu’elle n’expire, saisissez la durée de la session en secondes pour le champ **[!UICONTROL Admin Session Lifetime (seconds)]**. La valeur doit être supérieure ou égale à 60 secondes.

   - Pour **[!UICONTROL Maximum Login Failures to Lockout Account]**, saisissez le nombre de fois qu’un utilisateur peut essayer de se connecter à l’administrateur avant que le compte ne soit verrouillé. Par défaut, six tentatives sont autorisées. Laissez le champ vide pour un nombre illimité de tentatives de connexion.

   - Pour **[!UICONTROL Lockout Time (minutes)]**, saisissez le nombre de minutes pendant lesquelles un compte d’administrateur est verrouillé lorsque le nombre maximal de tentatives est atteint.

1. Définissez les options de mot de passe :

   - Pour **[!UICONTROL Minimum Admin Password Length]**, saisissez le nombre minimum de caractères requis pour les mots de passe d&#39;administrateur. La valeur par défaut est 7 et la valeur minimale autorisée est 7.

     >[!WARNING]
     >
     >La modification de cette valeur à partir de la valeur par défaut peut introduire des problèmes de rétrocompatibilité avec les services existants. Ce paramètre affecte les modifications de mot de passe administrateur, la création d’un utilisateur administrateur à partir de l’interface d’administration et de l’interface de ligne de commande, ainsi que les opérations de réinitialisation de mot de passe de l’administrateur.

   - Pour limiter la durée de vie des mots de passe d&#39;administrateur, saisissez le nombre de jours pendant lesquels un mot de passe est valide pour **[!UICONTROL Password Lifetime (days)]**. Pour une durée de vie illimitée, laissez le champ vide.

   - Définissez **[!UICONTROL Password Change]** sur l&#39;un des éléments suivants :

     - `Forced` — Nécessite que les utilisateurs administrateurs modifient leurs mots de passe après la configuration du compte.
     - `Recommended` — Recommande aux utilisateurs administrateurs de modifier leurs mots de passe après la configuration du compte.

1. Une fois terminé, cliquez sur **[!UICONTROL Save Config]**.

## Exigences de mot de passe administrateur

Par défaut, un mot de passe administrateur doit comporter au moins sept caractères et inclure des lettres et des chiffres. Vous pouvez utiliser le paramètre **[!UICONTROL Minimum Admin Password Length]** pour configurer la longueur minimale requise pour le mot de passe afin de respecter les normes de sécurité de votre entreprise. Toutefois, l’augmentation de cette valeur peut affecter la compatibilité avec les services et intégrations existants.
