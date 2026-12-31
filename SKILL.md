---
name: sj-consult
description: Contrôle de plans de ferraillage allemands (Bewehrungspläne) selon DIN EN 1992-1-1 + NA. À utiliser pour vérifier, corriger ou dessiner enrobages, ancrages, recouvrements, treillis, nomenclatures.
---

# Contrôle de ferraillage allemand (DIN EN 1992-1-1 + NA)

Sert à contrôler ou préparer des Bewehrungspläne allemands, et à répondre aux questions de dispositions constructives. Il ne remplace ni la note de calcul (Statik), ni le Prüfingenieur : le dire dans chaque livrable.

## 1. Sources et façon de les citer

- **[ISB p.x]** : Institut für Stahlbetonbewehrung, *Bewehren von Stahlbetontragwerken*, Arbeitsblätter, état 06/2019. Page PDF = page imprimée − 2.
- **[Beer p.x]** : K. Beer, *Bewehren nach DIN EN 1992-1-1 (EC2)*, 7e éd., 2019. Page PDF = page imprimée + 12.
- **[BT p.x]** : Schneider/Goris, *Bautabellen für Ingenieure*, 20e éd., 2012. Page PDF = page imprimée + 353 au chapitre 5, + 957 au chapitre 10, 14.45 = PDF 1494. Annexe allemande, mais antérieure au NA:2013-04 et aux A1 de 2015 : complément seulement. Le texte extrait du scan est peu fiable, lire les nombres sur l'image.
- **[FEB p.x]** : FEBELCEM/infobeton, *Comment calculer avec l'Eurocode 2 ?*, 2017. Page PDF = page imprimée. **Annexe belge** : méthode et vocabulaire français seulement, jamais ses valeurs (voir plus bas).
- **[Norme]** : règle connue de la norme mais absente de ces livres. La signaler « à vérifier dans la norme ».

Les PDF ne sont pas joints à ce skill. Les chercher dans `/mnt/project-files/references/` (les Bautabellen sont dans `/mnt/project-files/`), sinon parmi les fichiers de la conversation. S'ils sont là, ouvrir la page citée avant de signaler un écart important : les schémas ne sortent pas en texte, il faut regarder la page en image. S'ils manquent, travailler avec les règles ci-dessous et le dire.

Ordre de priorité : prescriptions du projet et Statik, puis norme en vigueur, puis ISB, puis Beer, puis BT. Les livres précisent eux-mêmes que la norme prime.

### Édition applicable
ISB et Beer suivent DIN EN 1992-1-1:2011-01 + A1:2015-03 avec NA:2013-04 + NA/A1:2015-12. Le Bade-Wurtemberg citait encore ces éditions dans sa VwV TB en vigueur depuis le 12.01.2026, avec DIN 1045-1 à -4 et -1000:2023-08. Une DIN EN 1992-1-1:2025-09 (2e génération) est publiée : ses règles d'ancrage et de recouvrement diffèrent, ne jamais mélanger les deux. Relever l'édition écrite au cartouche, puis vérifier en ligne ce que le Land du projet a introduit, car cela change. Les livres sont antérieurs à DIN 1045:2023-08 : pour la classe de béton et les BBQ-Klassen, suivre la norme.

### Erreurs connues dans les livres : ne pas les reprendre
| Endroit | Imprimé | À retenir |
|---|---|---|
| Beer p.216 | cadres de rive de voile dès 0,03 Ac | 0,003 Ac par face [ISB p.123] |
| Beer p.216 | armature verticale max. 0,04 Ac « par face » | 0,04 Ac au total [ISB p.123] |
| Beer p.266 | ø de poinçonnement < 0,5 d | ≤ 0,05 d pour les cadres [ISB p.119] |
| Beer p.303 | ø20 à 28 : D = 175 mm | 7ø : 140 / 175 / 196 mm |
| Beer p.308, tab. 4.3 | treillis Q en adhérence médiocre = valeurs de la bonne | valeurs « mäßig » [ISB p.103, 105], ou script |
| Beer p.226 | 2 épingles/m² | 4/m², sauf dispense du § 8 |
| ISB p.11 | 4ø16 = 8,4 cm² | 8,04 cm² |

### Valeurs belges de FEB : ne pas les appliquer à un plan allemand
Si un plan ou une note montre une valeur de la colonne du milieu, soupçonner un calcul fait avec une autre annexe et poser la question.

| Sujet | Belgique [FEB] | Allemagne |
|---|---|---|
| Δcdev coulé en place | 10 mm (p.31-32) | 15 mm, 10 en XC1 |
| Pas des barres de dalle | 2,5h ≤ 400 ; secondaires 3h ≤ 450 (p.48) | 150 à 250 ; 250 |
| As,max | 0,04 Ac hors recouvrements (p.48, 66, 91) | poutre 0,08 Ac ; poteau 0,09 Ac |
| As,min en flexion | 0,26·fctm/fyk·bt·d ≥ 0,0013·bt·d (p.48) | moment de fissuration, § 7 |
| ρw,min | 0,08·√fck/fyk (p.66) | 0,16·fctm/fyk |
| Poteau | 0,10·NEd/fyd, cadres à 15ø (p.91) | 0,15·NEd/fyd, cadres à 12ø |
| Voile vertical | 0,002 Ac, pas min(3h ; 400) (p.92) | 0,0015 ou 0,003 Ac, pas min(2h ; 300) |
| Tableaux vRd,c, vRd,max, fissuration | p.35, 45, 67, 118-119 | formules de l'annexe allemande |

## 2. Méthode

1. **Inventorier** : numéro, indice, date, échelle, élément, axes, épaisseurs, béton, acier, expositions, cnom/cv, wk, plans et documents cités. Lire le texte du PDF ET l'image agrandie zone par zone ; un symbole ou une cote mal lu crée un faux défaut.
2. **Lister ce qui manque** : Statik, plan de coffrage (Schalplan), plans voisins. Sans Statik, la résistance (flexion, effort tranchant, poinçonnement, fissuration calculée) n'est pas vérifiable. Contrôler le reste et l'écrire.
3. **Contrôler** avec les § 3 à 9, par calcul et non à l'œil. Utiliser le script du § 10.
4. **Recouper** titre ↔ coupes ↔ cadres ↔ distanciers ↔ nomenclature ↔ plans voisins. C'est là que se trouvent souvent les erreurs les plus graves.
5. **Classer** chaque constat (§ 11), puis relire chaque défaut une seconde fois sur le plan avant de le livrer.

Une règle qui dépend d'une donnée absente donne une question, pas une erreur. Exemple : un recouvrement plus court que la pleine valeur reste correct si As,erf/As,vorh suffit. Indiquer alors le taux maximal admissible = longueur dessinée / longueur requise à 100 %, en respectant l0,min.

## 3. Enrobage et durabilité [ISB p.87-88 ; Beer p.294-297]

| Classe | cmin,dur | Δcdev | cnom (mm) | Béton min. |
|---|---|---|---|---|
| XC1 | 10 | 10 | 20 | C16/20 |
| XC2 | 20 | 15 | 35 | C16/20 |
| XC3 | 20 | 15 | 35 | C20/25 |
| XC4 | 25 | 15 | 40 | C25/30 |
| XD1, XS1 | 40 | 15 | 55 | C30/37 |
| XD2, XD3, XS2, XS3 | 40 | 15 | 55 | C35/45 |

Gel et chimie, béton min. : XF1 C25/30 ; XF2 et XF3 C25/30 LP ou C35/45 ; XF4 C30/37 LP ; XA1 C25/30 ; XA2, XA3 C35/45. LP = air entraîné ; en LP, une classe de moins est admise pour XD, XS, XA et XM.

- La classe la plus exigeante commande.
- Adhérence : cmin,b ≥ ø (øn pour un paquet), avec Δc = 10 mm. Donc cnom = max(cmin,dur + Δcdev ; ø + 10).
- Vérifier cadre ET barre longitudinale : cv = max(cnom,cadre ; cnom,barre − øcadre), arrondi vers le haut.
- cmin,dur − 5 mm si le béton dépasse de 2 classes le minimum, jamais en XC1.
- Δcdev − 5 mm seulement avec contrôle qualité justifié.
- Bétonnage contre surface irrégulière : Δc + au moins 20 mm ; directement sur le sol : + 50 mm.
- XM1/2/3 sans autre mesure : cmin + 5/10/15 mm.
- Parking circulé : protection de surface supplémentaire. Sels de déverglaçage : vérifier XD3 avec XF2 ou XF4, XF1 ne couvre pas les sels.
- Humidité (alcali-réaction) : WO, WF, WA, WS. Les deux livres écrivent WO avec la lettre O ; « W0 » avec zéro se rencontre aussi, ne pas le compter comme une erreur. Élément dont la plus petite dimension dépasse 0,80 m : WF au moins.
- wk : 0,4 mm en X0/XC1, 0,3 mm en XC2 à XC4, XD, XS [ISB p.80]. Cuvelage (WU) : valeur du projet.
- Fissuration sans calcul direct [BT 5.95-5.98] : øs* = wk·3,48·10⁶/σs² (mm, N/mm²), à corriger par fct,eff/2,9 en cas de retrait ou déformation bridés. Exemple wk = 0,3 : ø26 à σs = 200, ø18 à 240, ø13 à 280. Dalle h ≤ 20 cm en XC1, en flexion sans traction notable : pas de vérification.
- Si le calcul suppose une fissuration précoce (fct,eff réduit, souvent 0,5 fctm), l'hypothèse doit figurer sur les plans, car elle impose le choix du béton. Son absence est à signaler.

Feu, si la Statik ou le plan donne une classe : comparer l'axe a = cv + øcadre + ø/2 aux tableaux de [Beer p.306] et [BT 10.95-10.99], puis vérifier dans DIN EN 1992-1-2/NA. Repères en mm, dimension/a :
- Dalle sur deux appuis, un sens : REI 30 60/10 ; REI 60 80/20 ; REI 90 100/30 ; REI 120 120/40. Portée dans deux sens, ly/lx ≤ 1,5, quatre bords appuyés : a = 10/10/15/20.
- Plancher-dalle : REI 60 180/15 ; REI 90 200/25 ; REI 120 200/35.
- Poteau exposé sur plusieurs faces, R 90 : 200/31 ou 300/25 si µfi = 0,2 ; 300/45 ou 400/38 si 0,5 ; 350/53 ou 450/40 si 0,7. La note 1 du tableau impose alors 8 barres au moins pour 450/40.
- Poutre : [BT 10.97] isostatique, [BT 10.98] continue. Barres d'angle en une seule nappe : a latéral + 10 mm. Poutre continue dès R 90 : prolonger les chapeaux sur 0,3 leff.

## 4. Mandrins de cintrage D [ISB p.109-110]

- Crochets, équerres, boucles, cadres : 4ø si ø < 20 ; 7ø si ø ≥ 20 (ø20 compris).
- Barres relevées et autres barres pliées, selon l'enrobage perpendiculaire au plan de pliage : 10ø si > 100 mm ET > 7ø ; 15ø si > 50 mm ET > 3ø ; 20ø si ≤ 50 mm OU ≤ 3ø.
- Barres soudées puis pliées : valeurs ci-dessus si la soudure est à au moins 4ø du pli, sinon 20ø (charges statiques).
- Pliage-dépliage à froid : ø ≤ 14, D ≥ 6ø, acier exploité à 80 % au plus, VEd ≤ 0,3 VRd,max (cadres droits). Concerne les boîtes d'attente (Verwahrkästen).
- Angles de portique : [Beer p.204-211], D d'environ 15ø en général ; angle tendu à l'intérieur : D ≥ 10ø plus barres inclinées ou épingles.
- Encombrement réel d'une barre nervurée : environ 1,15 ø [ISB p.10].

## 5. Ancrages [ISB p.89-94, 113]

**Conditions d'adhérence** : bonnes si la barre est inclinée de 45° à 90° ; si h ≤ 300 mm ; si elle est à 300 mm au plus du fond (300 < h < 600) ; ou à 300 mm au moins sous la face supérieure (h ≥ 600). Sinon médiocres (η1 = 0,7). Nappe supérieure d'une dalle de plus de 30 cm : médiocre. Coffrage glissant : médiocre partout.

lb,rqd = (ø/4)·fyd/fbd avec fyd = 435 N/mm². En multiples de ø, pour ø ≤ 32 :

| fck | 20 | 25 | 30 | 35 | 40 | 45 | 50 |
|---|---|---|---|---|---|---|---|
| bonne | 47 | 40 | 36 | 32 | 30 | 27 | 25 |
| médiocre | 67 | 58 | 51 | 46 | 42 | 39 | 36 |

- lbd = α1·α3·α4·α5·lb,rqd·As,erf/As,vorh ≥ lb,min.
- lb,min traction : max(0,3·α1·α4·lb,rqd ; 10ø). Compression : max(0,6·lb,rqd ; 10ø).
- α1 = 0,7 pour crochet, équerre ou boucle si cd ≥ 3ø (ou pression transversale / cadres serrés), sinon 1,0. Interdit de compter un pli en compression.
- Appui d'about direct : ⅔ de lbd, au moins 6,7ø. Indirect : lbd, au moins 10ø. Mesurer depuis le nu de l'appui. Appui intermédiaire : au moins 6ø en règle courante.
- Appui indirect : exiger les suspentes (Aufhängebewehrung) [ISB p.128].
- Cadres : crochet 5ø (≥ 50 mm), équerre 10ø (≥ 70 mm), avec une barre dans le pli.

## 6. Recouvrements

### Barres [ISB p.95-100]
l0 = α1·α3·α5·α6·lb,rqd·As,erf/As,vorh ≥ l0,min = max(0,3·α1·α6·lb,rqd ; 15ø ; 200 mm), l0,min étant calculé à fyd.

| α6 en traction | ≤ 33 % recouvert | > 33 % |
|---|---|---|
| ø < 16 | 1,2 (1,0*) | 1,4 (1,0*) |
| ø ≥ 16 | 1,4 (1,0*) | 2,0 (1,4*) |

\* si l'espace libre entre recouvrements voisins a ≥ 8ø ET la distance au bord c1 ≥ 4ø. Compression : 1,0.

- Barres recouvertes : espace libre ≤ 4ø et ≤ 50 mm, sinon allonger l0 du dépassement.
- Recouvrements voisins : espace libre ≥ 2ø et ≥ 20 mm.
- Deux recouvrements ne comptent comme décalés que si leurs milieux sont distants d'au moins 1,3 l0. Plusieurs nappes : 50 % au plus par section.
- ø différents : calculer avec l'ø et la situation déterminants, en général la plus grosse barre.
- Couture : l'armature existante suffit si ø < 20 ou ≤ 25 % recouvert ; sinon ΣAst ≥ As d'une barre, dans les tiers extrêmes, pas ≤ 150 mm [ISB p.96].
- Paquets : règles à part [ISB p.101].

### Treillis, recouvrement à deux plans [ISB p.102-106]
l0 = α7·lb,rqd·as,erf/as,vorh, α7 = 0,4 + as/8 (entre 1,0 et 2,0), au moins max(0,3·α7·lb,rqd ; sq ; 200 mm), sq étant l'espacement des fils transversaux soudés.

- Répartition (treillis R, sens transversal) : ø ≤ 6 : 150 mm et 1 maille ; ø ≤ 8,5 : 250 mm et 2 mailles ; ø ≤ 12 : 350 mm et 2 mailles ; au-delà : 500 mm et 2 mailles.
- Q424, Q524 porteurs dans les deux sens : 50 cm au moins dans le sens transversal, à cause des rives allégées. Q636 : 35 cm au moins, et la valeur calculée si elle est plus grande. Un treillis à rive allégée seul ou en bord de dalle n'a pas sa section nominale sur le bord : ajouter des barres [ISB p.16].
- as > 12 cm²/m : restrictions. Plusieurs nappes : décaler de 1,3 l0. Pas plus de 3 treillis superposés [Beer p.39].
- Treillis posé dans un même plan (un retourné) : calculer comme des barres, sans compter les fils soudés.
- Doubles fils : ø équivalent = ø·√2.

Treillis standard, 6,00 × 2,30 m (Q636 : 2,35 m), section longitudinale / transversale en cm²/m : Q188 1,88/1,88 ; Q257 2,57/2,57 ; Q335 3,35/3,35 ; Q424 4,24/4,24 ; Q524 5,24/5,24 ; Q636 6,36/6,28 ; R188, R257, R335 : nominal/1,13 ; R424, R524 : nominal/2,01 [ISB p.14].

## 7. Poutres et dalles

**Toutes barres** : espace libre ≥ max(20 mm ; ø) ; granulat dg > 16 : ≥ dg + 5 mm [ISB p.108]. Laisser des passages de vibration.

**Poutres** [ISB p.110-115]
- As,min = fctm·Wc/(fyk·z), z ≈ 0,9d ; As,max = 0,08 Ac, recouvrements compris. fctm = 0,3·fck^(2/3), soit 2,2 / 2,6 / 2,9 / 3,2 / 3,5 pour C20 à C40.
- Cadres minimaux : Asw/s ≥ ρw,min·bw avec ρw,min = 0,16·fctm/fyk, soit 0,83 ‰ en C25, 0,93 ‰ en C30, 1,02 ‰ en C35 [BT 5.115]. Vérifiable sans Statik.
- Poutre h ≤ 200 mm et VEd ≤ VRd,c : pas des cadres jamais exigé sous 150 mm [BT 5.115].
- Armature minimale en travée d'appui à appui, et au moins 25 % de l'armature de travée sur appui. En chapeau d'about peu encastré : 25 % du moment de travée, sur 0,25 de la portée.
- Pas maximal des cadres (≤ C50/60), long. / transv. : VEd ≤ 0,3 VRd,max : min(0,7h ; 300) / min(h ; 800) ; ≤ 0,6 : min(0,5h ; 300) / min(h ; 600) ; au-delà : min(0,25h ; 200) / min(h ; 600). Sans Statik, contrôler la première ligne et poser la question.
- La moitié au moins de l'effort tranchant repris par des cadres.
- Torsion : cadres fermés par recouvrement ou crochets de 10ø ; pas ≤ u/8 et ≤ min(b ; h) ; barres longitudinales ≤ 350 mm, une par angle.
- h ≥ 1,00 m : armature de peau sur les faces latérales, DIN EN 1992-1-1, 7.3.3(3) **[Norme]**. L'« Oberflächenbewehrung » de [ISB p.115] est autre chose : elle concerne ø > 32.

**Dalles** [ISB p.116-119 ; Beer p.249-251]
- Épaisseur min. 70 mm ; 160 mm avec barres relevées ; 200 mm avec cadres ou poinçonnement.
- Pas max. des barres principales : 250 mm si h ≥ 250, 150 mm si h ≤ 150, interpoler. Transversales : 250 mm.
- Transversale ≥ 20 % de la principale.
- As,min comme pour les poutres. Exemple : h = 21, d = 18 cm, C20/25 : 2,0 cm²/m. En chapeau sur appuis intermédiaires : au moins ¼ de chaque travée ; console : toute la longueur. Dispenses possibles pour fondations et sens secondaire [BT 5.112].
- Dalle avec armature d'effort tranchant nécessaire : minimum 0,6 fois celui d'une poutre ; b/h < 4 : règles des poutres [BT 5.117].
- 50 % au moins de l'armature de travée ancrée sur l'appui d'about ; chapeau ≥ 25 % de la travée sur 0,2 de la portée [ISB], 0,25 par prudence [Beer]. Décalage al = 1,0 d sans armature d'effort tranchant.
- Bord libre : épingles (Steckbügel) avec branches ≥ 2h et barres longitudinales. Dispense pour fondations et éléments intérieurs courants.
- Trémies : reporter de chaque côté la moitié des barres coupées, prolongées de l'ancrage.
- Angles : armature de torsion haute et basse sur 0,3 de la petite portée, sauf encastrement ou poutre de rive.
- Dalle sur poteaux : armature basse anti-effondrement As = VEd/fyk (γF = 1,0) traversant le poteau.
- Poinçonnement, dalle : 1re file entre 0,3 d et 0,5 d du nu, files suivantes ≤ 0,75 d, écart tangentiel ≤ 1,5 d ; au moins 2 files ; cadres ø ≤ 0,05 d. Goujons : suivre l'agrément.
- Prédalles : aciers de couture et agrément du raidisseur [ISB p.125-126].

**Distanciers et chaises** [ISB p.141-144] : pas 50 cm si ø porté ≤ 6,5 mm, 70 cm sinon (dalles jusqu'à 50 cm). En XC4, XD, XS : chaises posées sur la nappe basse, sauf sur béton de propreté. Écrire type, hauteur et pas, par ex. « DBV/EC2-180-B-L, s = 700 mm ». Contrôler la hauteur : h dalle − enrobages − nappes dessous et dessus, avec les fils réellement superposés. Un pas plus serré prescrit par le projet l'emporte.

## 8. Poteaux et voiles

**Poteau** (b ≤ 4h) [ISB p.120-121 ; Beer p.136-142]
- h ≥ 200 mm coulé en place ; As entre 0,15·|NEd|/fyd et 0,09 Ac, recouvrements compris.
- Barres ø ≥ 12, espacement ≤ 300 mm, une par angle (b ≤ 400 : les angles suffisent) ; circulaire : 6 au moins.
- Cadres ø ≥ max(6 mm ; ø/4) ; ≥ 12 mm si ø > 32 ou paquets øn ≥ 28. Pas ≤ min(12ø min ; petit côté ; 300 mm).
- Pas × 0,6 au-dessus et au-dessous d'une dalle ou poutre sur une hauteur égale au grand côté, et dans les recouvrements de barres ø > 14.
- Barre à plus de 15 øcadre de l'angle, ou plus de 5 barres par angle : cadre ou épingle en plus, au double du pas au maximum.
- Cadres fermés par crochets à 150° ; 135° aussi admis selon [BT 5.120, note], à confirmer dans la norme avant de le refuser. Équerres à 90° seulement si les fermetures sont décalées, avec une mesure de plus (ø + 2 mm, retour de 15ø, pas divisé par deux ou fils soudés).

**Voile** (b > 4h) [ISB p.122-124]
- Épaisseur min. d'un voile armé coulé en place, ≥ C16/20 : 12 cm, ou 10 cm sous dalle continue ; préfabriqué : 10 et 8 cm [BT 5.120].
- Vertical, total des deux faces : ≥ max(0,15·NEd/fyd ; 0,0015 Ac) ; élancé ou |NEd| ≥ 0,3 fcd·Ac : ≥ 0,003 Ac ; ≤ 0,04 Ac (0,08 aux recouvrements). Moitié par face.
- Horizontal : ≥ 20 % du vertical, 50 % dans les cas élancés ou très chargés ; ø ≥ ¼ de l'ø vertical ; de préférence à l'extérieur.
- Voile-poutre : ≥ max(1,5 cm²/m ; 0,00075 Ac) par face et par sens.
- Pas vertical ≤ min(2h ; 300) ; horizontal ≤ 350 mm.
- 4 liaisons/m² entre faces (S-Haken). Dispense si ø ≤ 16 et enrobage ≥ 2ø. Au-delà de 0,02 Ac : cadres comme un poteau.
- Bord libre avec As ≥ 0,003 Ac par face : épingles. En pratique, 2ø12 et épingles autour des ouvertures [Beer p.218].
- Voile coulé contre une dalle existante : le retrait bridé gouverne souvent l'horizontal ; demander la note de fissuration (As,min = kc·k·fct,eff·Act/σs, [ISB p.80-82]).
- Cuvelage (Weiße Wanne) : wk, joints, tôles et bandes d'arrêt d'eau, sections de fissuration guidée ; [Beer p.134] n'est qu'une introduction, suivre la WU-Richtlinie du DAfStb.

**Fondations** [Beer p.48-61] : béton de propreté ≥ 5 cm ; attentes de poteau avec l0 compté au-dessus de la reprise réelle (dessus de dalle, pas dessus de semelle).

## 9. Cohérence du plan

**Mentions attendues sur un Bewehrungsplan** [BT 5.30, 14.45] : cotes principales ; classe de béton et expositions ; type d'acier ; pour chaque Position : nombre, ø, pas, forme, emplacement ; longueurs d'ancrage et de recouvrement ; soudures et coupleurs ; passages de bétonnage ; appuis et distanciers de la nappe haute ; cv et Δc ; traitement des joints ; mandrins ; renvois aux plans liés. Si un plan change, tous les plans touchés doivent être modifiés.

**Notation DIN EN ISO 3766** [BT 14.45 et suivantes] : Position, nombre, ø, pas, puis nappe, par ex. « ① 19ø20-200 ». Des treillis identiques peuvent être groupés, mais la longueur de recouvrement reste indiquée. Tout mandrin plus grand que le minimum doit être coté.

- Titre, coupes, cadres et distanciers donnent la même épaisseur. Recalculer la hauteur des cadres : h − cv haut − cv bas, moins les nappes extérieures éventuelles.
- Classe de béton, exposition, cnom et wk identiques sur le plan, le tableau des matériaux et le plan le plus récent.
- Édition de la norme et de l'annexe ; B500A ou B500B conforme à la Statik ; « Betonstahl », pas « Baustahl ».
- Échelle annoncée vérifiée par mesure d'une cote connue.
- Chaque Position : même ø, nombre, pas, longueur et forme en plan, en coupe et en Stahlliste. Un ø isolé au milieu d'une série est suspect.
- Nombre = largeur / pas + 1 (selon les bords). Longueur développée cohérente avec la forme, ≤ 12 à 15 m, et transport.
- Masse = longueur totale × 0,00617·ø² (kg/m).
- o./u. (oben/unten) pour les dalles, i./a. (innen/außen) pour les voiles.
- Lettres d'axes, noms d'éléments et renvois identiques d'un plan à l'autre ; indice et date à jour.
- Faisabilité : croisement des nappes, 1,15 ø, place pour les mandrins et l'aiguille vibrante.

## 10. Script de calcul

Copier dans un fichier hors du dossier des plans et l'exécuter plutôt que calculer de tête.

```python
import math
FYD = 500/1.15
def fbd(fck, bonne=True, d=16):
    fctm = 0.3*min(fck, 50)**(2/3)          # valable jusqu'à C50/60
    e2 = 1.0 if d <= 32 else (132-d)/100
    return 2.25*(1.0 if bonne else 0.7)*e2*0.7*fctm/1.5
def lbrqd(d, fck, bonne=True):              # mm
    return d/4*FYD/fbd(fck, bonne, d)
def alpha6(d, part, ecarte=False, traction=True):
    if not traction: return 1.0             # ecarte: a>=8d ET c1>=4d
    if d < 16: return 1.0 if ecarte else (1.2 if part <= 33 else 1.4)
    if part <= 33: return 1.0 if ecarte else 1.4
    return 1.4 if ecarte else 2.0
def l0_barre(d, fck, bonne=True, part=100, ecarte=False, taux=1.0, a1=1.0, traction=True):
    b, a6 = lbrqd(d, fck, bonne), alpha6(d, part, ecarte, traction)
    return max(a1*a6*b*taux, 0.3*a1*a6*b, 15*d, 200)
def l0_treillis(d, as_cm2m, sq, fck, bonne=True, taux=1.0):
    b, a7 = lbrqd(d, fck, bonne), min(2, max(1, 0.4+as_cm2m/8))
    return max(a7*b*taux, 0.3*a7*b, sq, 200)
def lbd(d, fck, bonne=True, a1=1.0, taux=1.0, appui="courant"):
    b = lbrqd(d, fck, bonne)
    v = max(a1*b*taux, 0.3*a1*b, 10*d)
    return v*2/3 if appui == "direct" else v
def cv(cmin_dur, dcdev, d_long, d_cadre=0):
    n = lambda d: max(cmin_dur+dcdev, d+10)
    return max(n(d_cadre), n(d_long)-d_cadre) if d_cadre else n(d_long)
def as_m(d, pas): return math.pi*d*d/4/pas*10   # cm2/m, pas en mm
def masse(d, longueur_m): return 0.00617*d*d*longueur_m
def fctm(fck): return 0.3*fck**(2/3)        # jusqu'à C50/60
def as_min(h, d, fck, b=1000):              # cm2, section rectangulaire b x h en mm
    return fctm(fck)*b*h*h/6/(500*0.9*d)/100
def asw_min(bw, fck): return 0.16*fctm(fck)/500*bw*10   # cm2/m, bw en mm, tous brins
def phi_lim(wk, sigma_s, fct_eff=2.9):      # mm, retrait bridé
    return wk*3.48e6/sigma_s**2*fct_eff/2.9
if __name__ == "__main__":
    print(round(as_min(210, 180, 20), 1), round(asw_min(300, 30), 2), round(phi_lim(0.3, 200)))
    print(round(l0_barre(16, 30)), round(l0_treillis(8, 3.35, 150, 25)))
```

Contrôle : la dernière ligne doit donner 1144 et 323 mm. Selon l'arrondi de fctk, d'autres tableaux donnent jusqu'à 3 % de plus (ø16 en C30/37 : 116 cm au lieu de 114). Ne pas signaler un écart inférieur à 3 % comme une erreur. Au-delà de C50/60 ou en compression pour lbd, reprendre [ISB p.89-100].

## 11. Livrable

Répondre dans la langue de l'utilisateur ; les annotations portées sur le plan sont en allemand. Commencer par le verdict : quels plans peuvent partir, lesquels non, et pourquoi.

| Plan | Repère | Constat (valeur lue) | Requis (calcul, source) | Niveau | Correction |
|---|---|---|---|---|---|

Niveaux : **Bloquant** (sécurité, ou contradiction qui empêche de construire) ; **À corriger** (règle non respectée, certaine) ; **À trancher** (dépend de la Statik ou du projet) ; **Remarque**.

Sur le PDF : rouge pour ce qui est certain, bleu pour ce que le Tragwerksplaner doit trancher, avec un repère numéroté repris dans le tableau. Ne jamais modifier l'original : travailler sur une copie « _KORREKTUR ». Regarder le rendu de chaque page annotée avant de livrer.

Terminer par ce qui a été vérifié, ce qui ne l'a pas été et les documents manquants, puis rappeler que la validation revient au bureau d'études et au Prüfingenieur.
