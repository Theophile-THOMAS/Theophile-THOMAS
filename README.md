# Théophile Thomas

Élève ingénieur en M2, spécialisé en machine learning, deep learning et bioinformatique.
Double diplôme **IODAA** (AgroParisTech) et **BIBS-IA** (Université Paris-Saclay).

## Projets

**[Projet fil rouge : phénotype tumoral au scanner](https://github.com/melina64160/Projet_analyse_scanner)** · sujet proposé par Gustave Roussy · en cours (nov. 2026 – fév. 2027)
Prédire l'évolution des métastases de mélanome entre deux scanners à partir de leurs caractéristiques d'image (radiomique), sur 300 patients et 7 182 lésions segmentées (jeu Longitudinal-CT).
- Démarche : radiomique (PyRadiomics, auto-encodeur 3D), modèles de complexité croissante (ML classique, MLP, Transformer), explicabilité (SHAP).
- Ma contribution à ce stade (fin novembre) : le notebook d'exploration (inventaire des données, lecture des NIfTI, résolution et unités Hounsfield, visualisation des lésions en trois plans).

**[Repro-hack](https://github.com/tristanlrt/repro_hack)** · projet de groupe (4 personnes)
Reproduction de deux études RNA-seq publiées, avec des workflows Snakemake conteneurisés.
- *T. gondii*, cerveau de souris (Hu et al. 2020) : j'ai ajouté l'analyse DESeq2 et la Fig. 2B (Venn à 4 ensembles), et fait tourner le génome complet sur une VM IFB. On retrouve les chiffres de l'article à 1–2 % près.
- *S. aureus* persisters (Peyrusson et al. 2020) : PCA, volcano plot, et deux gènes clés (serS, thrS) que l'article ne nommait pas.

## Publication

Blight O., **Thomas T.**, Jourdan H., Bichaton J.-Y., Colindre L., Galkowski C. (2024). [Detection and early impacts of France's first established population of the little fire ant, *Wasmannia auropunctata*](https://doi.org/10.1007/s10530-023-03218-w). *Biological Invasions*, 26(3), 627–631.
J'ai découvert cette population, la première détectée en France métropolitaine pour cette fourmi invasive ; l'article décrit sa détection et ses premiers effets sur les fourmis locales.
