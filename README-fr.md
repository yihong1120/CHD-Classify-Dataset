<p align="center">
  <a href="README.md">English (UK)</a> · <strong>Français</strong> · <a href="README-zh-tw.md">繁體中文</a>
</p>

<p align="center">
  <a href="https://github.com/yihong1120/Construction-Hazard-Detection">Construction Hazard Detection</a><br>
  <a href="https://github.com/yihong1120/CHD-Detect-Dataset/blob/main/README-fr.md">Detect</a> · <a href="https://github.com/yihong1120/CHD-Pose-Dataset/blob/main/README-fr.md">Pose</a> · <a href="https://github.com/yihong1120/CHD-Segment-Dataset/blob/main/README-fr.md">Segment</a> · <strong>Classify</strong> · <a href="https://github.com/yihong1120/CHD-OBB-Dataset/blob/main/README-fr.md">OBB</a> · <a href="https://github.com/yihong1120/CHD-Semantic-Dataset/blob/main/README-fr.md">Semantic</a> · <a href="https://github.com/yihong1120/CHD-Depth-Dataset/blob/main/README-fr.md">Depth</a>
</p>

<h1 align="center">CHD Classify Dataset</h1>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25780367"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.25780367.svg" alt="DOI Zenodo de toutes les versions"></a>
  <a href="#format-des-annotations"><img src="https://img.shields.io/badge/YOLO-Classify-0069B4" alt="Format des annotations YOLO Classify"></a>
  <a href="https://huggingface.co/yihong1120/Construction-Hazard-Classification"><img src="https://img.shields.io/badge/Hugging%20Face-YOLO26-FFD21E?logo=huggingface" alt="Modèles YOLO26 sur Hugging Face"></a>
  <a href="https://huggingface.co/yihong1120/Construction-Hazard-Classification/blob/main/BENCHMARKS.md"><img src="https://img.shields.io/badge/Validation-15%20configurations-5156B8" alt="Résultats de validation des 15 configurations YOLO26"></a>
  <a href="#sources-et-licence"><img src="https://img.shields.io/badge/Cr%C3%A9ations%20originales-CC%20BY%204.0-00765A?logo=creativecommons&amp;logoColor=white" alt="CC BY 4.0 pour les créations originales et exclusions pour les contenus tiers"></a>
  <a href="CITATION.cff"><img src="https://img.shields.io/badge/Citation-CFF-35516D" alt="Métadonnées de citation du jeu de données au format CFF"></a>
</p>

<p align="center">
  Un jeu de données <code>YOLO Classify</code> sur les ouvriers, les équipements de protection, les engins de chantier et les véhicules.
</p>

<p align="center">
  <strong>46,232</strong> images PNG · <strong>31</strong> classes · <strong>37,658</strong> pour l’entraînement · <strong>8,574</strong> pour la validation
</p>

<p align="center">
  <a href="#prise-en-main">Prise en main</a> · <a href="#classes-dobjets">Classes d’objets</a> · <a href="#format-des-annotations">Format des annotations</a> · <a href="#statistiques-du-jeu-de-données">Statistiques du jeu de données</a> · <a href="#galerie">Galerie</a> · <a href="#qualité-et-limites">Qualité et limites</a> · <a href="#citation">Citation</a> · <a href="#sources-et-licence">Sources et licence</a>
</p>

## Exemples annotés

![Pelle, Benne, Casque, Cône](examples/fr/example-a.jpg)

## Prise en main

[Télécharger le jeu de données (OneDrive)](https://1drv.ms/u/c/fe8347250d266d29/IQBhF-LTyKpLTZLfaRiCAx79AbXC_SSnKI6Qzs3AUbaR2Xk?e=tRtaAX) · [Modèles YOLO26 (Hugging Face)](https://huggingface.co/yihong1120/Construction-Hazard-Classification) · [Résultats](https://huggingface.co/yihong1120/Construction-Hazard-Classification/blob/main/BENCHMARKS.md)

Une autorisation peut être nécessaire. Les mesures comparent cinq modèles PyTorch et dix moteurs TensorRT sur le jeu de validation original.

Placez les dossiers locaux à côté de ce README. Le dépôt Git ne contient que des exemples. Exécutez les commandes à la racine du jeu de données.

```text
yolo26_classify_dataset/
├── train/
│   ├── excavator/*.png
│   ├── helmet/*.png
│   └── ...
└── val/
    ├── excavator/*.png
    ├── helmet/*.png
    └── ...
```

### Vérifier la répartition

```bash
diff <(ls -1 train) <(ls -1 val)
find train -name '*.png' | wc -l  # 37658
find val -name '*.png' | wc -l    # 8574
```

### Entraîner un modèle

```bash
python3 -m pip install ultralytics
yolo classify train model=yolo26n-cls.pt data="$PWD" imgsz=224 epochs=100
```

## Classes d’objets

Les identifiants suivent l’ordre alphabétique des dossiers. Les effectifs comptent les images recadrées.

| ID | Classe | Entraînement | Validation | Total |
|---:|---|---:|---:|---:|
| 0 | [`aerial_work_platform`](examples/fr/example-d.jpg) | 529 | 86 | 615 |
| 1 | [`asphalt_paver`](examples/fr/example-c.jpg) | 75 | 12 | 87 |
| 2 | [`bicycle`](examples/fr/example-f.jpg) | 506 | 87 | 593 |
| 3 | [`box_truck`](examples/fr/example-e.jpg) | 177 | 25 | 202 |
| 4 | [`bulldozer`](examples/fr/example-c.jpg) | 202 | 35 | 237 |
| 5 | [`bus`](examples/fr/example-f.jpg) | 445 | 66 | 511 |
| 6 | [`car`](examples/fr/example-f.jpg) | 2,016 | 442 | 2,458 |
| 7 | [`concrete_mixer_truck`](examples/fr/example-d.jpg) | 415 | 149 | 564 |
| 8 | [`concrete_pump_truck`](examples/fr/example-d.jpg) | 172 | 24 | 196 |
| 9 | [`crane`](examples/fr/example-d.jpg) | 633 | 131 | 764 |
| 10 | [`dump_truck`](examples/fr/example-a.jpg) | 851 | 301 | 1,152 |
| 11 | [`excavator`](examples/fr/example-a.jpg) | 1,158 | 384 | 1,542 |
| 12 | [`fire_truck`](examples/fr/example-e.jpg) | 332 | 47 | 379 |
| 13 | [`flatbed_truck`](examples/fr/example-e.jpg) | 194 | 52 | 246 |
| 14 | [`forklift`](examples/fr/example-d.jpg) | 453 | 55 | 508 |
| 15 | [`helmet`](examples/fr/example-a.jpg) | 2,832 | 585 | 3,417 |
| 16 | [`loader`](examples/fr/example-d.jpg) | 588 | 100 | 688 |
| 17 | [`mask`](examples/fr/example-b.jpg) | 409 | 114 | 523 |
| 18 | [`motorcycle`](examples/fr/example-f.jpg) | 471 | 63 | 534 |
| 19 | [`no_helmet`](examples/fr/example-b.jpg) | 2,944 | 691 | 3,635 |
| 20 | [`no_mask`](examples/fr/example-b.jpg) | 1,608 | 373 | 1,981 |
| 21 | [`no_safety_vest`](examples/fr/example-b.jpg) | 3,329 | 693 | 4,022 |
| 22 | [`person`](examples/fr/example-b.jpg) | 10,757 | 2,343 | 13,100 |
| 23 | [`pickup_truck`](examples/fr/example-e.jpg) | 385 | 64 | 449 |
| 24 | [`piling_rig`](examples/fr/example-d.jpg) | 188 | 24 | 212 |
| 25 | [`road_roller`](examples/fr/example-c.jpg) | 233 | 47 | 280 |
| 26 | [`safety_cone`](examples/fr/example-a.jpg) | 1,961 | 760 | 2,721 |
| 27 | [`safety_vest`](examples/fr/example-b.jpg) | 2,157 | 529 | 2,686 |
| 28 | [`semi_trailer`](examples/fr/example-e.jpg) | 259 | 43 | 302 |
| 29 | [`utility_pole`](examples/fr/example-c.jpg) | 917 | 141 | 1,058 |
| 30 | [`van`](examples/fr/example-f.jpg) | 462 | 108 | 570 |

## Format des annotations

Chaque PNG reçoit la classe de son dossier. Une scène peut produire plusieurs images. Réservez `no_helmet`, `no_mask` et `no_safety_vest` aux zones visibles. Une zone masquée ne prouve pas l’absence de protection.

## Statistiques du jeu de données

La classe la plus fréquente est `person` (13 100 images), la plus rare est `asphalt_paver` (87). Présentez le rappel par classe avec l’exactitude globale.

[Rapport complet](reports/fr/dataset-report.pdf) · [Statistiques](reports/fr/dataset-statistics.pdf) · [Classes](metadata/classes.csv) · [Cooccurrence](metadata/cooccurrence.csv)

### Vue en sept graphiques

![Vue en sept graphiques](charts/fr/dataset-statistics.png)

### Mesures par classe

![Mesures par classe](charts/fr/class-metrics.png)

### Cooccurrence des classes

![Cooccurrence des classes](charts/fr/cooccurrence-counts.png)

Les images sont regroupées par ensemble et empreinte SHA-256 de la source (8 647 groupes). Chaque paire compte une fois par groupe. La diagonale donne les effectifs par classe et la couleur indique la proportion par ligne.

## Galerie

### Personnes, protections et infrastructures

![Gilet, Sans gilet, Sans casque, Masque, Sans masque, Personne](examples/fr/example-b.jpg)

### Travaux routiers et génie civil

![Finisseur, Compacteur, Bouteur, Poteau](examples/fr/example-c.jpg)

### Engins de chantier

![Nacelle, Chariot élévateur, Grue, Sonnette, Chargeuse, Camion malaxeur, Pompe à béton](examples/fr/example-d.jpg)

### Transport et secours

![Fourgon caisse, Camion plateau, Camion de pompiers, Semi-remorque, Pick-up](examples/fr/example-e.jpg)

### Circulation routière

![Vélo, Moto, Bus, Voiture, Fourgonnette](examples/fr/example-f.jpg)

## Qualité et limites

Le petit côté de 9 393 images mesure moins de 32 pixels. Vérifiez leurs étiquettes manuellement et contrôlez qu’aucune scène ne figure dans les deux ensembles avant de publier les résultats.

## Citation

Citez la version utilisée. Le [DOI commun à toutes les versions](https://doi.org/10.5281/zenodo.25780367) identifie le dépôt dans son ensemble. Les exemples ci-dessous citent [la version v1.0.0](https://doi.org/10.5281/zenodo.25780368) du dépôt GitHub archivée sur Zenodo. Si vous avez utilisé le jeu de données complet disponible sur OneDrive, précisez aussi la date du téléchargement dans votre méthodologie. [Métadonnées de citation](./CITATION.cff)

**BibTeX**

```bibtex
@misc{chd_classify_dataset,
  author    = {{yihong1120}},
  title     = {{CHD Classify Dataset}},
  year      = {2026},
  publisher = {Zenodo},
  version   = {v1.0.0},
  doi       = {10.5281/zenodo.25780368},
  url       = {https://doi.org/10.5281/zenodo.25780368}
}
```

**Référence suggérée au format APA**

> yihong1120. (2026). *CHD Classify Dataset* (Version 1.0.0) [GitHub repository archive]. Zenodo. <https://doi.org/10.5281/zenodo.25780368>

Si vous avez également utilisé le [logiciel Construction Hazard Detection](https://github.com/yihong1120/Construction-Hazard-Detection#citation), citez séparément la version utilisée. Le [DOI Zenodo de la version v6.0.0](https://doi.org/10.5281/zenodo.25186297) désigne uniquement le logiciel.

## Sources et licence

Les images PNG proviennent de la collection locale de détection CHD. Le dossier parent indique la classe. Les crédits et licences des images restent à vérifier.

### Licence ouverte

L’équipe publie ses créations sous **[licence Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE)** dans la limite des droits dont elle dispose. Cela couvre la documentation, les étiquettes de classification, les définitions des classes, les graphiques et les rapports concernés dans le dépôt et l’archive.

Vous pouvez partager, adapter et exploiter ces contenus à des fins commerciales. Lors de la diffusion de l’original ou d’une adaptation, citez les auteurs et la source, ajoutez un lien vers la [licence](https://creativecommons.org/licenses/by/4.0/) et indiquez les modifications éventuelles. Consultez le [résumé en français](https://creativecommons.org/licenses/by/4.0/deed.fr).

**Exemple de mention pour un contenu non modifié**

> [CHD Classify Dataset](https://github.com/yihong1120/CHD-Classify-Dataset), yihong1120, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), sans modification.

### Contenus de tiers

La licence CC BY 4.0 du projet exclut les images originales et leurs recadrages, les images de tiers figurant dans les exemples et les rapports, ainsi que les annotations issues des jeux sources. Avant d’utiliser ou de diffuser des fichiers contenant ces éléments, vérifiez les autorisations et les obligations d’attribution applicables.

## Contribuer

Signalez les erreurs dans [Issues](https://github.com/yihong1120/CHD-Classify-Dataset/issues). Précisez la révision, le fichier et la correction proposée. Pour une erreur de classe, indiquez le sous-ensemble et l’identifiant de classe. Pour une source, ajoutez son URL, sa version et sa licence.

[Haut de page](#chd-classify-dataset) · [Classes d’objets](#classes-dobjets) · [Detect](https://github.com/yihong1120/CHD-Detect-Dataset/blob/main/README-fr.md) · [Pose](https://github.com/yihong1120/CHD-Pose-Dataset/blob/main/README-fr.md) · [Segment](https://github.com/yihong1120/CHD-Segment-Dataset/blob/main/README-fr.md) · [OBB](https://github.com/yihong1120/CHD-OBB-Dataset/blob/main/README-fr.md) · [Semantic](https://github.com/yihong1120/CHD-Semantic-Dataset/blob/main/README-fr.md) · [Depth](https://github.com/yihong1120/CHD-Depth-Dataset/blob/main/README-fr.md)
