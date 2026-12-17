# Diagnostic — Décodage intermittent : porteuse résiduelle faible

> **Mise à jour du 17 décembre 2026**
>
> - **R18 (J7→GND) = 1,2 kΩ, pas 580 Ω.** Les 580 Ω relevés en juin étaient une lecture à l'ohmmètre *en circuit* : les autres diviseurs, reliés par `/V_out`, s'ajoutent en parallèle. Le montage réel de juin était 2,2 kΩ // (470 Ω + RV à 2 kΩ) ≈ 1,16 kΩ. Une vraie résistance de 580 Ω ferait tomber J7 vers 400 mV.
> - Mesuré avec une seule 1,2 kΩ : J6 = 559,8 mV, J7 = 504,7 mV.
> - **Les échecs de décodage venaient du décodeur.** Les salves enregistrées sont justes au bit près (57/57). La porteuse de la maquette est faible (environ -16 à -19 dB par rapport aux données), ce qui faussait l'estimation de fréquence de `dec406_scan`. Même montage, en direct : 5/34 avec le décodeur d'origine, 35/35 une fois corrigé.
> - Porteuse résiduelle mesurée pendant les données : déviation ±79° au lieu de ±63°. Le diagnostic matériel ci-dessous reste valable pour la conformité T.001.

**Date :** juin 2026
**Conclusion de juin (révisée, voir ci-dessus) :** le décodage intermittent de la balise (~46–69 %, synchro toujours parfaite, données qui échouent, signature CRC1=OK / CRC2=FAIL) était attribué à un **défaut de conception du montage `DSP-Pic_interface`**, pas au firmware.

## Chaîne de signal

```
MCP4922 (DAC double) → filtres Bessel LM358 → SMA → ADL5375 (modulateur I/Q) → drivers → PA
```

## Cause racine (confirmée par la schématique)

Réf. : `DSP-Pic_interface/DSP-Pic_interface.pdf`

- **Baseband doublement AC-couplé** : C18/C19 (47 µF) en sortie DAC **et** C15/C20 (100 µF populé ; 47 µF sur la schématique) avant les SMA. Le DC du DAC est totalement bloqué vers l'ADL5375.
- **Le vrai bloqueur DC est C18/C19 (côté DAC), pas C15/C20.** `VoutA → C18 → bias R11/R12 (47k) → Bessel LM358 → C15 → bias sortie → SMA`. C18 bloque le DC du DAC ; R11/R12 réétablit un DC neuf à l'entrée du filtre ; la sortie du LM358 a donc un DC fixé par ses résistances, **indépendant du DAC**.
- Le DC des 4 entrées ADL5375 est fixé **uniquement par ponts de résistances** (R15/R17/R5/R19 côté Q ; R16/R18/R10/R20 côté I), **après** les caps de couplage. Bias identique sur les deux voies → I et Q au même common-mode (~550 mV mesuré aux 4 SMA) → **I_diff = 0**.
- Or le **±1,1 rad SARSAT (Biphase-L)** exige une composante porteuse `cos(1,1)` **constante sur I** = un offset DC = `0,509 × Q_crête` :
  - `I(t) = A·cos(φ)` = constante (cos est pair, donc identique pour les deux symboles)
  - `Q(t) = ±A·sin(φ)` = swing
- Cette composante DC est **bloquée par le couplage AC** → **infaisable en firmware**.

## Conséquence physique

- Le modulateur sort du **±90° à porteuse supprimée** (les deux symboles sur l'axe Q, 180° d'écart).
- La seule porteuse présente est le **feedthrough LO** de l'ADF4351, non maîtrisé en amplitude et en phase.
- Phase effective vue par le récepteur : `φ_eff = ±atan2(Q_crête, C_feedthrough)`, qui flotte autour de 63° (= 1,1 rad) selon le feedthrough du moment → **marge variable → décodage intermittent sur trame identique**.
- Le préambule = feedthrough (cohérent avec l'observation : Q au centre → tous différentiels nuls → sortie modulateur ≈ 0).

## Essais C15/C20

C15/C20 balayés de **strap (0 Ω, DC-couplé) à 470 µF** en passant par 4,7 µF, 100 µF, etc.

Deux effets **distincts**, à ne pas confondre :

- **Aspect du préambule** : la valeur **change quelque chose** (le transitoire/droop du passe-haut, τ = R·C, et la charge des caps en début de burst). **100 µF donne le meilleur résultat** → valeur retenue. (Se combine avec le fix « DAC idle bias = 1,65 V » qui pré-charge les caps.)
- **Décodage des données** : **aucune valeur ne le résout**. Le cap module le droop mais ne crée jamais la porteuse `cos(1,1)`. Même le strap ne suffit pas, car C18/C19 (en amont, côté DAC) bloquent déjà le DC du DAC et l'étage Bessel impose son propre DC. Sur cet axe-là, le balayage est une confirmation empirique du diagnostic.

## Ce qui est écarté

- **Firmware numérique** (trame, BCH, `sin(1,1)` sur Q) : **correct** — décode parfaitement quand l'analogique coopère.
- **Valeur de C15/C20** comme cause du décodage : balayée strap→470 µF sans résoudre les données (mais elle agit sur l'aspect du préambule, 100 µF étant le meilleur — voir ci-dessus).
- **Préambule court 120 ms** : faux coupable (synchro à 100 %, 15/15 + 9/9 sur tous les bursts ; le retry « CW end too early » rattrape).
- **Re-lock PLL** : sans rapport avec le slicing des données.
- **Overload SDR à 2 m** : à tester séparément (ajouter 20–30 dB d'atténuation).

## Topologie du bias (confirmée par la netlist KiCad)

Attaque **single-ended** des deux voies :
- **Q (voie A)** : **J4 = signal** (reçoit R27 = 15 Ω depuis le Bessel) + bias ; **J5 = référence** (bias seul).
- **I (voie B)** : **J6 = signal** (reçoit R28 = 15 Ω) + bias ; **J7 = référence** (bias seul).

Bias de chaque SMA = diviseur **330 Ω (haut) vers `/V_out` / 2,2 kΩ (bas) vers GND** :
- haut : R5/R19 (Q), R10/R20 (I) = 330 Ω → net `/V_out`
- bas : R15/R17 (Q), R16/R18 (I) = **2,2 kΩ** (modifiés depuis 50 Ω d'origine ; la netlist affiche encore 50)
- `/V_out` = référence DC **tamponnée par U6B (LM358) + trimpot RV2**, **commune aux 4** → RV2 déplace les 4 ensemble (common-mode), **ne crée pas de différentiel**.

Les 4 identiques → 550 mV partout → **I_diff = J6 − J7 = 0**.

## Fix matériel (pas code)

Désymétriser **uniquement le diviseur de la paire I** : baisser J7 (référence I, sans signal) sous J6, en réduisant sa patte vers GND **R18**. Voie Q intacte, RV2 intact.

**Point de fonctionnement : R18 (J7→GND) = 1,2 kΩ, J7 ≈ 500 mV** (au lieu de 2,2 kΩ / 550 mV symétrique). À l'ohmmètre, en circuit et hors tension, la lecture attendue est d'environ 590 Ω (calcul).

⚠️ **R18 se mesure uniquement HORS tension** : en circuit alimenté, J7 est piloté par `/V_out` + op-amps, l'ohmmètre lit n'importe quoi (relevés « 0 Ω » / valeurs incohérentes pendant le tuning). Hors tension, la lecture est stable mais inclut les autres diviseurs en parallèle : elle ne donne pas la valeur de R18. Le bon critère de réglage est J7 ≈ 500 mV sous tension.

Cible théorique : offset I_diff ≈ `0,509 × Q_crête` (Q_crête ≈ 280 mV → ~140 mV). Réglé empiriquement au meilleur décodage. *(Erreur antérieure corrigée : offset visé ~140 mV, pas « 50 mV ».)*

**Réalisation, une seule intervention au fer :** remplacer R18 (2,2 kΩ) par une résistance fixe de **1,2 kΩ**. Voie Q et RV2 intacts.

**Alternative lourde** : passer la voie I en DC-couplé et la piloter depuis DAC B (rendrait le réglage faisable en code).

## Statut : VALIDÉ

Fix matériel confirmé au décodage (Airspy, décodeur **redémarré à neuf**, balise chaude, SNR 20–26 dB) :

| Réglage | Décodage |
|---|---|
| avant fix (I_diff = 0) | 69 % |
| **R18 réelle ≈ 1,16 kΩ (580 Ω lus en circuit) / J7 = 498 mV** | **92 %** (123/134 bursts, run propre `test_20260629_581Ohms.log` 15:55→16:06) |

Le passage I_diff = 0 → offset est un **gros effet réel** (69 → ~92 %). Solidement validé.

### ⚠️ Confounding majeur : état adaptatif du décodeur

Le décodeur `dec406_scan` traîne un **état adaptatif** (offset de fréquence, plancher de bruit, AGC, tracking). **Couper la balise pendant qu'il tourne pollue cet état** → erreurs en rafale au retour, jusqu'au **redémarrage du décodeur**.

Conséquence : les mesures de tuning de l'après-midi (faites en coupant la balise pour mesurer R18 hors tension, **sans relancer le décodeur**) étaient **toutes confondues**. Exemple : **même 581 Ω → 70 % pollué vs 92 % propre.** La « dégradation thermique » apparente était un artefact décodeur, **pas** la balise.

**Protocole obligatoire** : pour chaque test → balise stabilisée, **décodeur redémarré à neuf**, ~30 s de calage, *puis* compter.

### Résidu (~8 %) : pas de cause systématique identifiée

Le **type** d'échec **fluctue entre runs propres** (15:00 : 6 % CRC2 / 1 % full ; 16:06 : 2 % CRC2 / 6 % full). Un facteur systématique (FRC/baud) donnerait un type **stable** → ce n'est pas le cas. **La piste FRC n'est PAS confirmée.** Le résidu ressemble à de la **marginalité burst-à-burst (canal/SNR à 2 m)**, pas à un défaut identifié. RB0 au fréquencemètre (froid/chaud) reste l'option *si* on veut confirmer/écarter le FRC, mais ce n'est plus présenté comme « le » facteur.

## Validation proposée

Capture IQ d'un burst → constellation :
- **Aujourd'hui** : deux points à ~180° (±90°) flottant près du vecteur feedthrough.
- **Visé** : deux points à ~126° (±63° / ±1,1 rad) autour d'une porteuse cohérente.
