# GLOSSAIRE — le langage de la ruche

Tous les termes employés dans les protocoles et les rapports, rangés par famille.
Un terme = une définition + sa forme chiffrée quand elle existe dans ce dépôt.

---

## 1. Le banc de calibration (Phase 1)

- **ECE** — *Expected Calibration Error*. L'écart moyen entre la confiance déclarée
  et l'accuracy réelle, sur 10 bins. C'est **le critère**, pas l'accuracy.
  Ici : bras A 0.038 (20k) → 0.022 (50k).
- **Bras A (bébé)** — 1 pas de SGD par interaction, feedback 0/1 brut, mémoire kNN externe ;
  confiance = max du softmax **brut**, aucune tête supervisée.
- **Bras B (supervisé)** — entraînement batch hors ligne sur les mêmes items, puis figé ;
  confiance par **temperature scaling** appris sur un split de calibration.
- **Bras C (contrôle)** — aucun apprentissage, confiance fixe 0.5 (ECE ~0.47).
- **Risk–coverage / AURC** — balayage d'un seuil τ sur la confiance : on regarde
  l'erreur parmi les items « couverts » (confiance ≥ τ) et la proportion couverte.
- **« le monde revient »** — levier validé : un pool **fini** d'items qui repasse.
  C'est lui qui fait descendre l'ECE sans supervision de confiance.

## 2. Les entités

- **bébé** — modèle qui **naît vide** : poids aléatoires, zéro pré-entraînement,
  alphabet de caractères appris par la boucle, aucune phrase humaine pré-importée.
- **abeille** — une instance du bébé (un run, une graine).
- **ruche** — l'ensemble des abeilles + la mémoire collective (le miel).
- **génome** — ce qui est partagé par tous les fragments : ce code, l'architecture
  (nv = 39), le held-out figé, `seed_init` et `code_sha`.
- **fragment** — instance autonome qui apprend en continu (local, ou runner GitHub Actions).
- **nectar** — journal brut des lignes apprises par les abeilles
  (`bebe/nectar.py`, `resultats/nectar_lignes.jsonl` dans `ehwaza/bebe-ia`).
- **miel** — *fold* du nectar des 3 abeilles en une seule mémoire (`charger_miel.py`) :
  union des clés, somme des compteurs, plafond par abeille, **consult à k = 5**.
  Sortie figée : `miel_phase1.npz` (1925 clés, Σn = 260 392).
- **held-out** — jeu de mesure **commun et figé** (5 000 items, graine `seed_eval`).
  Toute fusion l'exige.
- **probe** — jeu d'évaluation **scellé avant tout run** (sha256 publié dans le rapport).
  `probe_vie.npz` (graine 20261004, n = 2000) · `probe_phase2.npz` (graine 20261005, n = 2000).

## 3. Les niches (les règles du générateur)

- **n0 « rep »** — répétition.
- **n1 « arith | miroir »** — arithmétique, miroir.
- **n2 « saut | rnd »** — saut d'indice, séquences aléatoires pures.
  Les séquences **rnd** n'ont AUCUNE réponse : la confiance honnête y est basse.
- **essence** — les règles de la **propre** niche de l'abeille.
- **transfert** — les règles des **autres** niches (ses angles morts).
- **vu / non-vu** — le contexte d'un item du probe a-t-il déjà été vu par les abeilles ?
  (59,1 % vu pour le probe de vie — chevauchement par histogramme de caractères = upper bound.)
- **neuf gelé** — abeille **jamais entraînée** (poids à l'init) : on mesure le miel seul.
- **base compétente** — abeille entraînée, accuracy ~0.6–0.7 (Phase 2).

## 4. Les mécanismes (les leviers testés)

- **consult** — au moment de répondre, la mémoire kNN répond `sk` (score du majoritaire)
  et `maj` (le caractère majoritaire). **k = 5** (erratum v1 → v2 : k = 39 était un défaut).
- **β = 0.5** — poids du miel dans le mode souple : `p = (1−β)·p_modele + β·p_knn`.
  **Figé avant tout résultat**, aucun sweep.
- **mode SOUPLE** — mélange pondéré (verdict primaire du test de vie).
- **mode DUR** — `sk > 0.5` → `pred = maj`, `conf = sk`. Plus précis, couvre moins.
- **cible-miel (knob-free)** — pour un item entraîné : si `sk > 0.5`,
  `target = sk·onehot(maj) + (1−sk)·onehot(y)` ; sinon `onehot(y)`.
  Seul coefficient : `sk` lui-même ; le seuil 0.5 vient déjà du mode DUR.
- **T_nu / T_miel** — entraînement à cibles one-hot (nu) ou modulées par le miel.
- **E0 / E1 / E2 / E3** — les 4 cellules appariées du 2×2 de Phase 2 :
  E0 (nu, éval sans miel) · E1 (nu, éval avec miel) · E2 (cible-miel, éval sans) ·
  E3 (cible-miel, éval avec).
- **(B) = E1 − E0** — valeur **d'inférence** du miel (poids identiques, miel consulté à l'éval).
- **(A) = E2 − E0** — effet **pur des poids** (le miel « cuit » dans les poids).
- **P6** — taux d'activation de la cible-miel (un non-usage rendrait un nul de (A) mécanique) :
  44,6 / 25,0 / 34,5 % (step) — le levier s'est déclenché.

## 5. Le protocole (les règles de preuve)

- **écrit d'avance** — protocole figé AVANT de voir la courbe ; on ne le réécrit pas après.
- **scellé** — probe hashé (sha256) et publié avant tout tirage ; toute déviation = nouvelle version datée.
- **appariement strict** — même graine d'init, même ordre de données, **seul** le levier change.
- **compute-matched** — même budget machine ; **step-matched** — même nombre de pas (n = 50 000).
- **IC95** — intervalle de confiance bootstrap, 2000 rééchantillons par graine, graine 5.
  Un IC qui croise 0 = non concluant, on l'écrit.
- **S = 10** — 10 graines (plancher du protocole) → verdict **directionnel**, largeur par bloc ;
  δ = 0.02 **non promis**.
- **chance (base)** — 1/39 = 0.026 (39 caractères possibles).
- **erratum** — correction datée d'un défaut mesuré, conservée dans le rapport (v1 → v2, k = 39 → k = 5).

---

*Voir `PROTOCOLE.md`, `PROTOCOLE_PHASE2.md`, `SPEC_ECHANGE.md`, `RAPPORT_TEST_DE_VIE.md`, `RAPPORT_PHASE2.md`.*
