# VERDICT — en une page

*Ce dépôt mesure une seule chose : un modèle qui **naît vide** apprend-il à dire
« je ne sais pas » — et à quoi sert la mémoire collective (le miel) quand il sait ?*

---

## 1. Ce qui est MESURÉ (et ne bougera pas)

| # | Question posée AVANT le run | Réponse | Chiffre |
|---|---|---|---|
| **1** | La calibration émerge-t-elle sans supervision de confiance ? | **OUI** | ECE 0.038 → 0.022 pendant que acc 0.511 → 0.595 (graine unique — indicatif) |
| **1 bis** | Le miel porte-t-il du signal ? | **OUI**, sur un neuf gelé | +0.37 à +0.48 (souple), 10 graines, 3 niches |
| **1 bis** | …mais le gain tient-il sur du vraiment neuf ? | **NON** — surtout du vu | vu : .50–.81 · non-vu : .03–.53, jusqu'à +0.015 |
| **2 (B)** | Le miel **consulté** sur un compétent ? | **+0.31 à +0.43** sur les angles morts | 3 niches, IC > 0, compute ET step |
| **2 (A)** | Le miel **cuit dans les poids** ? | **NUIT** à sa propre niche | −0.036 / −0.007 / −0.034 (step), IC < 0 partout, 30 graines |

**La phrase** : *l'épisodique se consulte, le générique ne se cuit pas.*

---

## 2. Ce qui est SOLIDE

- Le sens de **(B) transfert > 0** : stable aux deux budgets (+0.32 / +0.32 / +0.43),
  trois niches indépendantes, IC tous > 0.
- Le sens de **(A) essence < 0** : tient à pas égal (step-matched), 30 graines,
  IC tous < 0 — ce n'est donc **pas** l'artefact du déficit de pas (qui ne gonflait
  que la magnitude sur n1/n2 ; n0 identique à l'octet).
- Le levier a bien **fonctionné** (P6 = 44,6 / 25,0 / 34,5 %) : le négatif n'est pas mécanique.
- La **décomposition vu / non-vu** du test de vie : l'effet du miel est massivement
  porté par les contextes déjà vus.

## 3. Ce qui est OUVERT (dit d'avance, pas caché)

- **Phase 1 : une seule graine** → courbe indicative, pas publiable.
  Publication = 5 graines + bande de variance.
- **S = 10 graines** (plancher du protocole) → verdict directionnel ; la largeur par
  bloc n'est pas garantie (n_requis > 10 sur 13 blocs au test de vie).
- **Base du test de vie** : à la chance (gel). « Miel utile » = « bat un neuf au hasard ».
- **Chevauchement du probe** : 59,1 % (upper bound, histogramme de caractères).
- **Phase 3** (miel bigramme, n-grammes, vec IDF, hashing) : **non testée**.
  Aucun chiffre d'utilité sans nouveau probe scellé + 2×2 + S graines.

## 4. Ce que ça change (le cas échéant)

Ce banc ne mesure **pas** un LLM. Il mesure une question plus nette : *une confiance
bien calibrée peut-elle émerger d'une boucle à feedback brut, et une mémoire
collective doit-elle être **consultée** ou **fondue** ?*

Les deux réponses se résument à une règle de conception, tenue par la mesure :
**la mémoire épisodique se consulte, elle ne s'entraîne pas dans les poids.**

---

*Détail : `RAPPORT_TEST_DE_VIE.md` (v2) · `RAPPORT_PHASE2.md` · `GLOSSAIRE.md`.
Recettes : `PROTOCOLE.md`, `PROTOCOLE_PHASE2.md`, `SPEC_ECHANGE.md`.
Chiffres bruts : `resultats/`, `rapport_p2_*.json`, `rapport_reel.json`.*
