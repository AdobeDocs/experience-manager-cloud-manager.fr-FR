---
title: Notes de mise à jour de la version 2026.12.0 de Cloud Manager
description: Découvrez la version 2026.12.0 de Cloud Manager dans Adobe Managed Services.
feature: Release Information
exl-id: cc1dc94b-129d-4de7-8e57-8fc5dcba7d9f
TQID: 'https://experienceleague.adobe.com/4zfTpSYuFwrJZ-oeL1SObT14v2Rd--Z1hKn5JllHAro'
product_v2:
  - id: c68cd75e-5bca-4bc3-a60e-9e183f816441
    internal-label: Experience Manager Cloud Manager
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: f8852a4adcf4193b69455834e9bcc8ffb518993a
workflow-type: tm+mt
source-wordcount: '299'
ht-degree: 11%
---

# Notes de mise à jour de Cloud Manager 2026.12.0 dans Adobe Managed Services {#release-notes}

<!-- add "hold: true" to metadata above to be able to commit/merge to Main WITHOUT Publishig -->

<!-- RELEASE WIKI  https://wiki.corp.adobe.com/display/DMSArchitecture/Cloud+Manager+2025.04.0+Release -->

Découvrez la version [!UICONTROL Cloud Manager] 2026.12.0 dans Adobe Managed Services.

Consultez également les [notes de mise à jour actuelles d’Adobe Experience Manager as a Cloud Service](https://experienceleague.adobe.com/fr/docs/experience-manager-cloud-service/content/release-notes/home).

## Dates de publication {#release-date}

La date de publication de [!UICONTROL Cloud Manager] 2026.12.0 est le jeudi 3 décembre 2026.
<!-- There are no significant new features or bug fixes in the May Cloud Manager release. -->

La prochaine version prévue est le jeudi 21 janvier 2027.

<!-- SAVE FOR FUTURE POSSIBLE USE There are no significant new features or bug fixes in the May Cloud Manager release. -->

## Nouvelles fonctionnalités {#new-features}

La version Cloud Manager de ce mois-ci ne contient aucune nouvelle fonctionnalité.


## Programmes bêta {#beta-program}

Aucune opportunité de programme bêta n’est actuellement disponible.

<!--
To get exclusive access to upcoming features before their general release, participate in Cloud Manager's beta programs.

>[!IMPORTANT]
>
>Beta releases contain issues and are provided without warranty of any kind. Adobe has no obligation to maintain, correct, update, change, modify or otherwise support (through Adobe Support Services or otherwise) the beta releases. Customers use beta releases at their own risk. Do not rely on the correct functioning or performance of beta releases, or on any accompanying documentation or materials. Features and APIs in beta are subject to change without notice. Any use of the beta releases is entirely at the customer's own risk.

The following beta program opportunity is currently available:
-->

## Correctifs {#bug-fixes}

* L’arrêt d’un déploiement en production planifié a renvoyé une erreur. L’annulation d’un déploiement en production à l’étape Planifier a échoué avec une erreur HTTP 500, car la commande Annuler a été mal interprétée en interne. L’arrêt d’un déploiement en production planifié fonctionne désormais correctement. (CMGR-82228)
* Les détails d’exécution du pipeline ne s’ouvraient pas au-delà de la première page de résultats. Ouverture des détails d’exécution d’un pipeline qui ne se trouvait pas sur la page actuelle redirigée incorrectement et dont le chargement a échoué. Le pipeline sélectionné est maintenant chargé et les détails d’exécution s’ouvrent de manière fiable, quel que soit le nombre de pipelines d’un programme. (CMGR-82574)
* Échec des notifications push Git de plus de 1 Mo par le biais du proxy Git. Une notification push Git dont le pack dépassait environ 1 Mo a échoué, car un en-tête HTTP a été transféré incorrectement en amont. Les notifications push volumineuses s’effectuent désormais correctement via le proxy Git de Cloud Manager. (CMGR-82704)
* Les erreurs de nom de jeton d’accès n’étaient pas affichées lors de la création ou du changement de nom des jetons. Lors de la création ou du changement de nom d’un jeton d’accès au référentiel, des erreurs telles qu’un nom déjà utilisé ou un nom réservé n’étaient pas affichées dans l’interface utilisateur, laissant les utilisateurs sans commentaires. Ces messages de validation s’affichent désormais correctement. (CMGR-81582)


<!-- There are no significant bug fixes in the December 2027 Cloud Manager release. -->

<!-- ## Known issues {#known-issues} -->


