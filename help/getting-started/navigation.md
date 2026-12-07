---
title: Navigation dans l’interface d’utilisation de Cloud Manager
description: Découvrez l’organisation de l’interface d’utilisation de Cloud Manager et comment naviguer pour gérer vos programmes et vos environnements.
exl-id: 9c1545ce-1c6d-417f-a6f4-fe53caef3433
TQID: https://experienceleague.adobe.com/qTv4G7eSJahDusX68iNXzcw64Aq8xxP6SRAtn-SB0t4
product_v2:
  - id: c68cd75e-5bca-4bc3-a60e-9e183f816441
    internal-label: Experience Manager Cloud Manager
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: cd2426f1-5719-4006-b8c2-738e5969754b
    internal-label: Environments
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 4c1dca61c567664d247782accf2a73b548eff8d4
workflow-type: tm+mt
source-wordcount: '1551'
ht-degree: 37%
---
# Navigation dans l’interface utilisateur de Cloud Manager {#navigation}

Découvrez l’organisation de l’interface d’utilisation de Cloud Manager et comment naviguer pour gérer vos programmes et vos environnements.

L’interface d’utilisation de Cloud Manager est composée principalement de deux interfaces graphiques :

* [La console Mes programmes](#my-programs-console) permet d’afficher et de gérer tous vos programmes.
* [La fenêtre Aperçu du programme](#program-overview) vous permet d&#39;afficher les détails d&#39;un programme individuel et de le gérer.

## Console Mes programmes {#my-programs-console}

Lorsque vous vous connectez à Cloud Manager à l’adresse [experience.adobe.com](https://experience.adobe.com/experiencemanager) et sélectionnez l’organisation appropriée, vous accédez à la console **Mes programmes**.

![Console Mes programmes](/help/getting-started/assets/cloud-manager-my-programs-console.png)

La console **Mes programmes** fournit un aperçu de tous les programmes auxquels vous avez accès dans l&#39;organisation sélectionnée. Il se compose de plusieurs parties.

|   | Aire | Description |
| --- | --- | --- |
| 1 | [Barres D&#39;Outils](#toolbars-my-programs-toolbars) | À utiliser pour la sélection d’organisations, les alertes et les paramètres de compte. |
| 2 | Onglet du panneau latéral gauche | Divers onglets vous permettent d&#39;activer/désactiver l&#39;affichage actuel de vos programmes, notamment les suivants :<br><ul><li>**Experience Manager** ouvre la page d’accueil de vos différentes solutions AEM</li><li>**Tous les programmes** qui affichent tous les programmes disponibles.</li><li>**Licence** ouvre le tableau de bord des licences. Le tableau de bord des licences s’applique uniquement aux *programmes AEM as a Cloud Service* (AEMaaCS), et non aux programmes Adobe Managed Services tels qu’AEM 6.5 et AEM 6.5 LTS. Pour déterminer le type de service de votre programme (AEMaaCS ou AMS), consultez la section [Cartes de programme](#program-cards) de cet article. Les onglets sont fermés par défaut et peuvent être affichés à l’aide de l’icône ![Afficher le menu, menu déroulant hamburger](https://spectrum.adobe.com/static/icons/workflow_18/Smock_ShowMenu_18_N.svg), située sur le côté gauche de l’en-tête [Cloud Manager](#cloud-manager-header).</li></ol> |
| 3 | [Mes programmes](#my-programs-section) | Répertorie tous les programmes disponibles que vous pouvez sélectionner.<br>Voir [Programmes et types de programmes](/help/getting-started/program-setup.md) pour plus d&#39;informations sur les programmes. |
| 4 | [Appels à l&#39;action et statistiques](#cta-statistics) | Donne un aperçu de votre activité récente. |
| 5 | [Liens rapides](#quick-links) | Accès rapide aux ressources associées. |


### Barres d’outils {#my-programs-toolbars}

Il existe deux barres d’outils.

#### En-tête de Cloud Manager {#cloud-manager-header}

Le premier est l’en-tête de Cloud Manager. L’en-tête est toujours visible lorsque vous utilisez Cloud Manager. Il s’agit d’un emplacement central qui permet d’accéder aux paramètres et aux informations qui s’appliquent à tous les programmes Cloud Manager.

![En-tête Experience Cloud](/help/getting-started/assets/cloud-manager-header-toolbar.png)

| Aire | Description |
| --- | --- |
| Icône Afficher le menu, hamburger | Un menu déroulant qui permet d’accéder à des onglets pour des parties spécifiques d’un programme individuel.<br>Pour déterminer le type de service de votre programme (AMS ou AEMaaCS), consultez la section [Cartes de programme](#program-cards) de ce document. |
| ![Icône rouge et blanche Adobe](/help/getting-started/assets/AdobeLogoWhiteOnRed.svg) Cloud Manager | Cliquez pour ouvrir la console **Mes programmes** de Cloud Manager, où que vous soyez dans Cloud Manager. |
| *`Name of selected organization`* | Le sélecteur d’organisation affiche l’organisation dans laquelle vous êtes actuellement connecté (dans cet exemple, *Foundation Internal*). Cliquez pour passer à une autre organisation si votre Adobe ID est associé à plusieurs organisations. |
| ![Icône de retour d&#39;informations](/help/getting-started/assets/AppComment.svg) Retour d&#39;informations | Cliquez pour fournir des commentaires à Adobe à propos de Cloud Manager. |
| Icône d’aide | Cliquez pour fournir un accès rapide aux ressources d’apprentissage et de support. |
| ![Icône en forme de cloche blanche](/help/getting-started/assets/Bell.svg) | Cliquez pour afficher le nombre de [notifications incomplètes](/help/using/notifications.md) actuellement attribuées. |
| Icône Applications | Cliquez pour passer rapidement de la page d’accueil d’AEM aux solutions AEM |
| *`Dynamic Account icon`* | Cliquez sur la photo de l&#39;utilisateur pour accéder aux **paramètres du compte** et aux **paramètres du programme**, ou pour vous déconnecter.<br>Si vous choisissez de ne pas ajouter d&#39;image utilisateur, une icône est attribuée de manière aléatoire (comme illustré dans l&#39;image de la barre d&#39;outils ci-dessus). |

<!--
1. The ![Show menu icon, hamburger](https://spectrum.adobe.com/static/icons/workflow_18/Smock_ShowMenu_18_N.svg) icon on the left side of the header is  
   * The License Dashboard only applies to AEM as a Cloud Service programs, not AMS programs.
   * To determine the type of service your program has (AMS or AEMaaCS), see the [Program Cards section](#program-cards) of this document.
1. The **Adobe Cloud Manager** button takes you back to the **My Programs** console of Cloud Manager no matter where you are in Cloud Manager.
1. Click **Feedback** to provide feedback to Adobe about Cloud Manager.
1. The organization selector displays the organization that you are currently signed into (in this example, Foundation Internal). Click to switch to another organization if your Adobe ID is associated with multiple.
1. Clicking the solutions switcher lets you quickly jump to other Experience Cloud solutions.
1. The Help icon provides quick access to learning and support resources.
1. The notifications icon is badged with the number of currently assigned incomplete [notifications](/help/using/notifications.md)
1. Select the icon representing your user to access your user settings. If you do not select a user picture, an icon is randomly assigned. 
-->

#### Barre d’outils du programme {#program-toolbar}

La barre d’outils du programme fournit des liens permettant de basculer entre les programmes Cloud Manager et les actions en fonction du contexte.

![Barre d&#39;outils du programme Cloud Manager](/help/getting-started/assets/cloud-manager-programs-toolbar.png)

|   | Aire | Description |
| --- | --- | --- |
| 1 | Mes programmes | Cliquez pour ouvrir une liste déroulante dans laquelle vous pouvez choisir d’ajouter un programme, de sélectionner d’autres programmes existants ou de revenir à la page d’accueil d’Experience Manager. |
| 2 | Icône ![Infos](/help/getting-started/assets/Info.svg) Prise en main | Cliquez pour accéder au [parcours de documentation d’intégration](https://experienceleague.adobe.com/fr/docs/experience-manager-cloud-service/content/onboarding/journey/overview) afin de vous familiariser avec Cloud Manager.<br>Le parcours d’intégration est conçu pour Cloud Manager sur Adobe Experience Manager as a Cloud Service (AEMaaCS) et non pour Cloud Manager sur Adobe Managed Services (AMS). Cependant, de nombreux concepts sont identiques. |
| 3 | *`Dynamic action button`* | Le bouton d’action propose des actions contextuelles sur lesquelles vous pouvez cliquer, telles que **Ajouter un programme** (illustré dans l’exemple ci-dessus) ou ajouter un domaine. |

### Appels à l’action et statistiques {#cta-statistics}

La section call-to-action et statistiques fournit des données agrégées pour votre organisation. Par exemple, si vous avez correctement configuré vos programmes, les statistiques de vos activités au cours des 90 derniers jours s’affichent, notamment :

* Le nombre de [déploiements](/help/using/code-deployment.md)
* Le nombre de [problèmes relatifs à la qualité du code](/help/using/code-quality-testing.md) identifiés
* Le nombre de versions

Si vous commencez la configuration de votre organisation, nous vous conseillons sur les étapes suivantes ou les ressources de documentation.

### Mes programmes {#my-programs-section}

Le contenu principal de la console Mes programmes est la section **Mes programmes** qui répertorie vos programmes sous la forme de cartes individuelles. Cliquez sur une carte pour accéder à la page **Vue d’ensemble du programme** du programme concerné pour obtenir plus d’informations sur le programme.

En fonction de vos privilèges, vous ne pouvez pas sélectionner certains programmes.

Vous pouvez utiliser les options de tri suivantes pour trouver rapidement le programme souhaité :

![Options de tri](/help/getting-started/assets/cloud-manager-my-programs-sorting.png)

* Trier par :
  * Date de création
  * Nom du programme
  * Statut
* Icône Trier par ordre décroissant / Trier par ordre croissant : permet de trier les programmes par ordre croissant ou décroissant, respectivement.
* Icône d’affichage de grille classique/Icône ou liste à puces de texte : affichez les programmes sous forme de grille ou de liste, respectivement.

#### Cartes de programme {#program-cards}

Une carte ou une ligne dans un tableau représente chaque programme, fournissant un aperçu du programme et des liens rapides pour agir.

![Vignette du programme](/help/getting-started/assets/cloud-manager-program-card.png)

* Image du programme (si configurée)
* Nom du programme (dans l’exemple ci-dessus, *WKND Magazine*)
* Type de service :
  * **Experience Manager** pour les programmes AMS
  * **Cloud Experience Manager** pour les [programmes AEM as a Cloud Service](https://experienceleague.adobe.com/fr/docs/experience-manager-cloud-service/content/implementing/home)
* Statut (dans l’exemple ci-dessus, *Prêt*)
* Solutions configurées
* Date de création

Cliquez sur icône Infos pour accéder rapidement à des informations supplémentaires sur le programme (utile dans la vue Liste).

![Fenêtre contextuelle d’informations dans Cloud Manager AMS](/help/getting-started/assets/cloud-manager-information-view.png)

Cliquer sur l’icône Plus permet d’accéder à des actions supplémentaires que vous pouvez effectuer sur le programme.

![Bouton représentant des points de suspension pour les programmes](/help/getting-started/assets/cloud-manager-program-ellipsis.png)

* Page de départ Experience Manager
* Accéder à un [environnement](/help/using/managing-environments.md) particulier du programme
* Ouvrir la [vue d’ensemble du programme](#program-overview)
* [Modifier le programme](/help/getting-started/program-setup.md)
* Afficher la surveillance

### Liens rapides {#quick-links}

La section des liens rapides permet d’accéder à des ressources connexes utiles.

## Fenêtre Vue d’ensemble du programme {#program-overview}

Si vous sélectionnez un programme dans la console [**Mes programmes**](#my-programs-console), vous accédez à la page **Vue d’ensemble du programme**.

![Vue d’ensemble du programme](/help/getting-started/assets/cloud-manager-program-overview.png)

**Présentation du programme** permet d’accéder à tous les détails d’un programme Cloud Manager. Comme **Mes programmes**, il se compose de plusieurs parties.

1. [Barres d’outils](#program-overview-toolbar) pour revenir rapidement à la console **Mes programmes** et parcourir le programme.
1. [Zone d&#39;onglets](#program-tabs) pour basculer entre les différents aspects du programme.
1. Un [appel à l’action](#cta) basé sur les dernières actions du programme.
1. [Environnements](#environments) associés au programme.
1. [Pipelines](#pipelines) associés du programme.

### Barres d’outils {#program-overview-toolbar}

Les barres d’outils de la Vue d’ensemble du programme sont similaires à celles de la [console Mes programmes](#my-programs-toolbars). Seules les différences sont indiquées ici.

#### En-tête de Cloud Manager {#cloud-manager-header-2}

L’en-tête de Cloud Manager comporte un menu déroulant ![Afficher l’icône de menu](https://spectrum.adobe.com/static/icons/workflow_18/Smock_ShowMenu_18_N.svg) qui s’ouvre automatiquement pour afficher les onglets navigables de la vue d’ensemble du programme.

Cliquez sur ![Afficher l&#39;icône de menu](https://spectrum.adobe.com/static/icons/workflow_18/Smock_ShowMenu_18_N.svg) pour masquer les onglets.

#### Barre d’outils du programme {#program-toolbar-2}

La barre d’outils du programme permet toujours de passer rapidement à d’autres programmes, mais permet également d’accéder à des actions contextuelles appropriées, telles que l’ajout et la modification du programme.

![Barre d’outils des programmes](assets/cloud-manager-program-toolbar.png)

En outre, si vous masquez les onglets à l’aide de l’icône ![Afficher le menu](https://spectrum.adobe.com/static/icons/workflow_18/Smock_ShowMenu_18_N.svg), la barre d’outils peut toujours afficher l’onglet sur lequel vous vous trouvez actuellement.

### Onglets des programmes {#program-tabs}

Chaque programme comporte de nombreuses options et des données associées. Ces données sont organisées en onglets pour simplifier la navigation dans les programmes. Les onglets permettent d&#39;accéder aux éléments suivants :

* Vue d’ensemble : vue d’ensemble du programme, telle que décrite dans le présent document.
* [Activité](/help/using/managing-pipelines.md#activity) : historique des exécutions de pipeline du programme.
* [Pipelines](/help/using/managing-pipelines.md#pipelines) : tous les pipelines configurés pour le programme.
* [Référentiels](/help/managing-code/managing-repositories.md) : tous les référentiels configurés pour le programme.
* [Rapports](/help/using/monitoring-environments.md#system-monitoring-overview) : mesures, telles que les données SLA.
* [Environnements](/help/using/managing-environments.md) : tous les environnements configurés pour le programme.
* [Jeux de contenu](/help/using/content-copy.md) : jeux de contenu créé à des fins de copie.
* [Activité de copie de contenu](/help/using/content-copy.md) : activités de copie de contenu.
* Parcours de formation : ressources de formation supplémentaires pour Cloud Manager.

Par défaut, lorsque vous ouvrez un programme, vous accédez à l’onglet **Vue d’ensemble**. L’onglet actif est mis en surbrillance. Sélectionnez un autre onglet pour afficher ses détails.

Pour masquer les onglets, utilisez ![Afficher l&#39;icône de menu](https://spectrum.adobe.com/static/icons/workflow_18/Smock_ShowMenu_18_N.svg) dans l&#39;en-tête [Cloud Manager](#cloud-manager-header-2).

### Appel à l’action {#cta}

La section Appel à l’action fournit des informations utiles en fonction du statut de votre programme. Pour un nouveau programme, les étapes suivantes sont proposées et un rappel d’une date de mise en production, [définie lors de la création du programme](/help/getting-started/program-setup.md).

Dans le cas d’un programme en direct, le statut de votre dernier déploiement s’affiche, avec des liens vers des détails supplémentaires et le démarrage d’un nouveau déploiement.

![Appel à l’action](assets/info-banner.png)

### Carte Environnements {#environments}

La carte **Environnements** vous fournit une vue d’ensemble de vos environnements, ainsi que des liens vers les actions rapides.

La carte **Environnements** répertorie seulement trois environnements. Cliquez sur **Tout afficher** pour voir tous les environnements du programme.

Voir la section [Gérer les environnements](/help/using/managing-environments.md) pour plus d’informations sur la gestion de vos environnements.

### Carte Pipelines {#pipelines}

La carte **Pipelines** fournit une vue d’ensemble de vos pipelines ainsi que des liens vers les actions rapides.

La vignette **Pipelines** répertorie seulement trois pipelines. Cliquez sur **Tout afficher** pour voir tous les pipelines du programme.

Voir la section [Gérer les pipelines](/help/using/managing-pipelines.md) pour plus d’informations sur la gestion des pipelines.

### Ressources utiles {#useful-resources}

La section **Ressources utiles** fournit des liens vers des ressources de formation supplémentaires pour Cloud Manager.
