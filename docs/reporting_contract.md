# Contrat fonctionnel de la couche de reporting

## 1. Objet

La couche de reporting prépare les informations nécessaires à la consultation, à l'analyse et à la restitution des données traitées par le moteur Python du projet.

Elle constitue l'intermédiaire entre les traitements métier et les interfaces de consultation, notamment le tableau de bord développé avec Streamlit et Plotly.

Son rôle est de rendre exploitables les résultats de validation, les décisions de sélection des soumissions, les observations retenues et les résultats consolidés, sans reproduire les règles métier déjà présentes dans le moteur.

Ce document définit le contrat fonctionnel de la couche de reporting. Les fonctionnalités décrites constituent des objectifs de développement et ne sont pas toutes disponibles dans la version actuelle du projet.

## 2. Périmètre

La première version de la couche de reporting exploitera les huit fichiers de données synthétiques actuellement définis dans le projet.

Elle permettra de préparer les informations destinées aux espaces suivants :

- Vue d'ensemble.
- Rapports et révisions.
- Qualité des données.
- Analyse des résultats.
- Sources et méthodologie.

Les analyses temporelles approfondies, les objectifs d'activité, le suivi des échéances, les désagrégations démographiques et la couverture du reporting nécessiteront des développements complémentaires.

Aucune donnée personnelle réelle d'enfant ou de bénéficiaire ne sera collectée, traitée ou publiée.

Les partenaires, les zones et les résultats utilisés dans la démonstration sont fictifs. Ils ne représentent pas des statistiques humanitaires réelles.

## 3. Responsabilités des composants

| Composant | Responsabilité |
| --- | --- |
| Sources de données | Conservation des référentiels, rapports, soumissions et observations |
| Moteur de validation | Exécution des contrôles structurels et métier |
| Moteur de sélection | Identification de la dernière soumission approuvée de chaque rapport |
| Moteur de consolidation | Regroupement des observations retenues |
| Couche de reporting | Préparation des résultats, indicateurs, diagnostics et informations de suivi |
| Interface de consultation | Présentation des informations, filtres, tableaux et graphiques |

La couche de reporting doit réutiliser les fonctions du moteur Python.

Elle ne doit pas mettre en place une seconde implémentation indépendante des règles de validation, de sélection ou de consolidation.

Les règles du modèle de données sont décrites dans le [dictionnaire de données](data_dictionary.md).

Les contrôles de validation et leurs limites sont décrits dans la [politique de validation](validation_policy.md).

## 4. Sources de données

Les fichiers transactionnels utilisés sont :

- `data/raw/reports.csv`
- `data/raw/submissions.csv`
- `data/raw/observations.csv`

Les référentiels utilisés sont :

- `data/reference/partners.csv`
- `data/reference/areas.csv`
- `data/reference/activities.csv`
- `data/reference/indicators.csv`
- `data/reference/activity_indicators.csv`

La couche de reporting doit préserver les fichiers sources.

Elle ne doit ni corriger silencieusement les données, ni remplacer une valeur manquante par zéro, ni modifier le statut d'une soumission.

Les scénarios mis à disposition de l'application seront des jeux de données synthétiques contrôlés.

La première version ne permettra pas le téléversement public de fichiers arbitraires.

## 5. Cohérence du jeu de données analysé

La validation, la sélection, la consolidation et le calcul des indicateurs doivent porter sur un même ensemble stable de données.

La version actuelle du moteur relit certains fichiers après leur validation. Une modification de ces fichiers entre les opérations pourrait entraîner un traitement incohérent.

Pour limiter ce risque, la couche de reporting travaillera sur un instantané contrôlé des fichiers du scénario sélectionné.

Les fichiers utilisés devront rester stables pendant les traitements. Les résultats précédemment calculés ne devront pas être associés à un nouvel ensemble de données.

Si une modification est détectée pendant la préparation de l'instantané, le traitement devra être interrompu.

La préparation d'un instantané ne constitue pas à elle seule une transaction atomique entre plusieurs fichiers. La première version reposera sur des scénarios contrôlés, sans modification concurrente volontaire des données.

## 6. États du traitement

La couche de reporting distinguera les états suivants :

| État | Signification |
| --- | --- |
| `UNAVAILABLE` | Le traitement ne peut pas être effectué en raison d'une source ou d'une ressource indisponible, ou d'un échec technique |
| `INVALID` | Au moins un contrôle de validation a échoué ou la validation est incomplète |
| `VALID_NO_RESULTS` | Les contrôles ont réussi, mais aucune ligne consolidée n'a été produite |
| `VALID_WITH_RESULTS` | Les contrôles ont réussi et des lignes consolidées sont disponibles |

Un jeu de données valide ne constitue pas nécessairement un ensemble de données complet au regard des besoins opérationnels.

Les états `VALID_NO_RESULTS` et `VALID_WITH_RESULTS` ne garantissent donc pas que tous les rapports attendus ont été reçus ou que toutes les déclarations sont complètes.

### 6.1. Données indisponibles

Lorsque le traitement ne peut pas être effectué, l'application doit afficher un message explicite.

Les compteurs et graphiques dépendant du traitement doivent rester indisponibles.

Les résultats d'un précédent traitement réussi ne doivent pas être présentés comme ceux du traitement en cours.

### 6.2. Données invalides

Lorsque la validation échoue ou reste incomplète :

- Les résultats disponibles des contrôles sont présentés.
- Les anomalies détectées sont signalées.
- La consolidation n'est pas autorisée.
- Les indicateurs nécessitant une consolidation restent indisponibles.
- L'export de résultats consolidés n'est pas proposé.

### 6.3. Données valides sans résultat

Un lot peut réussir les contrôles de validation sans produire de résultat consolidé, notamment lorsqu'aucune soumission n'est approuvée.

L'interface doit alors indiquer qu'aucun résultat consolidé n'est disponible.

Cette situation ne doit pas être interprétée comme une déclaration de zéro séance ou de zéro participation.

Les informations calculables sur les rapports, les soumissions et la validation restent consultables.

### 6.4. Données valides avec résultats

Lorsque des résultats consolidés sont disponibles, ils peuvent être utilisés pour alimenter les indicateurs, tableaux et graphiques.

Les éventuels signalements concernant le suivi des rapports restent visibles.

## 7. Informations relatives aux rapports

Pour chaque rapport enregistré, la couche de reporting doit permettre d'obtenir :

- L'identifiant du rapport.
- Le partenaire déclarant.
- La période de reporting.
- Le nombre de soumissions associées.
- La dernière soumission enregistrée.
- La dernière soumission approuvée retenue, lorsqu'elle existe.
- Le nombre d'observations présentes dans la soumission retenue.
- Les éventuels signalements nécessitant un examen.

La situation d'un rapport sera distinguée selon les cas suivants :

| Situation | Définition |
| --- | --- |
| `NO_SUBMISSION` | Le rapport ne possède aucune soumission |
| `NO_APPROVED_SUBMISSION` | Le rapport possède des soumissions, mais aucune n'est approuvée |
| `SELECTED_WITHOUT_OBSERVATIONS` | Une soumission approuvée est retenue, mais elle ne possède aucune observation |
| `SELECTED_WITH_OBSERVATIONS` | Une soumission approuvée contenant des observations est retenue |

Ces quatre situations sont mutuellement exclusives pour un rapport donné.

L'absence d'une soumission ou d'observations ne constitue pas automatiquement une déclaration d'activité nulle.

## 8. Suivi des soumissions et des révisions

Le statut d'une soumission doit être distingué de sa participation à la consolidation.

Les statuts actuellement définis dans le modèle de données sont :

- `RECEIVED`
- `UNDER_REVIEW`
- `APPROVED`
- `REJECTED`

Une soumission approuvée peut ne plus être retenue lorsqu'une révision approuvée plus récente existe pour le même rapport.

La couche de reporting doit permettre de distinguer :

- La soumission approuvée retenue.
- Les anciennes soumissions approuvées non retenues.
- Les soumissions reçues ou en cours d'examen.
- Les soumissions rejetées.

Les décisions de sélection doivent provenir du moteur existant.

Une correction n'est pas incorporée aux résultats tant qu'elle n'est pas approuvée et sélectionnée.

### 8.1. Correction plus récente en attente

Lorsqu'une soumission approuvée est retenue, la couche de reporting doit examiner la dernière révision enregistrée pour le même rapport.

Si cette dernière révision est plus récente que la révision retenue et possède le statut `RECEIVED` ou `UNDER_REVIEW`, un signalement de correction en attente doit être produit.

La consolidation continue d'utiliser la soumission approuvée retenue.

Une révision rejetée ne doit pas être présentée comme une correction en attente d'approbation.

### 8.2. Historique des statuts

Le modèle actuel conserve les soumissions successives et leur statut enregistré.

Il ne conserve pas encore un historique complet des changements de statut.

La date de réception d'une soumission ne doit donc pas être utilisée comme date d'approbation, de rejet ou de début d'examen.

## 9. Présentation de la qualité des données

La couche de reporting doit exploiter les résultats des cinq étapes de validation :

1. Référentiels.
2. Rapports.
3. Soumissions.
4. Chaînes de révision.
5. Observations.

Les états `PASS`, `FAIL` et `SKIPPED` doivent être conservés.

Pour chaque anomalie disponible, l'application devra pouvoir présenter :

- L'étape de validation concernée.
- Le code de l'anomalie.
- Le numéro d'enregistrement, lorsqu'il est disponible.
- Le champ concerné, lorsqu'il est disponible.
- Une description du problème.

Une étape non exécutée doit rester distinguée d'une étape réussie.

Un résultat `PASS` signifie uniquement que les contrôles actuellement implémentés pour cette étape ont été exécutés sans anomalie bloquante détectée.

### 9.1. Signalements de suivi

En complément des résultats de validation, la couche de reporting pourra produire les signalements suivants :

| Code | Situation |
| --- | --- |
| `REPORT_WITHOUT_SUBMISSION` | Rapport enregistré sans soumission |
| `REPORT_WITHOUT_APPROVED_SUBMISSION` | Rapport avec soumissions, mais sans soumission approuvée |
| `SELECTED_SUBMISSION_WITHOUT_OBSERVATIONS` | Soumission retenue sans observation |
| `PENDING_NEWER_REVISION` | Révision plus récente en attente d'examen ou d'approbation |

Ces signalements facilitent l'examen des déclarations.

Ils ne doivent pas modifier automatiquement les résultats de validation du moteur, les statuts des soumissions ou les décisions de sélection.

Ils ne constituent pas non plus, à eux seuls, des preuves d'erreurs dans les données déclarées.

## 10. Indicateurs de reporting

### 10.1. Indicateurs de suivi des déclarations

| Indicateur | Règle de calcul |
| --- | --- |
| Partenaires référencés | Nombre de partenaires distincts enregistrés dans le référentiel |
| Rapports enregistrés | Nombre de rapports distincts |
| Soumissions enregistrées | Nombre de soumissions distinctes |
| Soumissions approuvées | Nombre de soumissions au statut `APPROVED` |
| Soumissions retenues | Nombre de soumissions sélectionnées par le moteur |
| Rapports avec plusieurs révisions | Nombre de rapports possédant plus d'une soumission |
| Rapports sans soumission | Nombre de rapports ne possédant aucune soumission |
| Rapports sans soumission approuvée | Nombre de rapports possédant des soumissions, mais aucune approuvée |
| Corrections plus récentes en attente | Nombre de rapports répondant à la règle définie dans la section 8.1 |

Ces indicateurs sont calculés sur les déclarations enregistrées. Ils ne représentent pas nécessairement l'ensemble des déclarations attendues.

### 10.2. Indicateurs relatifs aux observations

| Indicateur | Règle de calcul |
| --- | --- |
| Observations sources | Nombre d'observations présentes dans le jeu de données |
| Observations retenues | Nombre d'observations issues des soumissions sélectionnées |
| Observations non retenues | Nombre d'observations ne provenant pas des soumissions sélectionnées |
| Lignes consolidées | Nombre de combinaisons effectivement produites par le moteur de consolidation |

Une observation non retenue n'est pas nécessairement invalide.

Le nombre d'observations retenues peut être différent du nombre de lignes consolidées lorsque plusieurs observations contribuent à une même combinaison de consolidation.

### 10.3. Indicateurs d'activité

Les résultats consolidés doivent respecter les définitions et les unités du référentiel des indicateurs.

Les deux indicateurs actuellement disponibles sont :

| Code | Intitulé |
| --- | --- |
| `IND_PARTICIPATIONS` | Participations enregistrées |
| `IND_SESSIONS_HELD` | Séances réalisées |

Les résultats de ces deux indicateurs doivent être calculés et présentés séparément.

Le nombre de participations ne représente pas nécessairement le nombre de personnes distinctes.

Les résultats de différents indicateurs ne doivent pas être additionnés pour produire un total commun.

## 11. Absence de données et valeurs nulles

Les situations suivantes doivent rester distinctes :

| Situation | Interprétation |
| --- | --- |
| Observation de valeur zéro | Une valeur nulle a été explicitement déclarée |
| Observation absente | Aucune valeur n'est disponible pour la combinaison concernée |
| Rapport sans soumission | Aucune transmission n'est associée au rapport |
| Soumission non approuvée | Les observations de cette soumission ne contribuent pas à la consolidation |
| Données invalides | Le résultat ne peut pas être utilisé |
| Aucun résultat consolidé | Aucune ligne n'a été produite par la consolidation |

Si aucune ligne ne correspond à un indicateur dans le périmètre sélectionné, son total doit être présenté comme indisponible.

Un total égal à zéro ne peut être affiché que lorsque les données retenues permettent effectivement de le calculer.

L'absence de résultats ne doit pas être complétée par des lignes fictives de valeur zéro.

## 12. Filtres et périmètres d'analyse

Les filtres de la première version pourront porter sur :

- La période de reporting.
- La zone.
- L'activité.
- L'indicateur.

Les vues consacrées aux rapports et aux révisions pourront également proposer des filtres par partenaire, rapport ou statut de soumission.

Les indicateurs globaux et les indicateurs filtrés doivent être clairement distingués.

Un filtre appliqué à une vue ne doit pas laisser croire qu'il modifie également les résultats d'autres vues si ce n'est pas le cas.

Le résultat consolidé actuel ne conserve pas la dimension partenaire.

Un futur filtre des résultats consolidés par partenaire devra donc s'appuyer sur les observations validées et les soumissions retenues, et non sur une attribution approximative des lignes déjà consolidées.

Cette fonctionnalité sera étudiée séparément.

Lorsqu'un filtre ne correspond à aucune ligne, l'interface doit afficher un état indiquant l'absence de résultat correspondant.

Les graphiques destinés à être comparés doivent conserver des unités, des légendes et des échelles cohérentes.

## 13. Provenance des résultats

La couche de reporting doit permettre d'identifier le jeu de données utilisé pour chaque traitement.

Les informations de provenance devront comprendre, selon les éléments effectivement disponibles :

- L'identifiant du scénario.
- La nature synthétique des données.
- Les périodes présentes dans le scénario.
- Les fichiers sources utilisés.
- Les empreintes SHA-256 des fichiers traités.
- La version du moteur, lorsqu'elle peut être vérifiée.
- L'état de validation du lot.

Les empreintes permettent de vérifier l'identité du contenu des fichiers. Elles ne garantissent pas à elles seules leur authenticité.

Une version Git ne doit pas être déclarée comme vérifiée lorsque l'état des sources réellement exécutées ne correspond pas à cette version.

Les diagnostics affichés publiquement ne doivent pas exposer de chemins privés, de secrets ou d'informations de connexion.

## 14. Export des résultats

L'export des résultats consolidés doit réutiliser le mécanisme d'export existant du moteur Python.

Il doit conserver les unités, les clés de consolidation et les valeurs calculées.

L'interface ne doit pas modifier les fichiers sources pour produire un téléchargement.

Aucun export de résultats consolidés ne doit être proposé lorsque les résultats sont indisponibles, invalides ou absents.

Les exports filtrés, lorsqu'ils seront proposés, devront correspondre exactement au périmètre annoncé.

## 15. Scénario de référence

Le scénario de référence correspond aux données synthétiques de mars 2025 présentes au commit `73ef337` du dépôt Python.

Les résultats attendus sont les suivants.

| Indicateur | Valeur attendue |
| --- | ---: |
| Partenaires référencés | 3 |
| Rapports enregistrés | 3 |
| Soumissions enregistrées | 5 |
| Soumissions approuvées | 4 |
| Soumissions retenues | 3 |
| Rapports avec plusieurs révisions | 2 |
| Rapports sans soumission | 0 |
| Rapports sans soumission approuvée | 0 |
| Soumissions retenues sans observation | 0 |
| Corrections plus récentes en attente | 1 |
| Observations sources | 20 |
| Observations retenues | 12 |
| Observations non retenues | 8 |
| Lignes consolidées | 12 |
| Participations enregistrées | 652 |
| Séances réalisées | 28 |

Les résultats de la sélection attendue sont :

| Rapport | Soumission retenue |
| --- | --- |
| `RPT_001` | `SUB_002` |
| `RPT_002` | `SUB_003` |
| `RPT_003` | `SUB_005` |

Pour `RPT_002`, la correction `SUB_004` est en attente d'approbation. Elle ne doit pas contribuer aux résultats.

Les valeurs consolidées de référence par zone sont :

| Zone | Participations | Séances |
| --- | ---: | ---: |
| Zone fictive A | 295 | 13 |
| Zone fictive B | 225 | 9 |
| Zone fictive C | 132 | 6 |
| Total | 652 | 28 |

Les valeurs consolidées de référence par activité sont :

| Activité | Participations | Séances |
| --- | ---: | ---: |
| Sensibilisation communautaire | 500 | 18 |
| Soutien psychosocial collectif | 152 | 10 |
| Total | 652 | 28 |

Ces valeurs servent de références pour les tests.

Elles ne doivent pas être utilisées comme valeurs de secours lorsque les données ne sont pas disponibles ou lorsque leur traitement échoue.

## 16. Exigences de vérification

Les tests de la couche de reporting devront notamment couvrir :

- La reproduction des résultats du scénario de référence.
- La fidélité des décisions de sélection au moteur Python.
- La distinction entre soumissions approuvées et soumissions retenues.
- Le signalement des corrections plus récentes en attente.
- Le traitement d'un rapport sans soumission.
- Le traitement d'un rapport sans soumission approuvée.
- Le traitement d'une soumission retenue sans observation.
- Le traitement d'un lot valide sans résultat consolidé.
- Le refus d'exploiter un lot invalide.
- Le traitement d'une valeur explicitement égale à zéro.
- La distinction entre zéro et absence de donnée.
- Le recalcul des indicateurs lorsque les données changent.
- Le regroupement de plusieurs observations dans une même ligne consolidée.
- La cohérence des filtres et des résultats exportés.
- La préservation des fichiers sources.
- La cohérence de la provenance avec les fichiers utilisés.

Les tests du moteur existant devront rester valides.

Les tests automatisés de l'interface seront complétés par des vérifications manuelles de l'affichage et des interactions.

## 17. Évolutions prévues

Les fonctionnalités suivantes nécessitent des données, des règles métier ou des composants supplémentaires :

- Inventaire des rapports attendus.
- Calcul de la couverture du reporting.
- Suivi des échéances et de la ponctualité.
- Comparaisons entre plusieurs périodes.
- Objectifs et écarts de réalisation.
- Historique des changements de statut.
- Désagrégations des résultats.
- Analyse cartographique.
- Suivi des actions correctives.
- Production de notes de situation.
- Intégration de données provenant de formulaires de collecte.

Le contrat devra évoluer de manière documentée lorsque ces fonctionnalités seront introduites.

La première version du tableau de bord reste une application personnelle de démonstration utilisant des données synthétiques. Elle ne constitue pas un système de production destiné à la gestion de données humanitaires réelles.
