# Émissions de CO₂, développement économique et énergies renouvelables

**Équipe :** Roua Cherni, Amir Meraka · Statistiques exploratoires · 17 décembre 2026

**Jeu de données :** `co2_energie` ([Fiche du jeu](catalogue/co2_energie/FICHE.md))

## Question

Ce projet étudie les différences d'émissions de CO₂ par habitant entre les pays du monde en 2022, à travers trois questions :

1. Les pays ayant un PIB par habitant élevé émettent-ils davantage de CO₂ par habitant ?
2. Les émissions de CO₂ par habitant diffèrent-elles selon les régions du monde ?
3. La part des énergies renouvelables dans la production électrique est-elle associée aux émissions de CO₂ par habitant ?

Une analyse complémentaire étudie l'évolution des émissions entre 1990 et 2024.

## Jeu de données

Les données proviennent d'Our World in Data (OWID), sous licence CC BY 4.0, et comprennent initialement 7 805 lignes et 19 variables, chaque ligne représentant un pays pour une année.

Après préparation et sélection de l'année 2022, nous conservons 222 pays et territoires. L'analyse temporelle complémentaire repose sur un panel constant de 213 pays et territoires entre 1990 et 2024.

## Reproduire l'analyse

```bash
git clone https://github.com/Amir239278/stats-exploratoires-Cherni-Meraka.git
cd stats-exploratoires-Cherni-Meraka
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

1. **PIB et émissions de CO₂ :** une association positive et forte est observée (Spearman ρ = 0,897, n = 164). Les émissions médianes passent de 0,32 à 7,48 t/hab entre les quarts de PIB les plus faibles et les plus élevés.

2. **Différences régionales :** les émissions médianes atteignent 5,59 t/hab en Europe contre 0,50 t/hab en Afrique. Le test de Kruskal-Wallis met en évidence des différences globales significatives (H = 81,113 ; p = 1,01 × 10⁻¹⁶ ; ε² = 0,374).

3. **Énergies renouvelables :** la part des renouvelables dans la production électrique présente une association négative faible, mais statistiquement significative, avec les émissions de CO₂ par habitant (Spearman ρ = −0,291 ; p = 2,33 × 10⁻⁵ ; n = 205).

![PIB par habitant et émissions de CO₂ en 2022](figures/pib_co2.png)

**Lecture de la figure :** Les émissions de CO₂ par habitant tendent à augmenter avec le PIB par habitant, malgré une dispersion importante chez les pays les plus riches. Cette association ne démontre pas une relation causale.

## Limites

- Les données manquantes, notamment pour le PIB, peuvent introduire un biais de sélection.
- Les associations observées ne permettent pas d'établir des relations causales.
- Certains facteurs, comme le climat, l'industrie et les transports, ne sont pas directement pris en compte.
- Chaque pays possède le même poids dans l'analyse, indépendamment de sa population. L'indépendance statistique des observations reste également discutable.

## Répartition du travail

| Membre | Contributions |
|---|---|
| Amir Meraka | Parties 0, 1 et 2 : présentation, préparation des données et analyse des variables quantitatives. |
| Roua Cherni | Parties 3, 4 et 5 : variables qualitatives, croisements, tests statistiques et bonus. |
| Ensemble | Partie 6 : conclusion et limites, rédaction du README et relecture finale. |

## Usage de l'IA

**Roua Cherni :** ChatGPT (OpenAI) a été utilisé pour accompagner l'adaptation et la vérification du code Python, comprendre les méthodes statistiques et corriger ou reformuler les interprétations des parties 3 à 6. Les cellules ont été exécutées et les résultats analysés par l'étudiante, qui a rédigé ses interprétations initiales avant leur correction.

**Amir Meraka :** Claude (Anthropic), pour comprendre des notions (Q-Q plot, choix des tests), corriger des erreurs de code et vérifier des chiffres. Pour les parties 0 à 2, j'ai répondu aux questions de lecture (constats et choix) et Claude a mis ces réponses en phrases, que j'ai relues et validées.

## Sources

- Données : Our World in Data. *CO₂ and Greenhouse Gas Emissions dataset* et *Energy dataset*. https://github.com/owid/co2-data ; https://github.com/owid/energy-data. Licence CC BY 4.0.
- Supports pédagogiques : cours de statistiques exploratoires, séances 1 et 2.
- Code : notebook modèle fourni par l'enseignant, adapté au jeu de données étudié avec l'assistance mentionnée ci-dessus.