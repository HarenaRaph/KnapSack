<!--
  MODÈLE DE COMPTE RENDU — Hackathon « Sac à dos 0–1 » (ISPM, Algorithmique avancée)
  1. Copiez ce fichier à la racine du dépôt de votre GROUPE sous le nom README.md.
  2. Remplacez chaque « … » et complétez chaque tableau.
  3. Ne supprimez aucune section : écrivez « Non traité » si besoin.
  4. Les chiffres doivent provenir de vos fichiers CSV, pas d'une estimation.
  Vous pouvez supprimer ce commentaire.
-->

# Sac à dos 0–1 — compte rendu

**Groupe : HAVAR (5 étudiants)** … (5 étudiants au plus) · **Mention et niveau :IMTICIA 4** …

| Membre (NOM, prénom) | Compte GitHub |
|---|---|
|RANDRIAMBELO Harena Raphaël | @HarenaRaph |
|RAKOTONIMANANA Antsa Fenomanitra Patricia | @AntsaRakotonimanana |
|RANAIVOSON Vazon'Ny Onja| @VZNyOnja |
|RANDRIANARIVELO Rico Antonio| @ricoantoniorandrianarivelo|
|RAKOTOSON Tolojanahary Rantoniaina| @Rt-Ranto|
| | |
|---|---|
| **Dépôt** | https://github.com/https://github.com/HarenaRaph/KnapSack/|
| **Adresse renseignée dans le [formulaire de rendu](https://docs.google.com/forms/d/e/1FAIpQLSfdw0EA7a1sWar1eDTjVG7BGPA1To9a1hycb2p0MtQXJVK3vQ/viewform)** | Oui |
| **Date du dernier commit** | 02 Décembre 2026 |

Sujet : [github.com/AndryRAB/hackathon-sac-a-dos](https://github.com/AndryRAB/hackathon-sac-a-dos) · ISPM — [www.ispm-edu.com](https://www.ispm-edu.com)

---

## 0. Reproduire nos résultats

| | |
|---|---|
| **Langage et version** | Python 3.14.3 sur Jupyter notebook |
| **Bibliothèques utilisées** (et pourquoi) | random (générateur pseudo-aléatoire reproductible), math (exponentielle du softmax), json (lecture des instances), csv (export des mesures), matplotlib (courbe de température)|
| **Générateur pseudo-aléatoire** | Module random de Python, initialisé par random.seed(graine) au début de chaque série de tentatives |
| **Graines** |101, 202, 303 |
| **Tentatives par graine et par réglage** |300 |

Commandes pour relancer chaque expérience, depuis la racine du dépôt :

```
…
```

Organisation du dépôt (un mot par fichier ou dossier) :

KnapSack.ipynb                  # code et expériences (toutes les parties)
instances/                      # instances JSON du sujet (cours_3, impossible_3, qualite_6, compromis_10, …)
resultats_compromis_10.csv      # mesures brutes de la partie 3 (une ligne par réglage et par graine)
taux_succes_compromis_10.png    # courbe du taux de succès en fonction de T
README.md                       # ce compte rendu

Format de nos fichiers CSV (`resultats_compromis_10.csv`, séparateur virgule, encodage UTF-8, 21 lignes = 7 réglages × 3 graines) :
 
| Colonne | Sens |
|---|---|
| `Reglage` | nom du réglage : `uniforme`, `glouton`, `softmax_0.05`, `softmax_0.15`, `softmax_0.3`, `softmax_0.7`, `softmax_2` |
| `Type` | `uniforme`, `glouton` ou `softmax` |
| `Temperature` | température T (vide pour l'uniforme, 0 pour le glouton) |
| `Graine` | graine du générateur (101, 202 ou 303) |
| `Tentatives` | nombre de tentatives de la série (300) |
| `Succes` | nombre de tentatives qui ont produit un témoin validé |
| `Taux_pct` | `Succes / Tentatives × 100`, arrondi à 2 décimales |
---

## 1. Partie 1 — valider et construire une tentative uniforme

### Question 1 — à la main, sur `cours_3` (K = 6, V = 10)

| Décision x | Ensemble | Poids emporté Σ wᵢxᵢ | Valeur emportée Σ vᵢxᵢ | Verdict du validateur (et raison) |
|---|---|---|---|---|
| (1, 1, 0) | {A, B} | 4 + 3 = **7** | 7 + 5 = **12** | **Refusé** : poids 7 > 6 |
| (1, 0, 0) | {A} | **4** | **7** | **Refusé** : valeur 7 < 10 |
| (0, 1, 1) | {B, C} | 3 + 3 = **6** | 5 + 5 = **10** | **Accepté** : 6 ≤ 6 et 10 ≥ 10 |
 
**Prédiction** de la probabilité de succès d'une tentative uniforme :
 
Premier tirage : A, B ou C, **1/3** chacun.
 
- A : il ne reste aucun candidat. **Échec.**
- B : seul C tient encore. Il est tiré à coup sûr. **Succès.**
- C : seul B tient encore. **Succès.**
P(succès) = 1/3 × 0 + 1/3 × 1 + 1/3 × 1 = **2/3 ≈ 66,7 %**.
 
Sur 900 tentatives : environ **600 succès** (écart type ≈ 14).

### Questions 2 et 3 — nos choix d'implémentation

- **Représentation :** un objet est un `Item` (nom, poids, valeur). Une décision est une liste de 0 et de 1. Un témoin est la liste des indices emportés.
- **Ordre de `valider` :**
  1. indices entiers entre 0 et n − 1,
  2. pas de doublon,
  3. poids ≤ K,
  4. valeur ≥ V.
  Elle renvoie `True` ou `False`.
- **Tentative :**
  1. On part du sac vide.
  2. À chaque étape, on teste d'abord la cible.
  3. On liste les candidats (xⱼ = 0 et wⱼ + poids courant ≤ K).
  4. Liste vide : on renvoie `None`.
  5. Sinon, on tire un objet et on l'ajoute.
  6. Cible atteinte : `valider` contrôle le témoin avant de le renvoyer.

### Premier contrôle

| Instance | Graine | Tentatives | Succès | Taux |
|---|---|---|---|---|
| `cours_3` | 101 | 300 | 196 | 65,33 % |
| `cours_3` | 202 | 300 | 198 | 66,00 % |
| `cours_3` | 303 | 300 | 201 | 67,00 % |
| **Total** | | **900** | **595** | **66,11 %** |
 
Écart entre notre prédiction et notre mesure, et explication :
 
Prédit : **600** succès (66,67 %). Mesuré : **595** (66,11 %). Écart : **5** succès, bien sous l'écart type (≈ **14**). C'est du hasard. La prédiction est confirmée.
 
Notre solveur à budget (budget **300**, graine 101) :
 
| Instance | Réponse | Témoin | Tentatives utilisées |
|---|---|---|---|
| `cours_3` | OUI | [1, 2] (B et C) | **1** |
| `impossible_3` (V = 11) | INCONNU | aucun | **300** |
 

…

**Pourquoi le solveur renvoie-t-il `INCONNU` quand toutes les tentatives échouent ? Que peut-on conclure, et que ne peut-on pas conclure ?**

Un OUI est sûr : le témoin est vérifié. Un échec ne prouve rien : la recherche est aléatoire.
 
- **On peut conclure :** soit une solution existe (OUI), soit on n'en a pas trouvé avec ce budget.
- **On ne peut pas conclure :** « il n'y a pas de solution ».
Pour `impossible_3`, INCONNU est la bonne réponse (maximum **10** < 11). Mais le solveur ne peut pas le prouver.

## 2. Partie 2 — du score au tirage

### `qualite_6` : prévision AVANT exécution

Densités : gros objet **19/9 ≈ 2,11**, petits objets **5/2 = 2,5**. Seule solution : les 5 petits (poids 10, valeur 25).
 
- **Glouton par valeur :** premier choix = le gros objet (19 > 5). Poids 9, aucun petit ne tient (11 > 10). Valeur 19 < 25. **0 % attendu.**
- **Glouton par densité :** premier choix = un petit (2,5 > 2,11). Le gros ne tient plus. Le sac se remplit avec 5 petits. **100 % attendu.**

### Question 4 — notre tirage pondéré

Comment nous calculons les probabilités, le cumul et le cas où les arrondis empêchent tout dépassement :

- **Scores :** normalisés (min-max) **une fois par instance**. Si tous sont égaux, ils valent 1.
- **Probabilités :** m = score max des candidats, aᵢ = exp((qᵢ − m)/T), Pᵢ = aᵢ / Σ aⱼ.
- **T = 0 :** poids 1 pour les scores maximaux, 0 sinon (tirage uniforme parmi les ex æquo).
- **Cumul :** un seul `u = random.random()` par choix. On renvoie le premier candidat dont le cumul dépasse **strictement** u. Si les arrondis empêchent tout dépassement, on renvoie le dernier candidat.

### Question 5 — calcul à la main (`cours_3`, densités brutes, T = 0,10)

| Objet | Densité qᵢ | aᵢ | Pᵢ | Cumul |
|---|---|---|---|---|
| A | 7/4 = 1,75 | 1 | **0,5350** | 0,5350 |
| B | 5/3 ≈ 1,6667 | exp(−0,8333) ≈ 0,4346 | **0,2325** | 0,7675 |
| C | 5/3 ≈ 1,6667 | exp(−0,8333) ≈ 0,4346 | **0,2325** | 1,0000 |
 
Somme des probabilités : **1** (Σ aⱼ ≈ 1,8692). Objet tiré pour u = 0,60 : **B** (0,5350 ≤ 0,60 < 0,7675).


### Question 6 — vérification et mesures

Tirage pondéré sur une liste fixe (`cours_3`, T = 0,10, **100 000** tirages, graine 101) :
 
| Objet | Probabilité attendue | Fréquence observée |
|---|---|---|
| A | 0,5350 | 0,5323 |
| B | 0,2325 | 0,2349 |
| C | 0,2325 | 0,2329 |
 
Mesures sur `qualite_6` (scores normalisés, 3 graines × 300 tentatives) :
 
| Politique | Succès / tentatives | Taux |
|---|---|---|
| Uniforme | 751/900 | **83,44 %** |
| Glouton par valeur | 0/900 | **0,00 %** |
| Glouton par densité | 900/900 | **100,00 %** |
 
Les gloutons se sont-ils comportés comme prévu ? Comparaison des deux qualités :
 
Oui. **0 %** et **100 %**, comme prévu. L'uniforme fait **83,44 %** (théorie : 5/6 ≈ 83,33 %).
 
La valeur est un mauvais score ici : le gros objet occupe presque tout le sac. La densité mesure la valeur par unité de poids. C'est le bon critère.

## 3. Partie 3 — trouver un réglage et le justifier

Seule la paire {B, C} réussit (poids 6, valeur 10). Scores normalisés : A = **1**, B = C = **16/17 ≈ 0,94**, chaque D = **0**.
 
- **Presque toujours le plus grand score (T → 0) :** A est tiré en premier. Il pèse 4. Aucun objet de poids 3 ne tient plus. Valeur 7 < 10. Taux proche de **0 %**.
- **Presque équiprobables (T grand) :** on retombe sur l'uniforme. B ou C d'abord (**2/10**), puis l'autre (**1/8**). Soit **2,5 %**.

### Question 7 — mesures (graines 101, 202, 303 ; 300 tentatives par graine)


| Réglage | Succès / tentatives (total des 3 graines) | Taux |
|---|---|---|---|
| Uniforme | 19/900 | **2,11 %** | 
| Glouton par densité (T = 0) | 0/900 | **0,00 %** | 
| T = 0,05 | 341/900 | **37,89 %** | 
| T = 0,15 | 503/900 | **55,89 %** | 
| T = 0,30 | 390/900 | **43,33 %** | 
| T = 0,70 | 121/900 | **13,44 %** | 
| T = 2 | 42/900 | **4,67 %** | 
 
### Question 8 — courbe et analyse

![Taux de succès en fonction de T](taux_succes_compromis_10.png)
 
**Meilleur réglage essayé :** softmax à **T = 0,15**, avec **503/900 = 55,89 %**.
 
**Explication de sa position** (rôle du premier choix, objets encore admissibles au deuxième tirage) :
 
Pour réussir : B ou C d'abord, puis l'autre.
 
- **Premier choix :**
  - T = 0,05 : A est tiré **≈ 62 %** du temps. Il bloque le sac.
  - T = 0,15 : A tombe à **≈ 42 %**. B ou C font **≈ 57 %**. Les 7 D font **≈ 0,4 %** à eux tous.
  - T plus grand : les D reviennent dans le jeu. Le taux chute.
- **Deuxième tirage :** après B, A ne tient plus. Restent C et les 7 D.
  - T = 0,15 : C est tiré à **≈ 98,7 %**.
  - T = 2 : poids presque égaux. C a **≈ 1 chance sur 8**.
- **Conclusion :** T = 0,15 est un compromis. Assez bas pour retrouver C au second tirage. Assez haut pour ne pas être piégé par A.


## 4. Approfondissement (facultatif)

Tableau ou fichier CSV de référence : …

1. Deux cibles sur la même instance : …
2. Les trois tailles à fraction d'optimum fixée : …
3. Comparaison des deux familles : …
4. Effet de la taille, conclusion : …
5. Comment interpréter un taux mesuré de 0 % : …

---

## 5. Lien avec l'IA

En deux phrases : quelle partie du tirage serait réutilisable pour choisir le prochain token d'un modèle de langage, et d'où proviendraient alors les scores ?

…
Non Traité
---

## 6. Conclusion

Sur `compromis_10` (3 graines × 300 tentatives), la meilleure stratégie est le softmax à **T = 0,15** :
 
- **55,89 %** (503/900),
- contre **2,11 %** pour l'uniforme,
- et **0 %** pour le glouton par densité.
Pourquoi :
 
- Le glouton tire A en premier. Le sac est bloqué.
- L'uniforme dilue le tirage : **2,5 %** en théorie.
- T = 0,15 guide le premier choix (B ou C devant les D) sans fermer la porte (A n'est pas tiré à coup sûr).
La courbe est en cloche : **37,89 %** (T = 0,05), **55,89 %** (0,15), **43,33 %** (0,30), **13,44 %** (0,70), **4,67 %** (2).
 
Sur `qualite_6` : glouton par densité **100 %**, glouton par valeur **0 %**. Un score ne sert que s'il suit la contrainte de capacité.
 
Limite : deux instances seulement. Rien ne prouve qu'un T intermédiaire gagne partout. Incertitude : environ **±3 points** autour de 50 %.

## 7. Transparence sur l'usage de l'IA

> Les outils d'IA sont **autorisés**, à condition d'être **déclarés ici en totalité**. Un usage non déclaré est sanctionné. Une déclaration honnête n'est jamais pénalisée en elle-même. Chaque membre doit pouvoir expliquer à l'oral tout le code rendu, y compris celui produit avec une IA.

Cochez une case :

- [ ] Aucun membre du groupe n'a utilisé d'outil d'IA pour ce hackathon.
- [X] Un ou plusieurs membres ont utilisé des outils d'IA, détaillés ci-dessous.

### Outils utilisés

| Membre | Outil (nom, version ou modèle) | Usage | Parties concernées |
|---|---|---|---|
| 1| Claude (Anthropic), modèle : Sonnet 5.5 | Déboguer, refactoriser , écrire les tableaux du README | Syntaxe pour `exporter_csv` et courbe,|
| 2| Deepseek, modèle : v4.1 Flash | Déboguer,| Syntaxe python|Compréhension du sujet



### Principales invites (prompts)

Copiez les invites les plus importantes, telles qu'elles ont été écrites, en indiquant le membre concerné. Ajoutez le lien de partage de la conversation si l'outil le permet.

1 |  Membre 1|le csv ne respecte pas les cellules et affiche encore ces ";" | https://claude.ai/share/cfc4e48d-4c52-43d0-96a0-e6e51e2a269
2.| Membre 1 |Comment importer un fichier json dans un dossier instances| https://chat.deepseek.com/share/1aixxnsr8dchy122zm

### Ce que nous avons fait des réponses

| Partie | Repris tel quel | Modifié (comment, pourquoi) | Rejeté (pourquoi) |
|---|---|---|---|
| Export CSV | structure de `exporter_csv` | séparateur `;` remplacé par la virgule | format décimal à virgule |
| Courbe | tableau agrégé, meilleur réglage entouré | variable `softmax` renommée `points` (elle écrasait la fonction) | — |

### Comment nous avons vérifié

- Exécution complète du notebook dans l'ordre.
- Comparaison des mesures avec la théorie : **2/3** (`cours_3`), **5/6** (`qualite_6`),

Erreurs repérées dans des réponses de l'IA :
 
- Deux fichiers produits au lieu de quatre blocs.
- Variable `softmax` écrasée dans la cellule du graphique (`TypeError`).
- Premier CSV encore en `;`.




## 8. Répartition du travail

| Membre | Contributions principales (parties, fichiers, fonctions) |
|---|---|
| Antsa | classes de bases, fonction valider et vérifier témoin |
| Harena | fonction traitement fichier json, choisir et  tentative  taux_succès, courbe,... |
| Rico | solveur à budget, qualités: génération des données csv |
| Ranto | tirage pondere, fonction export csv, courbe et enregistrement csv |
| Vazo | application des fonctions sur les fichiers json, courbe graphique |

---

## 9. Autres aides

Personnes consultées hors du groupe, sites, documentation, livres :

W3School
…

---

Nous certifions que ce compte rendu décrit fidèlement le travail du groupe, que la section 7 est complète et que chacun de nous peut expliquer tout le code rendu.

| Membre | Date |
|---|---|
| Antsa | 02 Décembre 2026 |
| Harena | 02 Décembre 2026 |
| Rico | 02 Décembre 2026 |
| Vazo | 02 Décembre 2026 |
| Ranto | 02 Décembre 2026 |
