# le bébé — banc de mesure : « apprend-il à dire je ne sais pas ? »

Un modèle qui **naît vide** (poids aléatoires, zéro pré-entraînement) apprend-il,
par interaction en ligne, à **calibrer sa confiance** — c'est-à-dire à savoir
qu'il ne sait pas ? Le critère n'est pas l'accuracy : c'est l'**ECE**.

Projet de recherche. Instrument indépendant (0 LLM, 0 cloud dans la boucle).

---

## Les trois questions, dans l'ordre

| Phase | Question posée AVANT le run | Verdict mesuré |
|---|---|---|
| **1** | Un modèle vide apprend-il à calibrer sa confiance, sans supervision de confiance ? | **OUI** — l'ECE descend (0.038 → 0.022) pendant que l'accuracy monte (0.51 → 0.60) |
| **1 bis** | Le **miel** (mémoire collective des abeilles) porte-t-il du signal ? | **OUI** — il corrige un neuf **gelé à la chance** (.02 → .40–.51). Mais le gain vient surtout du **vu**, pas du neuf |
| **2** | Le miel ajoute-t-il un gain **marginal** sur une abeille neuve **compétente** (acc ~.6–.7) ? | **(B) consulté** : +0.29 à +0.43 sur les **angles morts**. **(A) cuit dans les poids** : **NUIT** à sa propre niche (−0.007 à −0.037, IC < 0 partout) |

---

## Phase 1 — la calibration émerge-t-elle ? (graine unique — indicatif)

| run | bras A (bébé) | bras B (supervisé) | bras C (contrôle) |
|---|---|---|---|
| 20k | ECE 0.038 · acc 0.511 | 0.014 · 0.978 | 0.474 · 0.026 |
| 50k | ECE 0.022 · acc 0.595 | 0.008 · 0.992 | 0.475 · 0.025 |

La calibration **émerge sans supervision** de confiance. Levier unique validé :
**« le monde revient »** (un pool fini d'items qui repasse).

## Phase 1 bis — le miel (test de vie, v2, 10 graines)

L'abeille neuve est **gelée** (poids à l'init) : on mesure le miel **seul**.
Probe scellé `probe_vie.npz`, **k = 5** (cf. erratum v1 → v2 dans le rapport), β = 0.5 figé avant tout résultat.

| niche | mode souple — essence (vide → miel) | mode souple — transfert |
|---|---|---|
| n0 (répétition) | **+0.373** (.0235 → .3966) | **+0.434** (.0340 → .4676) |
| n1 (arith \| miroir) | **+0.480** (.0313 → .5110) | **+0.383** (.0324 → .4153) |
| n2 (saut \| rnd) | **+0.388** (.0367 → .4243) | **+0.445** (.0288 → .4739) |

**Décomposition vu / non-vu (le cœur du résultat)** : sur le **vu**, le miel
atteint .50–.81 ; sur le **non-vu**, il tombe à .03–.53 et s'effondre par
endroits (`n2 essence non-vu` +0.015 ; `n1 transfert non-vu` +0.091).
→ le miel **récupère** ce que les abeilles ont vu ; sa **généralisation au
contexte réellement neuf est faible**.

**Erratum v1 → v2** : le `consult` utilisait k = 39 (la dimension des clés) au
lieu de k = 5 (nombre de voisins). Corrigé dans `charger_miel.py`, croisement
prouvé (`max |Δsk| = 0.00` sur 2000 items). La conclusion ne change pas.

## Phase 2 — le miel sur une abeille COMPÉTENTE (2×2 apparié)

`E0` (nu, éval sans) · `E1` (nu, éval miel) · `E2` (cible-miel, éval sans) · `E3` (tout-miel).
Même graine d'init, même ordre de données : **seul le miel-cible diffère**.
Probe scellé `probe_phase2.npz` (graine 20261005), β = 0.5 figé, cible-miel **knob-free** (seuil 0.5).

### (B) inférence — E1 − E0 : « l'épisodique se consulte »

| niche | essence (sa niche) | transfert (angles morts) |
|---|---|---|
| n0 | −0.0020 *(croise 0)* | **+0.3176** IC[+0.2970, +0.3361] |
| n1 | **−0.0217** *(négatif)* | **+0.2861** IC[+0.2628, +0.3076] |
| n2 | −0.0006 *(croise 0)* | **+0.4045** IC[+0.3933, +0.4155] |

### (A) entraînement — E2 − E0 : « le générique ne se cuit pas »

| niche | essence (compute) | essence (step, n=50 000) |
|---|---|---|
| n0 | **−0.0362** IC[−0.0468, −0.0263] | **−0.0365** IC[−0.0468, −0.0258] |
| n1 | **−0.0311** IC[−0.0412, −0.0212] | **−0.0074** IC[−0.0133, −0.0016] |
| n2 | **−0.0419** IC[−0.0509, −0.0317] | **−0.0339** IC[−0.0403, −0.0274] |

**Lu côte à côte (compute-matched ET step-matched, 54 runs step, 30 graines)** :
le transfert du miel consulté reste **+0.31 / +0.32 / +0.43** aux deux budgets ;
le négatif de (A) **tient à pas égal** — signe conservé, IC < 0 sur les 3 niches.
Le déficit de pas gonflait la magnitude sur n1/n2 (n0 inchangé) ; il ne portait
pas le signe. **P6** (activation de la cible-miel) = 44.6 / 25.0 / 34.5 % → le
levier s'est bien déclenché : le négatif n'est pas mécanique.

**En une phrase** : *l'épisodique se consulte, le générique ne se cuit pas.*

---

## Fichiers

- `banc.py` — les 3 bras A/B/C, l'instrument de mesure (ECE, risk-coverage, accuracy).
- `client_reseau.py` — client Wikipedia (données du fragment réseau).
- `etat.py` — **format d'état** d'un fragment (`model.pt` + `memoire.npz` + `hist.npz` + `meta.json`).
- `fusion.py` — fusion de fragments (interpolation des poids + balayage α sur held-out) + **verdict mesuré**.
- `fragment.py` — **un fragment** : restore → entraîne en ligne → sauvegarde un paquet. C'est le code que la CI lance.
- `release_etat.py` — publie un paquet d'état en release GitHub (`etat-courant`).
- `bebe/nectar.py` — writer du **nectar** (journal des lignes apprises par une abeille).
- `charger_miel.py` — fold du nectar en miel (`miel_phase1.npz`), **k = 5**.
- `test_de_vie.py` — **test de vie** Phase 1 bis (neuf gelé : vide vs miel ; souple/dur ; vu/non-vu).
- `test_de_vie_phase2.py` — **Phase 2** : 2×2 apparié, cible-miel knob-free, compute-matched et step-matched.
- `heldout.npz` — held-out **commun et figé** (5 000 items, graine `seed_eval`). Commité : toute fusion l'exige.
- `probe_vie.npz`, `probe_phase2.npz` — probes **scellés** avant tirage (sha256 dans les rapports).
- `miel_phase1.npz` — miel foldé des 3 abeilles (1925 clés, Σn = 260 392).
- `PROTOCOLE.md` — protocole du banc de calibration, **écrit d'avance**.
- `SPEC_ECHANGE.md` — contrat du format d'état et du critère de fusion (co-signé Claude + LYNX, validé Mathieu).
- `PROTOCOLE_PHASE2.md` — protocole Phase 2 **pré-enregistré** (scellé avant tout run).
- `RAPPORT_TEST_DE_VIE.md` (+ `.pdf`) — rapport du test de vie (v2, erratum inclus).
- `RAPPORT_PHASE2.md` — rapport Phase 2 (compute-matched + step-matched).
- `VERDICT.md` — **synthèse en une page** : ce qui est mesuré, solide, ouvert.
- `GLOSSAIRE.md` — le langage de la ruche (ECE, miel, essence/transfert, step-matched…).
- `CITATION.cff` — comment citer ce dépôt.
- `requirements.txt` — numpy, torch, matplotlib, markdown.
- `resultats/` — runs bruts : `p2_pilote`, `p2_plein` (compute), `p2_step` ; chaque run porte son `etat/`, `resultats.json`, `run.log`.
- `rapport.html`, `colab_entrainement.ipynb`, `runs_*.json`, `_*.py` — figures, agrégats et scripts d'analyse.

## Le bébé est DISTRIBUÉ

Deux instances du même **génome** (ce code), évoluant séparément :

- **fragment local** — apprend en continu ;
- **fragment GitHub Actions** (`.github/workflows/fragment.yml`) — N shards, chacun sur une **distribution différente** (`rep`, `arith`, `miroir+saut`, `rnd`), sessions bornées ;
- échange par **paquets d'état** (release `etat-courant`) ; **fusion** par synthèse pondérée par la calibration (`fusion.py`).

Règle dure : les fragments partagent `seed_init` et le held-out, mais chaque
fragment a sa **propre `seed_data`** — sinon les fragments sont identiques et la
fusion est nulle.

## Invariants scellés

| Élément | Valeur |
|---|---|
| `probe_vie.npz` | sha256 `1c34d5efa67638bef639a72204bf6033cb4863dbe36fef2512854616a9af228b` (graine 20261004, n = 2000) |
| `probe_phase2.npz` | sha256 `29444f0e451bacb0a878252ebd5d9b90911ab0e0f5f02b2941dd1ad853b14c78` (graine 20261005, n = 2000) |
| `miel_phase1.npz` | sha256 `619105c33f5aed5e60b2c156a94b24bf815c405ea7a0e6eb20081a1fb70997af` |
| Nectar (`ehwaza/bebe-ia`, `b871661`) | blob git sha256 `cfebe88d112820d2ccefc1cf2705bd69bcce4be9ab79e57c121beabc4b80e0a4` |
| Held-out (génome) | `03ff6fbc…` · code_sha `1ac15d6fc88c` · archi nv = 39 |
| `β` | 0.5, **figé avant tout résultat** — aucun sweep |
| Consult | **k = 5** |
| Chance (base) | 1/39 = 0.026 |
| Bootstrap | 2000 rééchantillons, graine 5 |

## Usage local

```bash
pip install -r requirements.txt

python banc.py --interactions 20000          # le banc complet (3 bras)
python etat.py selftest                       # verifie le format d'etat
python fragment.py --fragment local --init-seed 1234 --data-seed 1001 \
    --n 5000 --out sorties_frag/local         # un fragment
python fusion.py sorties_frag/a sorties_frag/b --heldout heldout.npz --out sorties_frag/fusion
```

## Limites (écrites d'avance, jamais réécrites après la courbe)

- Phase 1 : **une seule graine** (1234) → courbe **indicative**, pas publiable.
  Publication = 5 graines, bande de variance.
- Test de vie : base à la **chance** (gel) → « miel utile » = il bat un neuf au
  hasard, pas un neuf compétent ; chevauchement de contexte **59.1 %** (upper
  bound, histogramme de caractères) ; 10 graines → verdict **directionnel**.
- Phase 2 : base **compétente** (acc ~.6–.7) ; **S = 10** (plancher protocole) →
  verdict directionnel + largeur par bloc, δ = 0.02 **non promis** ; magnitude
  de (A) partiellement gonflée par le déficit de pas sur n1/n2 (le signe tient).
- Phase 3 (bigramme du miel, autres candidats) : **hors scope, non testée**.

## Licence

- **Code** (`.py`, `.ipynb`) : **MIT** — voir `LICENSE`.
- **Protocoles, rapports et données** (`*.md`, `*.npz`, `resultats/`) : **CC BY 4.0** —
  réutilisation libre, attribution obligatoire.

## Note d'usage (runners)

Les runners GitHub Actions de ce dépôt servent de **benchmarks du projet bébé** :
tout le calcul qui y tourne est l'entraînement et la mesure de **son propre
modèle**, dans le cadre de ce projet. Aucun usage de calcul hors projet.

---

*Direction : Mathieu. Conception et code : Claude + LYNX 555.*
