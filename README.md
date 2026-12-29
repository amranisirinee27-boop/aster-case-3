# ASTER — CASE 3 : expertise indépendante

## Objectif
Déterminer quelles affirmations de Northbridge et de Westhaven sur un traitement expérimental du cancer colorectal (marqueur EpCAM) sont soutenues par les données. Les images sont des simulations pédagogiques.

## Contributions
| Pseudonyme | Contribution |
|---|---|
| [M1] | Git, FAIR, assemblage du rapport |
| [M2] | Immunohistochimie (Fiji) |
| [M3] | Immunofluorescence et comptage vivant/mort (Fiji) |
| [M4] | Analyse Python |

## Méthodes
Logiciel : Fiji/ImageJ, version [À REMPLIR : Help > About]. Les images sources ne sont pas modifiées.

### Immunohistochimie
[À REMPLIR PAR M2 : déconvolution H-DAB, seuil retenu et justification, rôle des contrôles, test méthodologique sur un champ.]

### Immunofluorescence
Séparation des canaux (`Split Channels`), puis mesure de l'intensité moyenne du canal rouge sur l'image entière (0–255), sans seuil ni binarisation. La binarisation remplace chaque intensité par 0 ou 255 : la moyenne obtenue reflète alors la proportion de pixels au-dessus du seuil, et non l'intensité du marquage.

Preuves : [tableau](results/IF_mean_red.csv), [capture](results/IF_capture.png).

### Comptage vivant/mort
Canal vert : cellules vivantes ; canal rouge : cellules mortes. Seuil 40–255, `Watershed`, taille ≥ 200 px², circularité 0–1, objets de bordure exclus. Mêmes réglages pour les quatre comptages.

Le réglage a été choisi sur le canal vert de `VIAB_BEFORE`, par examen visuel des contours :

| Réglage | Objets | Observation |
|---|---:|---|
| Seuil 40 | 37 | cellules voisines fusionnées |
| Seuil 80 | 52 | fusions persistantes |
| Seuil 40 + Watershed | 67 | meilleur compromis (retenu) |
| Seuil 80 + Watershed | 73 | sur-découpage (une cellule coupée en quatre) |

Le réglage retenu découpe encore à tort au moins une cellule. Aucun comptage n'a été corrigé à la main.

Preuves : [synthèse des tests](results/test_seuils_summary.csv), [seuil 40](results/test_seuil40.png), [seuil 80](results/test_seuil80.png), [40 + Watershed](results/test_seuil40_watershed.png), [80 + Watershed](results/test_seuil80_watershed.png), [réglage du seuil](results/capture_threshold.png), [réglage des particules](results/capture_particles.png).

Tableaux de comptage : [avant, vivantes](results/viab_before_live.csv), [avant, mortes](results/viab_before_dead.csv), [après, vivantes](results/viab_after_live.csv), [après, mortes](results/viab_after_dead.csv), [synthèse Fiji](results/viab_summary_fiji.csv).

Contours : [avant, vivantes](results/viab_before_live.png), [avant, mortes](results/viab_before_dead.png), [après, vivantes](results/viab_after_live.png), [après, mortes](results/viab_after_dead.png).

## Évaluation FAIR
| Principe | Insuffisance | Conséquence | Amélioration |
|---|---|---|---|
| Facile à trouver | Pas d'identifiant pérenne ni de métadonnées descriptives | Jeu de données difficile à citer et à retrouver | Dépôt avec DOI (ex. Zenodo) et description |
| Accessible | Pas de modalités d'accès déclarées ; dossier mêlant ressources publiables et non publiables | Risque de diffusion non voulue | Accès documenté, `.gitignore` complété avant le premier commit |
| Interopérable | Pas de dictionnaire de données ; des métriques d'intensités brutes et binarisées portent le même nom (`mean_red`) | Comparaisons trompeuses | Définir chaque métrique, son unité et son traitement |
| Réutilisable | Pas de licence, de protocole d'acquisition, de calibration ni de version des logiciels | Réutilisation et reproduction limitées | Licence, protocole, métadonnées et paramètres publiés |

## Qualité des données
`measurements_raw.csv` contient 34 lignes et reste intact.

| Problème | Décision |
|---|---|
| Doublon exact : Northbridge, `IHC_NEG_01` | une occurrence supprimée |
| Doublon exact : Westhaven, `IHC_NEG_02` | une occurrence supprimée |
| Valeur manquante : Northbridge, `IHC_NEG_02` | conservée manquante, non imputée |
| Valeur impossible (140 %) : Westhaven, `IHC_TRT_03` | marquée manquante, non remplacée |

Après nettoyage : 32 lignes, dont 30 valeurs exploitables ([export](results/measurements_clean.csv)).

## Résultats et comparaison

### IHC : fraction de surface (%), moyenne (n)
| Condition | Northbridge | Westhaven | Notre mesure |
|---|---:|---:|---:|
| Négatif | 0,07 (2) | 0,00 (3) | [ ] |
| Positif non traité | 66,61 (3) | 55,51 (3) | [ ] |
| Traité | 47,98 (3) | 8,72 (2) | [ ] |
| Diminution relative | 27,97 % | 84,30 % | [ ] |

Les rapports ne concordent pas entièrement avec l'export nettoyé : Northbridge annonce 0,05 % pour le négatif ; Westhaven annonce 9,77 % pour le traité et une diminution de 82,40 %.

Westhaven applique des seuils différents aux contrôles (0–150) et aux champs traités (0–75). La différence entre conditions mêle alors l'effet du réglage à celui de l'image.

Données : [synthèse](results/ihc_summary.csv), [graphique](results/figures/ihc_comparison.png).

### Immunofluorescence : intensité moyenne du rouge
| Condition | Northbridge | Westhaven (binarisé) | Notre mesure |
|---|---:|---:|---:|
| Négatif | 1,58 | 0,00 | 1,578 |
| Positif | 64,05 | 135,57 | 64,045 |
| Traité | 28,81 | 42,19 | 28,813 |

Nos mesures concordent avec celles de Northbridge. Entre le positif et le traité, l'intensité diminue de 55,0 %. Les valeurs de Westhaven ne sont pas des intensités et ne sont pas comparables aux nôtres.

### Viabilité apparente
Viabilité = vivantes / (vivantes + mortes) × 100.

| Équipe | Avant : vivantes / mortes | Viabilité | Après : vivantes / mortes | Viabilité |
|---|---|---:|---|---:|
| Northbridge | 37 / 6 | 86,05 % | 29 / 29 | 50,00 % |
| Westhaven | 52 / 5 | 91,23 % | 28 / 27 | 50,91 % |
| Notre mesure | 67 / 6 | 91,78 % | 32 / 33 | 49,23 % |

La viabilité apparente baisse dans les trois analyses. Après traitement, nos effectifs (32 et 33) dépassent ceux des deux laboratoires (27 à 29), ce qui peut venir d'un sur-découpage par Watershed.

Le nombre de cellules vertes avant traitement dépend fortement de la segmentation (37 à 73 selon nos réglages).

Données : [synthèse](results/viability_summary.csv), [graphique](results/figures/viability_comparison.png). Toutes les mesures réunies : [comparison_all.csv](results/comparison_all.csv).

## Verdict scientifique
[À VALIDER EN GROUPE après les mesures IHC et les comptages.]

- La mesure IF de Westhaven par binarisation n'est pas une mesure d'intensité.
- Les seuils IHC différents selon la condition ne permettent pas une comparaison équitable.
- La baisse du signal IF entre les images positive et traitée est observée, mais elle porte sur un dérivé numérique.
- La viabilité apparente passe de 91,78 % à 49,23 % dans les champs simulés ; les deux laboratoires observent aussi une baisse.
- Aucune efficacité biologique du traitement ne peut être conclue.

## Limites
- Les images IHC et IF traitées sont des dérivés numériques de champs positifs, et non des acquisitions indépendantes.
- Un seul champ par condition en IF et en viabilité ; trois champs en IHC.
- Segmentation validée visuellement, sans comptage manuel de référence.
- Pas de calibration physique (surfaces en pixels²) ni de test statistique.

## Reproduction
1. Cloner le dépôt.
2. Dans Fiji, appliquer les méthodes ci-dessus aux fichiers de `images/`, puis comparer avec [fiji_results.csv](fiji_results.csv).
3. Ouvrir [analysis_starter.ipynb](analysis_starter.ipynb) dans Google Colab, charger les deux CSV et exécuter toutes les cellules.

Rapports examinés : [Northbridge](NORTHBRIDGE_REPORT.md), [Westhaven](WESTHAVEN_MEMO.md).

## Assistance IA
Claude (Anthropic) a été utilisé pour répartir les tâches, expliquer les manipulations Fiji, contrôler par un calcul Python indépendant les mesures IF et des comptages sans Watershed, aider à choisir le réglage de segmentation et rédiger ce brouillon. Le groupe reste responsable des mesures et des conclusions.
