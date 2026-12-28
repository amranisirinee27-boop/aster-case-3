# ASTER — CASE 3 : audit d’imagerie du CCR

## Objectif

Ce dépôt rassemble les ressources et les analyses du CASE 3 du programme pédagogique ASTER. L’étude porte sur des images simulées de carcinome colorectal (CCR) et compare trois lectures : immunohistochimie (IHC, marquage EpCAM par DAB), immunofluorescence (IF, canal rouge) et comptage de cellules vivantes/mortes. Les images sont des supports d’analyse ; les résultats numériques sont des mesures d’image et ne constituent pas, à eux seuls, une preuve d’efficacité biologique ou thérapeutique.

## Contenu du dépôt

* `images/` : les 14 images originales TIFF, conservées sans modification.
* `measurements\_raw.csv` : export brut commun des deux laboratoires, conservé intact.
* `fiji\_results.csv` : tableau de saisie des mesures indépendantes. Les champs `value` sont à compléter uniquement avec des mesures effectivement réalisées dans Fiji ; aucune valeur n’est créée ici.
* `analysis\_starter.ipynb` : notebook de départ pour le contrôle qualité, la fusion et les comparaisons.
* `NORTHBRIDGE\_REPORT.md` et `WESTHAVEN\_MEMO.md` : rapports transmis par les deux laboratoires.
* `results/` : emplacement des exports analytiques ; `results/figures/` accueille les graphiques.

## Contributions et provenance

Le dossier fourni comprend les ressources initiales, les rapports Northbridge et Westhaven, l’export `measurements\_raw.csv`, le gabarit `fiji\_results.csv` et le notebook de départ. Les mesures rapportées par les laboratoires proviennent d’une réanalyse des mêmes images simulées, et non de deux expériences indépendantes. La contribution de l’équipe doit être ajoutée dans `fiji\_results.csv` avec `lab = Independent` lors de l’intégration dans le notebook. Les cellules et les sorties du notebook doivent permettre de retracer les décisions de nettoyage et les calculs.

## Méthodes déclarées dans les rapports

### Immunohistochimie

Les deux équipes déclarent une déconvolution H-DAB et une mesure de la fraction de surface DAB sélectionnée sur l’image entière. Northbridge indique un intervalle 0–200 appliqué à tous les champs. Westhaven indique 0–150 pour les contrôles et 0–75 pour les champs traités. Ces réglages ne sont donc pas identiques et peuvent limiter la comparabilité directe des fractions mesurées.

Les moyennes récapitulatives rapportées sont : négatif 0,05 %, positif 66,61 % et traité 47,98 % pour Northbridge ; négatif 0,00 %, positif 55,51 % et traité 9,77 % pour Westhaven. Northbridge rapporte une diminution relative positif-vers-traité de 27,97 %, contre 82,40 % chez Westhaven. Ces valeurs sont reproduites comme résultats déclarés dans les rapports, et doivent être confrontées aux valeurs individuelles et aux mesures indépendantes avant toute conclusion.

### Immunofluorescence

Northbridge rapporte l’intensité moyenne du canal rouge sans binarisation, en niveaux de gris 0–255 : négatif 1,58 ; positif 64,05 ; traité 28,81. Westhaven rapporte une moyenne après binarisation (pixels ≥ 50 ramenés à 255, les autres à 0) : négatif 0,00 ; positif 135,57 ; traité 42,19. Une moyenne d’image binarisée n’est pas équivalente à une intensité moyenne brute ; ces résultats ne doivent pas être comparés comme s’ils mesuraient exactement la même grandeur.

### Viabilité apparente

Northbridge déclare un seuil 40–255 et Westhaven un seuil 80–255. Les deux rapports indiquent une taille minimale de 200 px², aucune taille maximale, une circularité de 0 à 1, l’exclusion des objets touchant les bords et l’absence de Watershed. Northbridge rapporte avant : 37 objets verts et 6 rouges (86,05 % de viabilité apparente) ; après : 29 verts et 29 rouges (50,00 %). Westhaven rapporte avant : 52 verts et 5 rouges (91,23 %) ; après : 28 verts et 27 rouges (50,91 %). Les seuils différents peuvent modifier le nombre d’objets détectés.

## Qualité des données et limites

L’export brut comporte 34 lignes selon les consignes du projet. Le contrôle qualité doit traiter les deux doublons, préserver la valeur manquante de Northbridge pour `IHC\_NEG\_02.tif` et signaler la valeur impossible de 140 % pour Westhaven `IHC\_TRT\_03.tif`. Cette valeur ne doit pas être remplacée par une estimation. Les règles de dédoublonnage et d’exclusion doivent être explicitées dans `results/measurements\_clean.csv` et dans le notebook, tout en gardant `measurements\_raw.csv` inchangé.

Les limites majeures sont la petite taille de l’échantillon (trois champs par condition pour l’IHC), l’absence de réplication expérimentale indépendante entre les deux laboratoires, les différences de seuils et de traitement d’image, ainsi que la dépendance des comptages aux paramètres de segmentation. Les moyennes de rapports ne suffisent pas à établir une significativité statistique. Toute interprétation doit distinguer variation du signal d’image, variation de comptage et effet biologique.

## Évaluation FAIR

* **Findable (facile à trouver) — partiel :** noms de fichiers explicites, arborescence simple et README présent. L’identification reste limitée en l’absence d’un identifiant pérenne (DOI) et de métadonnées descriptives structurées.
* **Accessible — partiel :** un dépôt Git public et des fichiers dans des formats ouverts (CSV, Markdown, TIFF, IPYNB) faciliteraient l’accès. L’accessibilité publique dépend toutefois de la publication effective du dépôt et de ses paramètres GitHub ; ce dépôt local n’est pas encore publié.
* **Interoperable — plutôt satisfaisant :** CSV avec en-têtes explicites, notebook Python et images TIFF sont des formats largement lisibles. Il faut documenter les unités, les seuils, les versions logicielles et les conventions de nommage pour lever les ambiguïtés.
* **Reusable (réutilisable) — partiel :** rapports de méthode, données brutes préservées et documentation des limites favorisent la réutilisation. Il manque une licence explicite, des métadonnées complètes, les versions exactes des logiciels et une traçabilité exhaustive des paramètres/captures Fiji. Les images et données ne doivent pas être considérées comme librement réutilisables avant clarification des droits et ajout d’une licence adaptée.

Améliorations recommandées : ajouter une licence choisie par les responsables des données, un fichier de métadonnées (description des images, unités, paramètres Fiji et versions), un identifiant pérenne après publication, et conserver les exports et sorties du notebook avec un historique Git documenté.

## Reproduction de l’analyse

1. Ouvrir `analysis\_starter.ipynb` dans Jupyter ou Google Colab.
2. Placer `measurements\_raw.csv` et `fiji\_results.csv` dans le répertoire de travail attendu par le notebook.
3. Effectuer les mesures indépendantes dans Fiji, puis remplir uniquement la colonne `value` de `fiji\_results.csv` avec les valeurs réellement observées.
4. Compléter et exécuter les cellules du notebook dans l’ordre. Les exports attendus sont `results/measurements\_clean.csv`, `results/comparison\_all.csv`, `results/ihc\_summary.csv`, `results/viability\_summary.csv`, ainsi que `results/figures/ihc\_comparison.png` et `results/figures/viability\_comparison.png`.
5. Vérifier que les sorties, paramètres et décisions sont conservés et que les fichiers sources n’ont pas été modifiés.

## Verdict et portée

Les rapports convergent vers un signal IHC/IF plus élevé dans la condition positive que dans la condition négative, mais l’ampleur de la baisse associée au traitement diffère fortement entre laboratoires. Les mesures IF ne sont pas directement comparables en raison de la binarisation appliquée par Westhaven ; les comptages de viabilité sont également sensibles aux seuils distincts. Les données suggèrent des différences de signal et de comptage dans ces images simulées, mais ne permettent pas de conclure à une efficacité biologique du traitement. Une réanalyse avec des paramètres harmonisés, documentés et appliqués de façon cohérente est nécessaire.

## Liens relatifs

* [Notebook d’analyse](analysis_starter.ipynb)s
* [Mesures brutes](measurements_raw.csv)
* [Mesures indépendantes à compléter](fiji_results.csv)
* [Rapport Northbridge](NORTHBRIDGE_REPORT.md)
* [Mémo Westhaven](WESTHAVEN_MEMO.md)

