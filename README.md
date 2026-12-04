# Fusion-Test
# Fusion HSI/MSI : MHFU-former (réimplémentation) comparé à CNMF, aux interpolations et à la fusion WebSIG

Ce dépôt contient trois notebooks **déjà exécutés** (sorties, tables et figures conservées). Ils comparent, dans des conditions identiques, plusieurs méthodes de **fusion d'une image hyperspectrale (HSI) basse résolution avec une image multispectrale (MSI) haute résolution**, afin d'obtenir une image à la fois riche spectralement et fine spatialement.

| Méthode | Type | Utilise la MSI ? |
|---|---|---|
| Bicubique | interpolation de l'HSI (référence simple) | non |
| Bilinéaire | interpolation de l'HSI | non |
| Fusion WebSIG (projet) | rééchantillonnage bilinéaire unique de l'HSI sur la grille MSI (cœur de `fusion.py` du projet WebSIG Lithologie) | non |
| CNMF | démélange couplé par factorisation en matrices non négatives, sans apprentissage (Yokoya et al., 2012) | oui |
| MHFU-former (réimpl.) | apprentissage profond : double branche Swin transformer + CNN, attention spatio-spectrale | oui |

> **MHFU-former est une réimplémentation inspirée** de l'article *MHFu-former: A multispectral and hyperspectral image fusion transformer* (Wang et al., 2025), écrite à partir de sa description. Le code des auteurs n'est pas publié. Les chiffres ne se comparent donc pas directement à ceux de l'article (autres données, autre MSI simulée, choix non précisés dans l'article).

## Les notebooks

| Notebook | Données | Question posée |
|---|---|---|
| [`Resultats_Wald_Pavia.ipynb`](Resultats_Wald_Pavia.ipynb) | Pavia University (103 bandes), MSI simulée 4 bandes type IKONOS, ratio 3, sans bruit | Les méthodes sur un jeu de référence classique |
| [`Resultats_Wald_EMIT.ipynb`](Resultats_Wald_EMIT.ipynb) | Scène EMIT réelle de Benguerir (232 bandes, 403 à 2449 nm), MSI simulée type Sentinel-2 (10 bandes), ratio 3, entrées bruitées | Les méthodes sur une scène minière réelle, en conditions réalistes |
| [`Resultats_Reel_EMIT_S2.ipynb`](Resultats_Reel_EMIT_S2.ipynb) | EMIT 60 m réelle + Sentinel-2 10 m réelle, sans vérité terrain | Le cas réel : produire un cube EMIT à 10 m |

## Protocole de Wald

Pour mesurer une erreur, il faut une vérité. Le protocole de Wald la fabrique :

1. l'HSI d'origine sert de **référence** ;
2. on en dérive une **HSI dégradée spatialement** (flou gaussien puis sous-échantillonnage d'un facteur `ratio`) et une **MSI dégradée spectralement** (intégration par les réponses spectrales du capteur multispectral) ;
3. chaque méthode reconstruit l'HSI à pleine résolution à partir de ces deux entrées ;
4. on compare la reconstruction à la référence.

On suppose ensuite que la qualité mesurée à cette échelle se transpose à l'échelle supérieure.

**Précautions prises dans les trois notebooks :**

- **Zones disjointes.** L'image est coupée en trois zones qui ne se recouvrent pas : *test* (bande de colonnes à droite), *validation* (bas du reste) et *entraînement* (haut du reste). Chaque zone est dégradée séparément. Le choix du meilleur modèle se fait sur la validation, les chiffres sont donnés sur le test seul.
- **3 graines.** MHFU-former est entraîné 3 fois (graines 0, 1, 2) ; ses résultats sont donnés en **moyenne ± écart-type**. Les autres méthodes sont déterministes.
- **Même évaluation pour tous.** Chaque méthode est testée séparément par le même code, sur la même zone, avec les mêmes métriques.
- **Contrôles.** Référence comparée à elle-même (score parfait), SNR réellement obtenu sur les entrées, cohérence de chaque résultat avec les entrées, test de Wilcoxon par blocs.

## Métriques

| Métrique | Ce qu'elle mesure | Sens |
|---|---|---|
| **SAM** (°) | distorsion spectrale : angle entre spectre reconstruit et spectre de référence | ↓ plus bas = mieux |
| **RMSE** | erreur globale en réflectance | ↓ |
| **ERGAS** | **erreur** relative globale, normalisée par bande et par le ratio | ↓ |
| **sCC** | **détail** spatial : corrélation des hautes fréquences avec la référence | ↑ plus haut = mieux |
| **PSNR** (dB) | rapport signal sur bruit de la reconstruction | ↑ |

Secondaires : CC, UIQI. Pour le cas réel à pleine résolution (sans référence) : **QNR** et **HQNR** (↑, 1 = parfait), avec Dλ (distorsion spectrale) et Ds (distorsion spatiale), ainsi que des cohérences de Wald (re-dégrader le résultat et le comparer à EMIT et à Sentinel-2).

## Résultats clés

### 1. Pavia University (ratio 3, sans bruit, 150 époques max)

| Méthode | SAM ↓ | RMSE ↓ | ERGAS ↓ | sCC ↑ | PSNR ↑ |
|---|---|---|---|---|---|
| Bicubique | 4.169 | 0.0311 | 6.727 | 0.272 | 30.86 |
| Bilinéaire | 4.538 | 0.0341 | 7.362 | 0.178 | 30.06 |
| Fusion WebSIG | 4.538 | 0.0341 | 7.366 | 0.157 | 30.06 |
| CNMF | 2.103 | 0.0075 | 2.215 | **0.937** | 44.02 |
| **MHFU-former** | **1.890 ± 0.006** | **0.0059** | **2.009 ± 0.013** | 0.933 ± 0.001 | **48.04 ± 0.04** |

MHFU-former est meilleur sur SAM, RMSE, ERGAS et PSNR, sur les 8 blocs du test. CNMF garde un léger avantage sur le détail (sCC, 8 blocs sur 8).

### 2. EMIT Benguerir, Wald (ratio 3, entrées bruitées SNR 30 dB HSI / 35 dB MSI)

Scène du 27/11/2023 (granule `EMIT_L2A_RFL_001_20231127T140054`, même acquisition que la scène de référence du projet WebSIG `EMIT_L3_RFL_002_20231127T140054`), AOI Benguerir (−8,05 ; 32,12 ; −7,75 ; 32,38). Scénario principal : entrées bruitées, référence propre. Maximum porté à 400 époques (arrêt anticipé à 50).

| Méthode | SAM ↓ | RMSE ↓ | ERGAS ↓ | sCC ↑ | PSNR ↑ |
|---|---|---|---|---|---|
| Bicubique | 1.894 | 0.0225 | 2.385 | 0.181 | 33.82 |
| Bilinéaire | 1.623 | 0.0232 | 2.476 | 0.127 | 33.51 |
| Fusion WebSIG | 1.628 | 0.0233 | 2.477 | 0.119 | 33.50 |
| CNMF | **0.716** | **0.0060** | **0.732** | 0.913 | **45.62** |
| **MHFU-former** | 1.717 ± 0.004 | 0.0099 | 1.041 ± 0.003 | **0.946 ± 0.001** | 41.00 ± 0.01 |

Avec du bruit, CNMF obtient la meilleure fidélité spectrale et la plus faible erreur ; MHFU-former reste le meilleur sur le détail spatial (sCC). Dans le cas idéal sans bruit (secondaire), MHFU-former atteint RMSE 0.0016, SAM 0.253 et sCC 0.994.

### 3. Cas réel EMIT 60 m + Sentinel-2 10 m

Sentinel-2 L2A du même jour (Earth Search, 10 bandes), recalée sur EMIT par corrélation de phase. MHFU-former est entraîné selon Wald sur la paire réelle à résolution réduite (EMIT 360 m + S2 60 m → EMIT 60 m, ratio 6), puis appliqué à pleine résolution (EMIT 60 m + S2 10 m → 10 m).

**Résolution réduite (avec référence)**

| Méthode | SAM ↓ | RMSE ↓ | ERGAS ↓ | sCC ↑ | PSNR ↑ |
|---|---|---|---|---|---|
| Bicubique | 1.242 | 0.0318 | 1.755 | 0.083 | 30.63 |
| Bilinéaire | 1.335 | 0.0335 | 1.848 | 0.057 | 30.19 |
| Fusion WebSIG | 1.333 | 0.0335 | 1.848 | 0.029 | 30.19 |
| CNMF | 1.067 | 0.0356 | 1.975 | **0.417** | 29.58 |
| **MHFU-former** | **1.039 ± 0.025** | **0.0244** | **1.357 ± 0.010** | 0.361 ± 0.008 | **32.86 ± 0.07** |

**Pleine résolution 10 m (sans référence)**

| Méthode | QNR ↑ | HQNR ↑ | SAM spectral (°) ↓ | sCC détail vs S2 ↑ |
|---|---|---|---|---|
| Bicubique | 0.869 | 0.837 | **0.236** | 0.045 |
| Bilinéaire | 0.842 | 0.788 | 0.316 | 0.033 |
| Fusion WebSIG | 0.842 | 0.788 | 0.316 | 0.026 |
| CNMF | 0.874 | 0.664 | 0.643 | 0.330 |
| **MHFU-former** | **0.961 ± 0.005** | **0.961 ± 0.002** | 0.268 ± 0.005 | **0.368 ± 0.039** |

Sur données réelles, MHFU-former donne le meilleur compromis : erreur la plus faible à résolution réduite, meilleurs QNR/HQNR à 10 m, spectres proches d'EMIT et vrai détail venu de Sentinel-2. Les interpolations (dont la fusion WebSIG) gardent les spectres mais n'apportent aucun détail.

### Limites

- Réimplémentation : les choix non précisés par l'article (largeur 64, 2 blocs Swin par étage, sortie résiduelle sur la bicubique…) peuvent changer les performances.
- Une scène par jeu de données : la généralisation à d'autres scènes ou capteurs n'est pas mesurée.
- Bruit simulé blanc et gaussien ; dans le cas réel, 2,6 h d'écart entre EMIT et Sentinel-2, résidu de recalage d'environ 1 pixel S2.
- QNR et HQNR sont des indicateurs biaisés ; ils sont à lire avec les cohérences de Wald et les images.

## Lancer

Les notebooks ont été exécutés sur **Kaggle** (GPU Tesla T4). Pour les relancer :

1. **Add Input** :
   - Pavia : le jeu de données Kaggle [`syamkakarla/pavia-university-hsi`](https://www.kaggle.com/datasets/syamkakarla/pavia-university-hsi) (`PaviaU.mat`) ;
   - EMIT et cas réel : la granule EMIT de réflectance du 27/11/2023 (`.nc`, à télécharger sur [NASA Earthdata Search](https://search.earthdata.nasa.gov/search?q=EMIT), compte gratuit), déposée comme jeu de données Kaggle privé.
2. **Session options** : Accelerator **GPU T4**. Pour le cas réel, activer aussi **Internet On** (téléchargement de Sentinel-2).
3. **Run All**, ou **Save Version → Save & Run All** pour un calcul en arrière-plan (de 1 à 6 h selon le notebook).



## Licences et crédits

- **CNMF** : code tiers de [baosen-h/HyperspectralImageFusion](https://github.com/baosen-h/HyperspectralImageFusion) (dossier `FUNCTION/`, commit `da387ae`), sous **licence MIT** © 2026 baosen-h, recopié dans les cellules de code des notebooks avec sa licence (dossier `third_party/hif/` quand le code sera ajouté). Une seule ligne modifiée pour la compatibilité avec NumPy ≥ 2.5. Méthode : N. Yokoya, T. Yairi, A. Iwasaki, *Coupled Nonnegative Matrix Factorization Unmixing for Hyperspectral and Multispectral Data Fusion*, IEEE TGRS, 2012.
- **MHFU-former** : Wang et al., *MHFu-former: A multispectral and hyperspectral image fusion transformer*, 2025 (réimplémentation inspirée, non officielle).
- **Données** : Pavia University (ROSIS, Université de Pavie, via [GIC – UPV/EHU](http://www.ehu.eus/ccwintco/index.php/Hyperspectral_Remote_Sensing_Scenes)) ; EMIT (NASA/JPL, LP DAAC) ; Sentinel-2 (Copernicus/ESA, via Earth Search sur AWS).
