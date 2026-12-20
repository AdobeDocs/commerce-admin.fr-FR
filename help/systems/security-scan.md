---
title: Analyse de sécurité
description: Découvrez comment exécuter une analyse de sécurité renforcée et surveiller chacun de vos sites Adobe Commerce et Magento Open Source.
exl-id: 87d4739f-496c-4e47-89a3-70d3969c0fdb
role: Admin
feature: Security, Site Management, Reporting
TQID: 'https://experienceleague.adobe.com/htuqRHD-ZLrN42IPAdZrEzbea8UirA0xS9eMcksZNQs'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: 938d2364-5176-55ec-80f1-9415253e5e51
    internal-label: Site Management
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 99c63c81b0c8211bb765e4da970f71fc31df7713
workflow-type: tm+mt
source-wordcount: '1263'
ht-degree: 0%
---
# Analyse de sécurité

Surveillez vos sites Adobe Commerce et Magento Open Source pour détecter les risques de sécurité et les programmes malveillants, et recevez des mises à jour de sécurité et des notifications.

- Obtenez insight pour obtenir le statut de sécurité en temps réel de votre boutique.
- Recevez des suggestions basées sur les bonnes pratiques pour vous aider à résoudre les problèmes.
- Planifiez une analyse de sécurité à exécuter chaque semaine, chaque jour ou à la demande.
- Exécutez plus de 21 000 tests de sécurité pour identifier les logiciels malveillants potentiels.
- Accédez aux rapports de sécurité historiques qui suivent et surveillent la progression de vos sites.
- Accédez au rapport d’analyse qui indique les vérifications réussies et ayant échoué, avec les actions recommandées.

L’outil d’analyse de sécurité est disponible gratuitement depuis le tableau de bord de votre compte [Commerce/Magento](../getting-started/commerce-account-create.md). Pour obtenir des informations techniques, consultez [Configuration de l’outil d’analyse de sécurité](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/launch/overview#set-up-the-security-scan-tool) dans le _Guide de Commerce sur les infrastructures cloud_.

![Outil D&#39;Analyse De Sécurité](./assets/magento-security-scan.png){width="600" zoomable="yes"}

## Workflow

Pour installer et configurer l’outil d’analyse de sécurité pour votre site Adobe Commerce ou Magento Open Source, procédez comme suit :

1. [Configuration de votre site pour l&#39;analyse de sécurité](#step-1-set-up-your-site-for-security-scanning)
2. [Configuration des analyses de sécurité automatiques](#step-2-configure-automatic-security-scans)

### Étape 1 : Configurer votre site pour l&#39;analyse de sécurité

1. Connectez-vous à votre [compte Commerce/Magento](../getting-started/commerce-account-create.md) à partir de la page d’accueil de Commerce.

2. Examinez et acceptez les conditions d’utilisation de l’outil Analyse de sécurité.

   1. Dans le panneau de gauche, choisissez **[!UICONTROL Security Scan]**.
   1. Cliquez sur **[!UICONTROL Go to Security Scan]**.
   1. Lisez le **[!UICONTROL Terms and Conditions]**.
   1. Cliquez sur **[!UICONTROL Agree]** pour continuer.

3. Sur la page _[!UICONTROL Monitored Websites]_, cliquez sur **[!UICONTROL +Add Site]**.

   Si vous disposez de plusieurs sites avec des domaines différents, configurez une analyse distincte pour chaque domaine.

   ![Sites Surveillés](./assets/monitored-website.png){width="600" zoomable="yes"}

4. Vérifiez votre propriété du domaine du site en générant et en ajoutant un code de confirmation à l&#39;outil Analyse de sécurité.

   Le processus d’ajout du code de confirmation varie en fonction du type de storefront que vous utilisez. Suivez les étapes correspondant à votre type de storefront.

>[!BEGINTABS]

>[!TAB Commerce storefront]

1. Saisissez **[!UICONTROL Site URL]** et **[!UICONTROL Site Name]**.
1. Cliquez sur **[!UICONTROL Generate Confirmation Code]**.
1. Cliquez sur **Copier** pour copier votre code de confirmation dans le presse-papiers.

   ![Générer le code de confirmation](./assets/scan-site1.png){width="400" zoomable="yes"}

1. Connectez-vous à l’administrateur de votre boutique en tant qu’utilisateur disposant de droits d’administrateur complets et procédez comme suit :

   1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Content]** > _[!UICONTROL Design]_>**[!UICONTROL Configuration]**.
   1. Recherchez votre site dans la liste, puis cliquez sur **[!UICONTROL Edit]**.
   1. Développez le sélecteur d’extension ![](../assets/icon-display-expand.png) dans la section **[!UICONTROL HTML Head]**.
   1. Faites défiler jusqu’à **[!UICONTROL Scripts and Style Sheets]** et cliquez dans la zone de texte à la fin de tout code existant. Collez le code de confirmation dans la zone de texte.

      ![Scripts et feuilles de style](./assets/scan-paste-code.png){width="600" zoomable="yes"}

   1. Une fois terminé, cliquez sur **[!UICONTROL Save Configuration]**.

1. Revenez à la page _[!UICONTROL Security Scan]_&#x200B;de votre compte Commerce, puis cliquez sur **[!UICONTROL Verify Confirmation Code]**&#x200B;pour établir la propriété du domaine.

>[!TAB PWA storefront]

1. Saisissez **[!UICONTROL Site URL]** et **[!UICONTROL Site Name]**.

1. Pour **[!UICONTROL Confirmation Code]**, choisissez l’option `META Tag`, puis cliquez sur **[!UICONTROL Generate Code]**.

1. Cliquez sur **[!UICONTROL Copy]** pour copier la balise META du code de confirmation généré dans le presse-papiers.

   ![Générer le code de confirmation](./assets/scan-site2.png){width="400" zoomable="yes"}

1. Accédez au répertoire du projet de storefront PWA Studio et procédez comme suit :

   1. Dans le répertoire du projet PWA Studio, accédez à `packages > venia-concept > template.html`.
   1. Ajoutez le code de confirmation copié (la balise META générée) à l’en-tête HTML et enregistrez les modifications.

      ![Copier Le Code De Confirmation](./assets/code-pwa.png){width="600" zoomable="yes"}

   1. Revenez à l’interface de ligne de commande PWA Studio et utilisez yarn pour installer les dépendances de projet et exécuter la commande de création de projet.

      ```sh
      yarn install &&
      yarn build
      ```

   1. *Dans votre projet cloud*, créez un dossier `pwa` et copiez le contenu dans le dossier `dist` de votre projet storefront.

      ```sh
      mkdir pwa && cp -r <path to your storefront project>/dist/* pwa
      ```

   1. Utilisez l’outil d’interface de ligne de commande Git pour évaluer, valider et pousser ces modifications vers votre projet cloud.

      ```sh
      git add . &&
      git commit -m "Added storefront file bundles" &&
      git push origin
      ```

      Une fois le processus de création terminé, les modifications seront déployées sur votre storefront PWA.

1. Revenez à la page _[!UICONTROL Security Scan]_&#x200B;de votre compte Commerce, puis cliquez sur **[!UICONTROL Verify Confirmation Code]**&#x200B;pour établir la propriété du domaine.

>[!TAB AEM Storefront]

1. Saisissez **[!UICONTROL Site URL]** et **[!UICONTROL Site Name]**.

1. Pour **[!UICONTROL Confirmation Code]**, choisissez l’option `HTML Content` ou `META Tag`, puis cliquez sur **[!UICONTROL Generate Code]**.

1. Cliquez sur **[!UICONTROL Copy]** pour copier le code de confirmation généré dans le presse-papiers.

   ![Générer le code de confirmation](./assets/scan-site3.png){width="400" zoomable="yes"}

1. Accédez au répertoire du projet storefront d’AEM et procédez comme suit :

   1. Dans le répertoire du projet storefront AEM, accédez à `head.html`.
   1. Ajoutez le code de confirmation copié (le contenu HTML généré ou la balise META) au fichier `head.html` et enregistrez les modifications.

   >[!NOTE]
   >
   >La vérification de la propriété du site ne fonctionne que si la confirmation est ajoutée directement au fichier `head.html` dans le répertoire du projet du storefront d’AEM. Il ne peut pas être ajouté à l’aide d’outils de modification de pages web tels que la création de documents ou l’éditeur universel.

   ![Copier Le Code De Confirmation](./assets/code-aem.png){width="600" zoomable="yes"}

1. Utilisez l’outil de ligne de commande Git pour évaluer, valider et transmettre ces modifications au référentiel de votre projet.

   ```sh
   git add . &&
   git commit -m "Added security scan confirmation code" &&
   git push origin
   ```

   Une fois le processus de création terminé, les modifications seront déployées sur votre vitrine AEM.

1. Revenez à la page _[!UICONTROL Security Scan]_&#x200B;de votre compte Commerce, puis cliquez sur **[!UICONTROL Verify Confirmation Code]**&#x200B;pour établir la propriété du domaine.

>[!ENDTABS]

### Étape 2 : Configurer les analyses de sécurité automatiques

1. Une fois la propriété du site vérifiée, configurez les options **[!UICONTROL Set Automatic Security Scan]** pour l’un des types suivants :

   **Analyser une fois par semaine (recommandé)** :

   Sélectionnez les **[!UICONTROL Week Day]**, **[!UICONTROL Time]** et **[!UICONTROL Time Zone]** que l’analyse doit effectuer chaque semaine.

   Par défaut, l’analyse est planifiée pour commencer chaque semaine à minuit, le samedi UTC, et se poursuivre jusqu’au début du dimanche.

   ![Analyse Hebdomadaire](./assets/scan-weekly.png){width="500" zoomable="yes"}

   **Analyser quotidiennement** :

   Sélectionnez les **[!UICONTROL Time]** et **[!UICONTROL Time Zone]** que l’analyse doit effectuer chaque jour.

   Par défaut, l’analyse est planifiée pour commencer chaque jour à minuit (UTC).

   ![Analyser quotidiennement](./assets/scan-daily.png){width="500" zoomable="yes"}

1. Saisissez **[!UICONTROL Email Address]** où vous souhaitez recevoir des notifications sur les analyses terminées et les mises à jour de sécurité.

>
>
>Seul le compte qui a configuré l&#39;analyse d&#39;un site peut afficher ses rapports dans le tableau de bord [Analyse de sécurité](https://account.magento.com/scanner/websites/grid/). D’autres utilisateurs peuvent configurer leurs propres analyses pour afficher des rapports en ligne. Pour partager des rapports d’analyse par e-mail, spécifiez les destinataires dans le champ **[!UICONTROL Receive report notifications and security updates at]** lors de la configuration de l’analyse automatique.

    ![Adresse e-mail](./assets/scan-notification-email.png){width=« 400 » zoomable=« yes »}

1. Une fois terminé, cliquez sur **[!UICONTROL Submit]**.

   Une fois la propriété du domaine vérifiée, le site apparaît dans la liste Sites web surveillés de votre compte Commerce.

1. Si vous disposez de plusieurs sites web avec des domaines différents, répétez cette procédure pour configurer une analyse de sécurité pour chacun.

## Gestion des échecs d’analyse

L&#39;outil d&#39;analyse de sécurité vous permet de gérer les échecs d&#39;analyse directement depuis la vue du rapport. Vous pouvez marquer des échecs d&#39;analyse spécifiques comme étant des faux positifs et les exclure de votre score de risque.

### Avantages de la gestion des échecs d’analyse

La gestion des échecs d’analyse vous permet de conserver une vue d’ensemble plus précise de la sécurité de votre boutique en :

- Réduction des faux positifs dans vos rapports de sécurité.
- Se concentrer sur les questions de sécurité pertinentes qui nécessitent une attention particulière.
- maintenir une vue plus claire du véritable statut de sécurité de votre boutique ;
- Suppression de la nécessité de contacter l’assistance pour les faux positifs connus.
- Gagnez du temps en gérant automatiquement les échecs d’analyse que vous avez déjà étudiés.

Les scénarios courants dans lesquels vous pouvez marquer un échec d’analyse comme faux positif incluent :

- Lorsque vous avez déjà appliqué un correctif de sécurité que l&#39;outil de numérisation n&#39;a pas détecté.
- Lorsqu’un problème détecté ne s’applique pas à votre configuration de magasin spécifique.
- Lorsque vous avez mis en place une mesure de sécurité alternative qui répond à cette préoccupation.
- Lorsque l’échec de l’analyse repose sur une configuration que vous avez intentionnellement définie en fonction des besoins de votre entreprise.

### Ignorer les échecs d’analyse

Pour gérer les échecs d’analyse que vous avez identifiés comme des faux positifs, procédez comme suit :

1. Sur la page _[!UICONTROL Monitored Websites]_, cliquez sur **[!UICONTROL View Report]**&#x200B;pour le site que vous souhaitez gérer.

1. Dans la vue Rapport, recherchez l&#39;analyse qui a échoué et que vous voulez marquer comme faux positif.

1. Cliquez sur **[!UICONTROL Ignore]** pour l’échec d’analyse spécifique.

   ![Ignorer les échecs d&#39;analyse](assets/security-scan-ignore-failure.png){width="600" zoomable="yes"}

1. Cliquez sur **[!UICONTROL Apply Changes]** pour enregistrer votre sélection.

L’échec d’analyse ignoré passe à la section _[!UICONTROL Ignored Results]_&#x200B;et est exclu de votre score de risque.

### Arrêter d&#39;ignorer les échecs d&#39;analyse

Si vous devez restaurer un échec d&#39;analyse précédemment ignoré dans votre surveillance active, procédez comme suit :

1. Dans la vue Rapport, faites défiler l’écran jusqu’à la section _[!UICONTROL Ignored Results]_.

1. Cliquez sur **[!UICONTROL Stop Ignoring]** pour l’échec d’analyse que vous souhaitez restaurer.

   ![Ignorer les échecs d&#39;analyse](assets/security-scan-stop-ignoring-failure.png){width="600" zoomable="yes"}

1. Cliquez sur **[!UICONTROL Apply Changes]** pour enregistrer votre sélection.

L’échec de l’analyse revient à la section _[!UICONTROL Failed Scans]_&#x200B;et est inclus dans votre score de risque.

### Afficher les échecs d&#39;analyse ignorés

Les résultats ignorés apparaissent dans une section distincte du rapport et la note de risque est automatiquement mise à jour pour refléter uniquement les échecs d&#39;analyse actifs. Vous pouvez gérer plusieurs échecs d’analyse à la fois en sélectionnant plusieurs éléments avant d’appliquer des modifications.

![Afficher les échecs d&#39;analyse ignorés](assets/security-scan-view-ignored-failures.png){width="600" zoomable="yes"}
