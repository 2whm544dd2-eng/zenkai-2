# ZENKAI — build 78 (mise en ligne du 14/10/2026)

## 10/12 (2) — Focus : plus de choix de compétence, minuteur simple retravaillé — index.html

**XP du Pomodoro** (`pomoFocusSkill`, `pomoTargetSkill`)
- Plus de choix de compétence dans Focus : la rangée « Focus · Force · Apprentissage… » et la ligne « Compétence » des réglages ⚙ sont retirées.
- Une session donne toujours de l'XP à Focus, et en plus à la compétence de ce qui est lié : la quête liée, sinon le livre en cours, l'examen choisi, ou l'objectif d'une plage de l'Agenda lancée avec ▶.
- La quête liée ne change pas (on la choisit toujours en tapant son nom dans « Cette session, je vais… »).
- En-tête : « XP VERS : Focus » seul, ou « Focus + Force » quand une quête de Force est liée.
- La pénalité « objectif pomodoro raté » tombe sur Focus.

**Minuteur sans cadran** (Réglages ⚙ > « Cadran autour du minuteur » coupé)
- Pastille d'état « ● SESSION DE FOCUS » (violet) ou « ● PAUSE » (vert) ; le point clignote quand ça tourne.
- Chiffres plus grands et plus nets, barre de progression fine en dessous, « sur 25:00 ».
- Boutons sur une seule ligne : ⧉, ⛶, 💧 et ⚙ deviennent des carrés de même taille. Sur téléphone, PAUSE · ARRÊTER · ⛶ · 💧 · ⚙ tiennent sur une ligne.
- Le cadran (option activée) et le plein écran ne changent pas.

**À vérifier**
1. Focus, cadran coupé : lancer une session → le point clignote, la barre avance, les boutons sont sur une ligne (PC et téléphone).
2. Taper le nom d'une quête dans « Cette session, je vais… » → l'en-tête affiche « Focus + » la compétence de la quête ; à la fin, les deux compétences gagnent l'XP.
3. Sans quête liée : seule Focus gagne l'XP. ⚙ du Focus : plus de ligne « Compétence ».

## 10/12 — Prière en 1 toucher, blocus : matières du jour et échange de jours, mini-timer Focus sur PC — index.html

**Prière en 1 toucher** (`prTap`)
- Toucher une prière la note directement : ✓ à l'heure, ou ↺ rattrapée si la prière suivante a déjà commencé. Re-toucher : l'autre état, puis « pas encore ». Plus de fenêtre à ouvrir.
- Une prière dont l'heure n'est pas arrivée ne se coche pas (message « pas encore l'heure »).
- La case « 🕌 PRIÈRE » à côté de l'Agenda : s'il y a une prière à noter, elle affiche « ✓ Maghrib · touche : faite » et un toucher la note. Sinon, elle ouvre la carte comme avant.

**Blocus : les matières du jour, et échanger deux jours** (`zpSwapModal`, `zpSwap`, `zpForce`, `zpR().sw`)
- Chaque jour du plan (Agenda, « Tout mon plan ») et la carte Blocus de Jour montrent d'abord les matières du jour (pastille de couleur + nom).
- Bouton ⇄ : choisir un autre jour des 2 semaines à venir. Les matières des deux jours s'échangent, avec leurs étapes (marche aussi avec 2 matières par jour). Les jours aux mêmes matières ne sont pas proposés.
- Le plan se recalcule chaque jour : l'échange est gardé comme « ce jour-là, ces matières-là » et marqué « échangé ». « ↺ Remettre comme avant » dans la même fenêtre l'annule.
- Limite : si une matière est déjà finie à la date choisie (le plan la répartit sur les jours d'avant), ce jour-là garde les autres matières.

**Mini-timer Focus (PC, Chrome ou Edge)** (`zpipOpen`)
- Focus → bouton ⧉ : une petite fenêtre (temps restant, FOCUS/PAUSE, intention, Pause/Démarrer, ↩ retour à l'app) reste au-dessus de toutes les fenêtres, même hors du navigateur.
- Elle avance seule, même quand l'onglet ZENKAI est caché, et termine la session à l'heure.
- Le bouton n'apparaît pas sur téléphone, ni dans les navigateurs qui n'ont pas cette fonction (Firefox, Safari).

**Tests**
1. Prière ouverte : toucher Dhuhr (passée) → ✓ ; re-toucher → ↺ ; re-toucher → vide. Toucher Icha avant l'heure → « pas encore l'heure ».
2. Agenda avec une plage en cours, une prière passée non notée : la case « 🕌 PRIÈRE » affiche « ✓ Nom » ; un toucher → notée.
3. Blocus : sous « Aujourd'hui », les matières du jour ; ⇄ → choisir samedi → les matières d'aujourd'hui et de samedi sont échangées, les étapes d'aujourd'hui changent de matière. ⇄ → « Remettre comme avant ».
4. Sur PC (Chrome/Edge) : Focus → ⧉ → la petite fenêtre s'ouvre ; aller dans une autre application : elle reste visible et le temps défile. Pause depuis la petite fenêtre → le Focus de l'app est en pause aussi.

## 09/12 (2) — Une seule série sur Jour, habitude acquise, « Après quoi ? », pause déclarée — index.html, netlify/functions/send-reminders.js

**Une seule série sur Jour**
- Retiré de Jour : la pastille « N j de série » de l'en-tête, les 🔥 des routines, de « Prochaine routine » et du titre Lecture (« · N J DE SUITE »).
- La seule série affichée sur Jour est le 🔥 de la barre « Journée tenue ». L'avertissement « ⚠ raté la dernière fois : pas deux » reste.
- Les séries de chaque routine restent visibles dans l'onglet Quêtes et dans la fiche de la routine.

**Habitude acquise** (`zaqEligible`, `zaqAnswer`, `zaqCheck`, champs `r.acq`, `r.autoQ`, `r.autoAskD`, `r.acqKept`)
- À partir de 30 jours de série, toutes les 2 semaines, après avoir coché une routine quotidienne : « « Nom » : tu le fais sans y penser ? » (1 à 5), en bas de la carte Routines. ✕ = pas maintenant (reposée 2 semaines plus tard).
- Deux réponses de suite à 4 ou 5 → fenêtre « SYSTÈME // HABITUDE ACQUISE ». « La garder dans ma liste » annule et ne repose plus la question.
- Une habitude acquise passe dans la ligne repliée « ✓ ACQUISES · n » (toucher pour déplier et cocher). Elle compte toujours pour la journée tenue, mais n'a plus de rappel, plus d'avertissement « pas deux », ni de pénalité (retard ou série rompue).
- Perdue après 7 jours prévus sans la cocher (jours de repos et de pause non comptés) : elle revient dans la liste avec son rappel, et la question repart de zéro.

**« Après quoi ? »** (`r.after`, `zancFieldHtml`)
- Formulaire de routine → « + Plus d'options » → « Après quoi ? (facultatif) » : Au réveil, Après Fajr, Après Isha, En rentrant, Avant de dormir, ✎ Autre (texte libre). Re-toucher la puce sélectionnée l'enlève.
- Affiché sous le nom de la routine (« Après Isha · 21:30 ») et repris dans le texte du rappel (« Après Isha · Étirements — dans 30 min »).

**Pause déclarée** (`STATE.pauses = [{from, to, why}]`, `zpsOn`, `modalPause`)
- Toucher la barre « Journée tenue » → « ⏸ Je fais une pause » : raison (Malade, Voyage, Examens, Autre), durée (1, 2, 3, 5 ou 7 j), à partir d'aujourd'hui. 14 jours de pause au plus par mois.
- Pendant la pause : barre bleue « ⏸ PAUSE · MALADE · J1/3 · 🧊 N j » avec « Reprendre » ; « 🧊 série gelée » à la place de « pas deux ».
- Les jours de pause ne cassent aucune série (routines, journée tenue) et ne comptent pas comme une absence (pas de « Te revoilà » juste après une pause). Pas de pénalité (eau, Focus, série rompue, retard). Ce qu'on coche compte normalement.
- Aucun rappel, dans l'app comme sur le serveur, sauf la prière et la fin d'un pomodoro lancé. Le serveur reçoit les pauses (`state.pz`) et compte l'absence à partir de la fin de la pause.
- Le lendemain d'une pause, pas de faux « raté la dernière fois » : un jour de pause ne compte pas comme un raté.
- « Reprendre » termine la pause hier (ou l'annule si elle commençait aujourd'hui). Le lendemain de la fin : toast « Pause terminée · Tes séries sont intactes ».

**Tests**
1. Jour : plus de « j de série » dans l'en-tête, plus de 🔥 dans les routines ni dans « Prochaine routine ». Quêtes → Routines : les 🔥 sont toujours là.
2. Modifier une routine → « + Plus d'options » → choisir « Après Isha » → Enregistrer : sur Jour, « Après Isha » en violet sous le nom. Rouvrir, re-toucher « Après Isha », Enregistrer : il disparaît. Essayer « ✎ Autre » avec un texte.
3. Toucher la barre « Journée tenue » → « Je fais une pause » → Malade, 3 j → la barre devient bleue « ⏸ PAUSE · MALADE · J1/3 ». Le lendemain, la série 🧊 n'a pas bougé. « Reprendre » → la barre redevient normale.
4. Pause en cours : aucune notification de routine, de plage ni d'objectif (la prière sonne toujours).
5. Rouvrir la pause après 14 jours utilisés dans le mois : message « Tu as déjà utilisé tes 14 jours ».
6. Habitude acquise (long à tester en vrai : 30 jours de série). Dans labo.html ou la console : mettre `streak = 30` à une routine non cochée, `autoQ = [{d:'2026-11-25', v:4}]`, `autoAskD = '2026-11-25'`, la cocher → la question apparaît ; répondre 4 → fenêtre « Habitude acquise », la routine passe dans « ✓ ACQUISES ».

## 09/12 — Carte des priorités, « Te revoilà », rappel du moment, toucher, raccourcis, rappels après une absence, Focus dans le sens horaire, Focus et calendrier sur PC — index.html, netlify/functions/send-reminders.js, netlify/functions/subscribe.js
Remplace le zip du 08/12 (il contient aussi ses changements). `APP_VERSION = '2026-12-09'`.

**Rappels après une absence (serveur)**
- L'app envoie au serveur le dernier jour où elle a été ouverte (aussi quand on la rouvre sans la recharger). Avec plusieurs appareils, le plus récent compte : ouvrir l'app sur le PC suffit pour que le téléphone ne te croie pas absent.
- Jours 2 et 3 sans ouvrir l'app : rappels habituels gardés (c'est le jour « ne rate pas deux fois »), plus un message le 2e jour vers 10 h : « Hier n'a pas compté. Ne rate pas deux fois : reviens aujourd'hui, « ta routine » pour commencer. »
- À partir du 4e jour : plus aucun rappel de routine, de plage ni d'objectif. Un seul message le 4e jour (« Reprends petit… »), le 7e (« Ton rang n'a pas bougé… ») et le 14e (« Dernier rappel : je me tais jusqu'à ton retour »), puis silence.
- Dès que l'app est rouverte, tout repart comme avant. Les anciennes versions de l'app (sans date d'ouverture) gardent les rappels habituels.
- La routine citée est une routine quotidienne prévue tous les jours (celle qui a la plus longue série en cours).

**Séances guidées : revenir en arrière**
- Sport : « ↶ Revenir à la série 2 » (ou « · Squat » si c'est l'exercice d'avant) sous les boutons, pendant une série, un repos et sur l'écran de fin. La série notée est annulée et ses valeurs restent affichées pour la corriger.
- Routine à étapes : « ↶ Étape précédente ».

**Focus**
- Cadran : le petit carré gris qui suivait le point lumineux a disparu (le halo du point était coupé en carré).
- Eau : une icône bouteille (module Eau actif) dans la rangée de boutons du Focus, en haut à droite du plein écran, et à côté de −30 s / +30 s pendant le repos d'une séance guidée. Elle ouvre l'écran d'eau (+250 / +500 / +750 ml) par-dessus, sans arrêter le minuteur ni le repos.
- Le cadran tourne dans le sens des aiguilles d'une montre : le point part de midi et l'arc restant se vide derrière lui (onglet et plein écran).
- Focus strict retiré (bouton, ligne de stats). Un Focus strict déjà activé est coupé au chargement. Le boss Seigneur du Scroll demande maintenant « une session entière sans quitter l'app ».
- Sur PC, Focus prend la même largeur que les autres onglets (avant : une colonne de 420 px au milieu de l'écran). Toujours une seule colonne : boss, invocations, armée des ombres et « Mes heures » s'élargissent ; le cadran garde sa taille, et la saisie « Cette session, je vais… », Démarrer / Pause et Options restent groupés sous le cadran (460 px max). Rien ne change sur téléphone ni en plein écran.

**Agenda**
- Sur PC, les cases du calendrier « Mon mois » font 52 px de haut au lieu d'être carrées (99 px) : le mois tient sur un écran (276 px au lieu d'environ 620). Sur téléphone, elles restent carrées.

**Sport : bibliothèque d'exercices**
- 111 exercices reconnus, même écrits autrement (alias : « DC », « RDL », « OHP », « chin-up », « squat bulgare », « tirage dorsal », « biceps machine »…). Chaque exercice a ses muscles principaux et secondaires, parmi 15 groupes (dont trapèzes, lombaires, adducteurs, arrière d'épaule). Un muscle qui ne fait que stabiliser un peu ne compte pas.
- Ajoutés le 09/12 (2e passe) : Crunch à la poulie (avec son propre nom, plus un alias de Crunch), crunch inversé, crunch obliques, bicycle crunch, toes to bar, hollow body, dead bug, V-up, essuie-glaces, flexion latérale, Pallof press, bûcheron / rotation buste, tirage bras tendus, rowing buste appuyé / machine, rack pull, soulevé de terre trap bar, front lever, landmine press, Y raise, rotation externe, équilibre sur les mains, curl inversé, Zottman, araignée, bayésien, squat sumo, fentes latérales, chaise, glute ham raise, pull-through, reverse hyper, wall ball, Turkish get-up, poussée de traîneau, battle rope, corde à sauter, jumping jacks.
- Sources, en 3 niveaux : (1) free-exercise-db, base publique de ~870 exercices, pour la plupart des entrées ; (2) résumés d'études EMG (pas les articles complets) : squat pieds larges (McCaw & Melrose 1999, Paoli 2009), trap bar vs barre droite, curl en prise pronation / neutre, abdos (haut et bas du grand droit ensemble) ; (3) anatomie fonctionnelle, sans source directe : hollow body, essuie-glaces, fentes latérales, chaise, wall ball, front lever, Y raise. Aucune étude trouvée sur le crunch à la poulie lui-même : abdos seuls, comme la base. Corde à sauter et reverse hyper s'écartent de la base (mollets, fessiers en principal) : jugement, confiance moyenne. « Rotation externe » allume l'arrière d'épaule par approximation. ExRx n'a pas pu être lu (accès refusé) et n'est plus cité.
- Corrigé : « Presse à épaules » était compté comme « Presse à cuisses ». « Reverse curl » / « curl inversé » passe de Curl poignets (avant-bras seul) à Curl inversé (biceps + avant-bras).

**Sport : ajouter un exercice (nouveau panneau)**
- « + Ajouter un exercice » ouvre un panneau dans la séance, à la place de la petite liste noire du téléphone (supprimée).
- Sans rien taper : tes exercices habituels avec ta dernière perf (« Dernière fois : 3 × 8 · 60 kg »). Dès qu'un exercice est dans la séance : d'abord ceux que tu fais d'habitude avec lui (« Souvent avec Développé couché »). Un nouveau sans historique voit « Pour commencer » (pompes, squat, développé couché, tractions, gainage, fentes, course).
- En tapant : nom, alias, abréviation (dc, rdl, ohp, sdt, hspu…), accents oubliés, mots dans le désordre, « l' » / « de » ignorés, et une ou deux fautes de frappe (« tracion » → Tractions). Tes exercices passent avant ceux de la bibliothèque ; ton exercice est aussi trouvé par les alias de la bibliothèque (ton « DC » sort en tapant « développé couché »).
- Une ligne de muscles qui défile (« Tout », Pectoraux, Épaules…) : filtre seul (« Abdos · tes exercices » puis les autres) ou combiné avec la recherche.
- Rien trouvé : « Créer « … » » avec les muscles au choix, facultatif (1 tap = principal ●, 2 = secondaire ◐, 3 = retiré ; si seulement des secondaires, le premier devient principal). Ces muscles sont enregistrés dans les réglages (synchronisés) et comptent dans « Muscles de la semaine ».
- Toucher un exercice l'ajoute avec ta meilleure perf pré-remplie : la ligne passe au vert ✓, puis « ✓ Ajouté : … ». Le panneau reste ouvert pour enchaîner et ne bouge pas sous le doigt. Les exercices à distance (course, vélo, natation…) s'ajoutent en mode Distance. ✕ en haut replie le panneau.
- Style Monarque : panneau en verre sombre, bord violet → émeraude, loupe dessinée, muscles en pastilles, en-têtes de section avec la barre violet → vert. Chaque ligne a une pastille de 3 lettres du muscle principal (PEC, DOS, QUA, ABS…), teintée par famille : violet = poussée, bleu = tirage, or = jambes, vert = tronc. La dernière perf est en vert, avec « hier » / « il y a 3 j » à droite.
- Un muscle tapé dans la recherche écarte les exercices qui ne le travaillent pas (« presse pecs » ne propose plus Presse à cuisses).

- **Muscles de la semaine**, dans le bilan « Ta semaine » (s'il y a eu au moins une séance) : un bloc « MUSCLES TRAVAILLÉS » montre le corps de face et de dos, et « Le plus : Épaules · Triceps · Pectoraux ». Le toucher (« Détail › ») ouvre « Sport // Muscles » :
  - le corps sur fond lumineux, « FACE » / « DOS » ; chaque muscle travaillé se voit (ambre clair), le plus travaillé est rouge vif, gris = pas travaillé ;
  - un muscle s'allume en entier (toutes les zones des abdos ensemble, etc.) ;
  - le podium #1 #2 #3 (séries de la semaine), « Pas travaillé » en pastilles, les exercices inconnus (pas comptés), « Détail par muscle » replié, et « ‹ Bilan » pour revenir.
- Rien d'autre dans l'app : on le voit dans le bilan du lundi, ou en allant le chercher.
- Tuiles du bilan aux couleurs Monarque (verre violet, chiffres blancs).

**Carte « Tes priorités du jour »**
- Un seul ✎ (en haut, pour changer les priorités). Pour modifier une quête : toucher son nom.
- Icône pomodoro ⏱ sur chaque priorité pas faite, comme dans Quêtes : ouvre Focus avec la quête liée.
- Mode « 1 par moment » : un moment passé dont la priorité n'est pas faite affiche « à rattraper ».

**Prochaine quête sans doublon**
- Quand la carte des priorités est affichée, la Prochaine quête ne répète plus une priorité : elle montre la prochaine routine, quête planifiée ou repas.
- S'il ne reste que des priorités : « ▲ Ta prochaine quête est dans tes priorités, plus haut » (touche = remonte à la carte). Rien ne disparaît.

**« Te revoilà » (retour après 4 h ou plus, le même jour)** — refait le 09/12 (2), puis tenu sur UN écran le 09/12 (3)
- Tout est visible sans défiler : 620 px sur un écran de 844 ; même sur un petit écran (360×640) avec 8 routines et 4 repas. Un seul bouton, en haut à droite : « Passer », qui devient « C'est noté ✓ » dès qu'on a coché ou ajouté quelque chose. Titre et sous-titre comme avant. Grand écran : noms des routines en entier (2 lignes) ; petit écran : une ligne, coupée avec « … ».
- Routines du jour en grille de 2, cochées sur place : rond qui se remplit en vert avec le ✓ qui se dessine, onde, « +XP » qui monte. Toutes faites → la carte passe au vert, « Toutes faites ✓ » avec un éclat.
- Eau en un tap : +150, +250, +330, +500 ajoutent directement ; la case « ml » + bouton bleu pour la quantité exacte (10 à 2 000 ml). La barre se remplit en animation ; « ↶ 330 ml » retire le dernier ajout. La fenêtre Eau ouverte par la bouteille (Focus, plein écran, séance guidée) garde le grand bloc.
- Repas (si Nutrition active) : protéines du jour (barre orange, verte une fois l'objectif atteint), les repas passés en onglets (✓ s'ils sont notés), le repas du moment sélectionné. 5 aliments habituels en un tap : d'abord ceux que tu notes le plus souvent à ce repas (3 dernières semaines), puis tes favoris. Re-toucher un aliment ajouté le retire. « Autre » ouvre la nutrition sur ce repas.
- La bande « moment » du haut ne recouvre plus la fenêtre : elle attend qu'on la ferme.
- La séance de sport n'y est plus (pas pertinente au retour) et ne déclenche plus la fenêtre.
- Pas le 1er jour, pas pendant l'initiation, pas si une autre fenêtre est ouverte. Désactivable : Réglages → Gameplay → « Le point au retour ».
- L'heure de dernière visite est gardée sur l'appareil (`localStorage 'zk-seen'`).

**Petit rappel du moment**
- Mode « 1 par moment » : à l'ouverture, une fois par moment et par jour, une bande en haut (« ☀️ APRÈS-MIDI · TA PRIORITÉ … », « + 1 à rattraper »). Elle part seule après 8 s. ⏱ = pomodoro sur la quête, toucher = aller à la carte.

**Réaction au toucher**
- Boutons, cases et lignes cliquables s'enfoncent légèrement à l'appui (propriété `scale`, coupée si « réduire les animations »).
- Réglages → Gameplay → « Vibrations » : coupe toutes les vibrations de l'app (elles existaient déjà, courtes). Sur iPhone, le navigateur ne vibre jamais.

**Carte d'initiation : une seule carte, une chose à la fois**
- La carte montre ce qu'il faut faire maintenant (« Maintenant : … »), puis la suite en une ligne (« Ensuite : un pomodoro, puis ta première séance »). Tout est calculé à partir des réponses du démarrage et des modules actifs : rien d'écrit en dur pour un profil.
- Les objectifs notés « Plus tard » au démarrage deviennent les quêtes de la carte (« Complète « … » », +10 XP chacun). La carte « À préciser » n'apparaît plus pendant l'initiation. Elle revient ensuite pour ce qui reste.
- « Crée ton premier objectif » n'est plus demandé quand des objectifs attendent d'être complétés. « Prochain déblocage » dit « complète « … » ».
- « Tiens ta première journée » n'est plus dans la carte : la barre Journée tenue, juste en dessous, le montre déjà. La quête compte toujours.
- Parcours « examens » et « projet » : un premier pomodoro est demandé une fois Focus ouvert.
- Après l'initiation, les quêtes liées aux réponses qui n'ont pas été faites (séance, pomodoro, livre, repas…) passent dans « ⭐ Quêtes bonus », avant les bonus généraux. Avant, elles disparaissaient.
- Le lien « ⚙ Choisir mes modules » quitte la carte (toujours dans Réglages ⚙ → Gameplay).
- **Fin de l'initiation : quand tes quêtes sont faites.** Avant, elle finissait dès que les 3 onglets étaient ouverts, même s'il restait des objectifs « plus tard » ou la séance du parcours. Maintenant il faut : les quêtes de tes réponses (examen, séance, livre, repas, eau, pomodoro…), les objectifs « plus tard » complétés ou retirés, et une journée tenue. Alors « Initiation terminée » (+30 XP). Les onglets, eux, s'ouvrent toujours au même rythme.
- En-tête de la carte : « ÉTAPES n/total » pendant l'initiation (faites / à faire, journée tenue comprise), au lieu de « DÉBLOCAGES n/3 ».
- ✕ à droite d'un objectif « plus tard » : le retirer, après confirmation. Si ton parcours ou un onglet en a besoin, la confirmation le dit (« Ta quête deviendra « Ajoute ton premier examen » »).
- « Voir toutes les étapes » : « TES QUÊTES » (toutes, dans l'ordre), puis « CE QUI S'OUVRE », et un lien « Masquer l'initiation ». « Tout ouvrir maintenant » n'apparaît que tant qu'un onglet reste fermé.
- Les onglets tous ouverts, les anciens rappels du début (bannière « priorités de demain », fenêtres du moment) suivent la règle d'après l'initiation, même si elle n'est pas finie.
- Vérifié automatiquement sur 57 combinaisons (1, 2 ou 3 parcours ; objectifs remplis, « plus tard » ou retirés) : l'initiation ne finit jamais avec une quête en attente, ne reste jamais bloquée sans rien à faire, l'en-tête correspond toujours aux pastilles.
- Vérifié automatiquement sur 46 combinaisons de réponses (1, 2 ou 3 parcours, objectifs remplis ou « plus tard ») : jamais de quête en double, jamais une chose déjà faite, toujours une quête pour l'onglet suivant, aucun texte cassé. Sur l'écran Jour du 1er jour, les tâches commencent à 636 px au lieu de 914.

**Raccourcis écran d'accueil (Android)**
- Appui long sur l'icône de l'app installée : Eau, Repas, Séance, Focus (`?go=eau|repas|seance|focus`).
- Il faudra peut-être désinstaller puis réinstaller l'app pour que les raccourcis apparaissent. iPhone : pas de raccourcis pour les apps web.

**Vérification complète (corrections du même jour)**
- Réaction au toucher : la règle ne remplace plus les transitions déjà posées sur les boutons et les cases (couleur, case qui se coche).
- Réaction au toucher : les grands boutons s'enfoncent à peine (98,5 %), et les cartes entières cliquables (initiation, prière) ne bougent plus quand on touche un bouton à l'intérieur.
- « Te revoilà » ne s'ouvre pas pendant une séance guidée ni pendant un Focus en cours. Le rappel du moment attend la fin d'une séance guidée, sans s'empiler.
- Prochaine quête : la « première action » du démarrage n'est plus répétée si elle est aussi une priorité.
- Vocabulaire unifié sur « priorités » : quête bonus « Fixe tes priorités de demain », bannière et notification du soir « Tes priorités de demain ? », bouton « Fixer mes priorités de demain », guide, boss Voleur de Matins (« une de tes priorités du jour »).
- Initiation : un examen noté « Plus tard » au démarrage donne la quête « Complète « nom » » (au lieu de « Ajoute ton premier examen »), qui ouvre ce même examen. « Prochain déblocage » dit la même chose. « À préciser » d'un examen : « Il manque les chapitres et la date » (au lieu de « la cible »).
- « ROUTINES (1 restante) » au singulier.
- « À préciser » : un objectif complété depuis la carte en disparaît tout de suite. Avant, il restait affiché jusqu'au rendu suivant, et « Compléter » sur la ligne restante pouvait ouvrir l'autre objectif.
- Démarrage, objectif sport : « 12 séances ce mois » (ou « 3 séances cette semaine ») pré-remplit la cible et l'échéance du formulaire. Avant, il fallait réécrire le chiffre déjà tapé.

**Comment vérifier**
1. Jour avec des priorités « 1 par moment » : un seul ✎, ⏱ sur chaque priorité pas faite, « à rattraper » sur les moments passés ; la Prochaine quête ne répète pas la priorité.
2. Toucher le nom d'une priorité → fenêtre de modification. ⏱ → onglet Focus, quête liée (comme dans Quêtes).
3. Ouvrir l'app le matin, revenir 4 h plus tard → « Te revoilà » : tout tient sans défiler. Cocher une routine : le rond passe au vert avec l'animation et « +XP ». Eau : « +330 » → +330 ml tout de suite ; taper 175 dans « ml » puis le bouton bleu → +175 ml ; « ↶ » retire le dernier. Repas : toucher un aliment → vert, protéines qui montent ; le re-toucher → retiré. « Passer » devient « C'est noté ✓ » après la 1re action, et ferme.
4. Changer de moment (12 h, 18 h) puis rouvrir l'app → la bande en haut, une seule fois.
5. Réglages → Gameplay : « Vibrations » et « Le point au retour ».
6. Android, app installée : appui long sur l'icône → 4 raccourcis.
7. Démarrage « Reprendre le sport », objectif « 12 séances ce mois » : le formulaire arrive avec 12 et la fin du mois. « Plus tard », puis « Compléter » depuis Jour : la ligne disparaît dès l'enregistrement.
8. Nouveau compte (bêta), « examens » + « sport », les 2 objectifs en « Plus tard » : la carte dit « Maintenant : fais ta première action. Ensuite : tes 2 objectifs à compléter… » ; pas de carte « À préciser ». Après la 1re action : les 2 objectifs dans la carte. Toucher « 12 séances ce mois » → formulaire rempli → Ajouter → +10 XP, la ligne part.
9. Même compte : ✕ sur l'objectif examen → la confirmation annonce « Ajoute ton premier examen » ; Retirer → la carte le demande. Faire ensuite l'examen, un pomodoro, la séance et tenir la journée → toast « INITIATION TERMINÉE +30 XP », la carte disparaît. Tant qu'il reste une quête, la carte reste, même avec les 3 onglets ouverts.
10. Console : zéro erreur JS au chargement.
11. Focus : lancer une session, regarder le point au bout de l'arc : plus de carré gris autour.
12. Module Eau actif : Focus → icône bouteille → « Tu as bu combien ? » s'ouvre, choisir 250 ml → « Ajouter » → le total monte, le minuteur continue. Pareil en plein écran, et pendant le repos d'une séance guidée.
13. Séance guidée : 1re série faite → pendant le repos, « ↶ Revenir à la série 1 » → la série est à refaire avec les mêmes chiffres. Aller jusqu'à l'écran de fin → « ↶ Revenir à la série 2 · nom » marche aussi.
14. Absence : impossible à tester en moins de 2 jours sur téléphone. Testé en simulation sur 3 semaines (serveur simulé) : 10/12 et 11/12 rappels normaux ; 12/12 rappels normaux + « Hier n'a pas compté… » ; 13/12 rappels normaux ; 14/12 « 4 jours sans toi… » seul ; 17/12 « Une semaine… » ; 24/12 « Dernier rappel… » ; puis plus rien jusqu'au 31/12. Deux appareils du même code, PC ouvert la veille : rappels normaux, pas de message d'absence.
15. Après la mise en ligne : Netlify → Functions → send-reminders → les logs ne doivent montrer aucune erreur.
16. Focus : lancer une session de 25 min ; après environ 6 min, le point est vers 3 h (à droite), pas vers 9 h. Pareil en plein écran.
17. Focus au repos : « Options » n'affiche plus « strict », et le bouton Focus strict a disparu.
18. Bilan « Ta semaine » (le lundi, ou le bouton « Voir mon récap de la semaine ») avec au moins une séance la semaine passée : le bloc « MUSCLES TRAVAILLÉS » montre le corps. Le toucher → la fenêtre Muscles avec le podium. « Détail par muscle » → les chiffres. « ‹ Bilan » → retour. Sur iPhone, vérifier que le corps s'affiche bien en couleur.
19. Séance de sport → « + Ajouter un exercice » : le panneau s'ouvre, le clavier ne s'ouvre pas. Tes exercices habituels sont listés avec leur dernière perf. Toucher l'un d'eux : il est ajouté avec ta meilleure perf, la liste se met à jour (« Souvent avec … »).
20. Taper « tracion » → Tractions. Taper « dc » → Développé couché. Taper « crunch » → Crunch à la poulie (ou ton propre nom) dans la liste.
21. Toucher « Abdos » dans la ligne de muscles → tes exercices d'abdos puis les autres. Taper « crunch » en gardant Abdos → la recherche reste filtrée.
22. Taper un nom inconnu (« Machine pec Technogym ») → « Créer », choisir Pectoraux (1 tap) et Triceps (2 taps), toucher « Créer » : l'exercice est ajouté. Après la séance, il apparaît dans « Muscles de la semaine ».
23. Sur PC : onglet Focus → les blocs ont la même largeur que dans Jour ou Quêtes ; le cadran est centré, Démarrer n'est pas étiré sur toute la largeur. Sur téléphone, Focus est identique à avant.
24. Sur PC : Agenda → « Mon mois » : cases plus larges que hautes, le mois entier visible sans défiler. Sur téléphone : cases carrées, comme avant.

## 08/12 — Priorités par moment, barres qui se remplissent, moment « Journée tenue » — index.html
Remplace le zip du 07/12 (il contient aussi ses corrections).

**Priorités du jour (3 non-négociables ou 1 par moment)**
- Fenêtre « TES PRIORITÉS » : ligne « Choisir » sur Jour, 🌙 dans Quêtes, ou la bannière du soir.
  - En haut : Aujourd'hui / Demain (par défaut : aujourd'hui avant 18 h, demain après).
  - Mode : « 🌟 3 non-négociables » (comme avant) ou « 🌗 1 par moment » : coche une quête, puis Matin / Après-midi / Soir sous la quête (un seul par moment ; choisir un moment déjà pris échange les deux).
- Jour : carte « Tes priorités du jour » (« EN 3 MOMENTS · x/3 » ou « NON-NÉGOCIABLES · x/3 »), le moment en cours marqué « maintenant », ✎ pour changer. Sans priorité : une ligne « Choisir » (✕ = pas aujourd'hui), cachée le 1er jour et pendant l'initiation.
- Prochaine quête : « PRIORITÉ DU MATIN / DE L'APRÈS-MIDI / DU SOIR » (celle du moment en cours d'abord).
- Fixer demain ne fait plus disparaître les priorités d'aujourd'hui (avant : la carte du jour disparaissait dès qu'on choisissait demain le soir).
- Une priorité faite compte pour la journée tenue (déjà le cas pour toute quête : rien de plus, pas de double compte). Aucun nouveau rappel par moment (horaires encore à valider).

**Barres qui se remplissent**
- Objectifs, compétences, XP du chasseur, plan de révision : une barre qui a monté se remplit (0,9 s) au lieu de sauter, y compris en revenant plus tard sur l'onglet et dans la fiche d'examen. Une barre qui baisse change sans animation.

**Objectif qui avance, dans l'écran « Validé »**
- Quand tu finis une étape d'objectif ou une étape de révision d'examen, l'écran « Validé » montre la barre de l'objectif : « 🎯 Examen de maths 37 % → 40 % », la part de cette étape se remplit en blanc, avec « 12/30 étapes de révision ». Même chose pour « ÉTAPE 2/5 FRANCHIE » et « CHAPITRE TERMINÉ ».
- Une étape de révision simple a maintenant son écran « RÉVISION » (1,6 s ; avant : seulement l'onde autour de la case).
- Le bandeau en bas de l'écran essayé dans la première version du 08/12 est retiré.

**Journée tenue**
- Pas de changement : la notification « JOURNÉE TENUE » reste comme avant (l'écran doré essayé dans la première version du 08/12 est retiré).

**Glisser entre les onglets**
- Glisser le doigt de côté au milieu de l'écran : la page suit le doigt ; lâché après ¼ de largeur (ou geste rapide), l'onglet voisin arrive par le côté, sinon la page revient. Dans Quêtes et Progrès, les sous-onglets passent d'abord, puis l'onglet principal voisin (ordre de la barre du bas, onglets verrouillés sautés). Au bout de la barre : effet élastique.
- Ignoré : départ à moins de 24 px du bord (geste retour du téléphone), champs de saisie, zones qui défilent de côté, sélecteur de l'armée des ombres, carte de chasseur, fenêtre ou écran « Validé » ouverts. Avant : seulement entre sous-onglets, sans suivre le doigt.

**Autre**
- APP_VERSION = '2026-12-08' (affichée dans les retours des bêta-testeurs).

**Comment vérifier (téléphone)**
0. Glisse de droite à gauche au milieu de Jour : Quêtes arrive ; continue : Routines, Objectifs, Sport, Agenda… Un geste court ou parti du bord ne change rien.
1. Jour → « Choisir » → « 1 par moment » → coche 3 quêtes, règle leur moment → Valider : la carte apparaît, le moment en cours est marqué.
2. Coche une étape de révision d'un examen, ou une étape d'objectif : l'écran « Validé » montre « 🎯 objectif x % → y % » et la barre avance. Va sur Quêtes → Objectifs : la barre se remplit.
3. Atteins ton minimum du jour : simple notification « JOURNÉE TENUE », comme avant.
4. Après 18 h, choisis les priorités de demain : celles d'aujourd'hui restent sur Jour.

## 07/12 — Plan de révision sans Agenda, XP Focus sans double compte — index.html
- XP Focus (tous les styles) : le bonus Focus du Pomodoro (30/11) fait monter la compétence Focus, mais ne compte plus une 2e fois pour le niveau de chasseur, l'XP totale ni « XP gagnée » du jour. Avant : une session liée à une quête comptait double pour le rang (25 min = 40 XP au lieu de 20). `addSkillXP(key, xp, null, true)` = compétence seule.
- Plan de révision sans le module Agenda (l'onglet Agenda n'existe pas) :
  - après « Pas maintenant » ou « Supprimer le plan », la carte « Créer mon plan de révision » est sur l'écran Jour (avant : nulle part) ;
  - le titre de la carte du plan sur Jour ouvre « Gérer le plan » : le panneau de l'Agenda dans une fenêtre (Mon rythme, + Ajouter une étape, Remettre, Supprimer le plan). Avec l'Agenda, il ouvre l'Agenda comme avant (avant, sans Agenda, ce titre ne menait nulle part) ;
  - les textes disent « depuis l'écran Jour » au lieu de « depuis l'Agenda » quand l'Agenda est éteint.
- Après « Pas maintenant », la question revient une fois si un NOUVEL examen avec date et chapitres apparaît (« Nouvel examen : … »), jamais pour ceux déjà proposés (`STATE.pomo.zr.no`). Un refus fait avec la version du 30/11 ne relance rien pour les examens déjà là.
- « hors plan » n'apparaît dans la fiche de l'examen que si un plan est en cours.
- « Ajouter une étape » : changer d'examen garde le nom et le type déjà saisis.
- À vérifier (module Agenda éteint) : créer un examen avec date et chapitres → « Pas maintenant » → la carte est sur Jour ; « Créer mon plan » → toucher le titre de la carte du plan → la fenêtre de gestion ; finir une session de focus liée à une quête → le niveau de chasseur prend l'XP une seule fois, Focus et la compétence de la quête montent.

## 30/11 — XP Focus à chaque session, plan de révision sur demande — index.html
- Pomodoro (tous les styles) : chaque session terminée donne aussi de l'XP à la compétence Focus, en plus de celle de la quête, de l'examen ou du livre liés (avant : Focus ne recevait l'XP que si c'était la compétence choisie et qu'aucune quête n'était liée). Même montant que la session (combo compris). Si la compétence de la session est déjà Focus, rien n'est ajouté (pas de doublon). Le bonus de cycle reste sur la compétence de la session. L'XP totale et du jour comptent les deux : une session liée à une quête rapporte donc 2 × l'XP de la session au total. « Monte avec » (Stats) cite « sessions de focus » pour Focus ; l'écran Focus affiche « XP VERS : Apprentissage + Focus ».
- Plan de blocus / de révision (bêta) : il ne se crée plus tout seul. Quand un examen a une date et des chapitres, une fenêtre « Un plan de révision ? » demande : « Oui, créer le plan » ou « Pas maintenant ». Sans oui, rien n'est calculé : ni carte sur Jour, ni étapes dans l'Agenda, ni quêtes du plan. Après « Pas maintenant », l'Agenda garde une carte « Créer mon plan de révision ». La fenêtre n'apparaît que sur Jour ou Agenda, jamais pendant une session ni pendant l'initiation. Un plan déjà en cours est gardé sans redemander. Réglage : `STATE.pomo.zr.ok` (true = accepté, false = refusé, absent = pas encore demandé).
- Plan modifiable à volonté (Agenda > Mon plan) : « 🗑 Supprimer le plan » (confirmation ; examens, chapitres et XP restent ; les quêtes du plan non faites sont retirées ; le plan se recrée depuis la carte de l'Agenda). Dans la fiche d'une étape : « 🗑 Retirer du plan » (l'étape sort du calcul et de ses quêtes mais reste dans la fiche de l'examen, marquée « hors plan », XP intacte ; `it.zpOff`) ; « ↺ Remettre N étapes retirées » les remet. « + Ajouter une étape » : examen, chapitre, théorie ou exercices, nom ; l'étape est aussi dans la fiche de l'examen.
- À vérifier : lier une session à une quête puis la finir (Stats : Focus et la compétence de la quête montent) ; créer un examen avec date et chapitres (la fenêtre s'ouvre, rien dans l'Agenda avant le oui) ; « Pas maintenant » puis la carte de l'Agenda.

## 28/11 (6) — Pénalités sans dette, compétences, blocus réorganisable, Pomodoro — index.html
- Pénalités (TOUS les styles) : une pénalité s'arrête à 0 (ex. 0 / 120), elle ne crée plus de dette. Avant, la dette (eau ratée → Nutrition, chaque nuit) absorbait les gains suivants : « +60 aujourd'hui » mais la barre restait à 0. Les dettes déjà accumulées sont effacées une fois au chargement (`settings.noPenaltyDebt`). Décocher une action après un passage de niveau garde sa dette (sinon cocher/décocher = XP infinie) ; Stats l'affiche en Monarque.
- Compétences (tous les styles) : « Monte avec » cite aussi « hydratation » (l'eau donne de l'XP à sa compétence, Nutrition par défaut, mais ce n'était écrit nulle part).
- Agenda (Monarque) : les étapes du blocus du jour sont réparties sur TOUTES les plages « Étude » du jour (au prorata de la durée, matières groupées), plus seulement la 1re. Toucher une plage → « Étapes du blocus de ce créneau » : ✕ pour en retirer une, « + Mettre une étape du blocus ici… » pour en mettre une (sur n'importe quelle plage, même Travail). Gardé par jour (`schedule.zpPin`).
- Score du jour : anneau sans carré (la lueur était un filtre CSS sur le cercle SVG, rendu en carré sur iPhone → posée sur le SVG entier ; même correction pour l'anneau Nutrition et le radar des stats).
- Pomodoro (Monarque) : quand la quête choisie (liée, ou tapée dans « Cette session, je vais… ») est liée à un examen, l'examen se coche tout seul ; si elle n'a pas d'examen (ex. travail), le menu « Pour un examen ? » disparaît.
- À vérifier : Stats > Nutrition (plus de blocage) ; Agenda avec 2 plages Étude, puis toucher une plage et déplacer une étape ; Focus : taper une quête de révision puis une quête de travail ; carte du score sur iPhone.

## 28/11 (5) — Score de productivité et blocus dans l'Agenda (Monarque) — index.html
- Score du jour (0 à 100) : routines du jour 30 · minutes de focus / objectif 25 · quêtes du jour 20 · étapes du blocus 15 · journée tenue 10. Ce qui n'est pas prévu ce jour-là ne compte pas (poids retiré, le reste ramené sur 100). Il remplace la carte « Tout est fait » sur Jour, avec le détail par ligne et « reste : … ». « Tout est fait. » seulement si tout est à 100 %.
- Progrès > Stats : « Score des 7 derniers jours » (barres + moyenne). Historique dans `stats.zmScores` (60 jours).
- Agenda : la 1re plage « Étude » d'un jour affiche « 📚 6 étapes du blocus · Analyse ×4 · Algèbre ×2 › » ; un toucher descend au plan.
- Vérification « rien ne se marche dessus » : aucune fonction, variable globale, id SVG ou animation en double ; classe `zp-fold` en conflit avec le bouton « Réduire » de la Prière → renommée `zpd-fold` ; zone du titre du Blocus qui passait sous le chevron « Replier » → corrigée. 0 chevauchement de boutons sur les 9 écrans à 390 px, 0 erreur JS.
- À vérifier : Jour une fois les routines faites (carte score) ; Stats ; Agenda avec une plage de type Étude.

## 28/11 (4) — Ergonomie, style Monarque seulement — index.html
Audit à 390 px : Agenda = 5,3 écrans (plan des 7 jours tout déplié), Jour = 2,9 écrans, « ? » de 20 px, « objectif ? » de 15 px de haut, ligne Focus de 20 px, + qui recouvre des boutons, créer une quête = 4 écrans avec « Suivant » à chaque fois.
- Créer une quête ou une routine : toucher une difficulté ou une compétence passe tout seul à l'écran suivant (plus besoin de « Suivant »). La compétence est présélectionnée d'après le nom (ex. « TP de mécanique » → Apprentissage, « séance de pompes » → Force).
- Jour : les modules Blocus, Routines, Hydratation et Nutrition se replient (chevron en haut à droite). Replié, il reste le titre, qui résume déjà (« HYDRATATION — OBJECTIF ATTEINT », « NUTRITION — ENCORE 78 G »). Mémorisé (`settings.zmFold`). Tout replié : 2,9 → 1,6 écran.
- Agenda : dans « Ce que tu fais, jour par jour », seuls Aujourd'hui (et les jours sans étape) sont dépliés ; les autres montrent « Analyse ×4 · Algèbre ×2 » et se déplient d'un toucher. Agenda : 5,3 → 3,6 écrans. Même chose dans « Tout mon plan ».
- Bouton + : s'il recouvre un bouton, il se range à moitié contre le bord droit (toujours touchable) au lieu de le cacher.
- Quêtes (Quêtes · Routines · Objectifs · Sport) et Progrès (Stats · Succès) : glisser le doigt à gauche / à droite change de sous-onglet.
- Zones tactiles : boutons de l'en-tête 40 px, ligne Focus, « objectif ? » agrandis.
- Valider une quête : « ✓ Nom · Quête validée · +35 XP · Annuler » pendant 5 s (avant : la quête disparaissait de la liste sans retour possible ; un toucher raté sur la case de 24 px suffisait). Pas pour les quêtes « à volonté » ni celles du plan de blocus.
- Quêtes : toucher le nom d'une quête ouvre sa fiche (avant : seules la case et ✎ réagissaient).
- Jour : la carte du haut dit « PROCHAINE ROUTINE » quand c'est une routine, « PROCHAIN REPAS » pour un repas (avant : « PROCHAINE QUÊTE » pour tout, alors que routines et quêtes sont deux notions distinctes).
- Réglages > Affichage (tous les styles) : « les 6 autres onglets » → « les autres » (il n'y en a plus que 5).
- Nutrition : « J'ai mangé (dîner) » depuis Jour ouvre la fenêtre directement sur le dîner (avant : fenêtre en haut, le dîner à 1 041 px, hors de l'écran).
- Nutrition : « + Aliment précis » montre d'abord les aliments notés ces 14 derniers jours (marqués ↺), au lieu de toujours poulet, dinde, steak…
- Agenda : la toute première plage est proposée du lundi au vendredi (avant : seulement le jour de création, ex. « Étude 9 h–11 h » le samedi uniquement).
- Pomodoro : « ⏭ Passer la pause » pendant la pause → la session suivante démarre tout de suite, le combo est gardé (avant : seulement Pause et Arrêter).
- À vérifier sur téléphone : Jour > « J'ai mangé » ; ajouter un aliment précis puis rouvrir la liste ; finir une session puis « Passer la pause » ; valider une quête puis Annuler ; toucher le nom d'une quête ; créer une quête (toucher = étape suivante) ; replier / déplier un module de Jour puis relancer l'app ; Agenda : toucher « Lundi » ; glisser sur Quêtes ; faire défiler Jour jusqu'à ce que le + passe sur « Lancer ».

## 28/11 (2) — Monarque v2 : refonte visuelle du style Monarque — index.html
Uniquement le style Monarque (classe `zm2` posée par applyVisualTheme ; pas en Ombre et or ni dans les autres styles).
- Fond plus profond (lueur violette en haut, verte en bas, trame de points), panneaux à bordure en dégradé violet → vert.
- Vert = accompli : journée tenue, « Tout est fait », cases cochées, « ✓ Fait » des objectifs, +XP, fin de barre d'XP. Violet = action.
- En-tête Jour : petites ombres qui montent ; « RANG D » n'est plus répété à côté du titre (déjà dans le portrait), plus de titre coupé sur 2 lignes.
- Barre « Journée tenue · Focus » : tient sur une ligne à 390 px (avant elle débordait de 36 px, la page se dézoomait et la barre du bas était coupée).
- Jour : chaque module a sa carte (Blocus violet, Routines vert, Hydratation aqua, Nutrition braise, Pomodoro indigo) au lieu d'un seul bloc.
- Quêtes / Routines : cartes compactes. Sous-onglets (Quêtes·Routines·Objectifs·Sport, Stats·Succès) : un seul contrôle segmenté.
- Agenda : modèles de semaine et examens du blocus en cartes. Stats : radar violet / vert, libellés lisibles. Fenêtres : bordure en dégradé, titre en Cinzel.
- Focus : CADRAN autour du minuteur (SVG : lunette, 60 graduations, disque en verre, anneau du temps restant à bouts arrondis, tête lumineuse). Désactivable : Réglages Pomodoro (⚙) > « Cadran autour du minuteur » (activé par défaut, réglage `settings.pomoDial`). Pas dans le plein écran. Sessions du jour = 4 orbes.
- Hydratation : bouteille plus grande (92 px au lieu de 58) avec reflet de verre (le reflet vaut pour tous les styles), boutons aqua.
- Nutrition : carte « braise », jetons de protéines brillants, repas en frise dans la fenêtre.
- À vérifier : Monarque, page Jour à 390 px ; Focus, lancer une session : l'anneau se vide, la tête suit ; ⚙ > couper le cadran → minuteur classique.

## 28/11 (3) — Nutrition plus fluide (tous les styles) — index.html
- Sous les jetons de Jour : « Un toucher = ajouté au déjeuner · tu peux annuler ».
- Après un jeton : bandeau « Shaker → déjeuner · Annuler » pendant 5 s (au lieu d'un simple toast).
- « ↺ Comme hier » sur la carte Jour quand le repas en cours n'est pas noté et qu'il l'était hier : un toucher, avec Annuler.
- Les 3 jetons affichés sur Jour sont les plus utilisés (compteur `u` sur chaque favori).
- À vérifier : toucher un jeton → Annuler le retire ; avec un repas noté hier et pas aujourd'hui → « Comme hier ».

## 28/11 — Plan de blocus : moins de matières par jour (bêta) — index.html
- Un jour du plan se concentre sur 2 matières au lieu d'une étape de chaque examen. Avant (5 examens, 5 étapes/jour) : « Analyse, Algèbre, Physique, Chimie, Anglais ». Maintenant : « 3 Analyse + 2 Algèbre », le lendemain « 3 Analyse + 2 Physique », etc.
- Nombre d'étapes par jour proche d'avant (4,3 → 4,6 en moyenne sur le scénario 5 examens). Avec des petits chapitres, un jour peut montrer 7 étapes pour un maximum de 5 (avant : 6), car le maximum se compte en étapes moyennes. Les matières tournent d'elles-mêmes (celle qui a avancé a moins de besoin le lendemain).
- Aucun examen en retard : « il manque X étapes » inchangé sur les 8 scénarios testés ; chaque examen finit son programme avant le début de sa marge, comme avant. Certains finissent plus tôt, d'autres un peu plus tard (Chimie : 11/12 → 17/12, marge le 30/12).
- 3 matières un jour seulement si les 2 choisies n'ont plus assez à faire ce jour-là (vu 1 jour sur ~40 dans 2 scénarios), ou si un examen est dans sa marge (reprises finales) : il est toujours servi. Une étape déjà faite aujourd'hui dans une autre matière reste comptée et ne change pas les matières du jour.
- Mon rythme : nouveau réglage « Matières par jour » : 1, 2 (par défaut), 3 ou Toutes (= l'ancien comportement).
- Inchangé : plan surchargé (examen le plus proche d'abord), 2 examens ou moins, jour léger, jour de rattrapage.

## 28/11 — Finitions visuelles et animations — index.html
- Couche ajoutée en fin de feuille de style, sans toucher aux 8 styles : chacun garde ses couleurs (elle utilise --glow, --ok…).
- Ouverture de l'app (pour tous) : les blocs arrivent en cascade, la barre du bas glisse, le bouton « + » apparaît. Changement d'onglet (bêta) : même cascade (700 ms au lieu de 260), dans le sens du changement. Un nouveau rendu pendant la cascade l'arrête au lieu de la rejouer.
- Barres de progression (XP, objectifs, compétences) : se remplissent à l'arrivée ; XP plus douce (0,9 s).
- Boutons : léger soulèvement au survol (ordinateur), enfoncement au toucher ; « + » tourne d'un quart de tour. Icône de l'onglet actif : petit rebond quand on change d'onglet.
- En-tête : halo qui respire doucement derrière le profil (pas en Manhwa, Épuré, Classique).
- Un peu de vert : les cases cochées passent au vert (--ok) en Monarque, Moderne et Classique ; le violet reste la couleur de l'action.
- Jour (Monarque, Ombre et or) : titres de section en semi-gras avec un trait d'accent, plus d'air entre les sections.
- Pro : chiffres à largeur fixe (XP, compteurs, minuteur), contour visible au clavier, barres de défilement fines, lissage des polices.
- « Réduire les animations » coupe tout ce qui précède.
- Sauvegarde de la version d'avant : index.backup-avant-refonte.html.

## 23/11 — Carte « Armée des ombres » (bêta) — index.html
- Le général (boss vaincu) apparaît dans la scène, à droite, avec l'étiquette « Général ». Avant, il était seulement compté dans le texte.
- Le sous-titre montre ce que contient l'armée (« 5 guerriers · 5 archers · 2 gardiens · 1 général ») ; la classe choisie est indiquée à part : « Prochaine ombre : Gardien ». Avant, « Gardiens Soldat » faisait croire à des gardiens absents de l'image.
- La dernière ombre n'est plus agrandie sans raison : la taille dépend seulement du rang (soldat, chevalier, élite).
- Petits écrans : la scène garde 2 ombres + le général, sans chevaucher le texte.

## 22/11 (6) — Objectifs séparés des quêtes (bêta) — index.html
- Onglet Quêtes : sous-onglets en haut « Quêtes · Routines · Objectifs · Sport » (seulement les modules allumés). L'app retient le dernier ouvert.
- Jour : « Aujourd'hui » vient d'abord. Les objectifs passent en bas, une ligne chacun (nom, barre, %, J-x) ; toucher = fiche de l'objectif ou de l'examen ; « Tout voir › » ouvre Quêtes → Objectifs.
- Effet mesuré (utilisateur avec 4 objectifs et 5 routines) : la 1re case à cocher passe de 1 432 à 693 px à 393 px (visible sans défiler), et de 1 631 à 766 px à 320 px. Jour passe de 2,9 à 2,4 écrans.
- La quête d'initiation « Fais avancer un objectif » ouvre directement Quêtes → Objectifs.

## 22/11 (5) — Corrections de l'analyse du 22/11 (bêta sauf mention) — index.html
- Quêtes bonus : elles se cochent enfin (la vérification n'était jamais appelée depuis le 19/11). La carte tient sur une ligne, « ⭐ Quêtes bonus 2/4 », et s'ouvre d'un toucher.
- Prénom dans tous les thèmes : Moderne, Classique (« MOUSTAPHA ZENKAI ») et Épuré (« Bonjour, Moustapha ») ; Manhwa : taille adaptée à la longueur, plus de prénom coupé.
- Fin du démarrage : un seul bandeau « Bien joué · 4 récompenses · +20 XP · écusson Initié » au lieu de 4 à la suite.
- En-tête pendant l'initiation : « 0j » caché tant que la série est à 0, rang resserré.
- Bouton « + » flottant : 48 px au lieu de 56, un peu plus au bord.
- Pour tous : la version affichée dans les retours devient « 2026-11-22 » (elle restait à « 131 »).
- Formulaires sous 360 px : l'intitulé au-dessus du champ.
- Examens dans Quêtes : nom en entier ; la suppression se fait dans la fiche de l'examen (elle y était déjà).
- Thème Classique : texte secondaire plus clair (contraste 5,6). Manhwa : la lettre du prochain rang est lisible.
- Quêtes : les quêtes d'abord, puis objectifs, routines et sport.
- Astuces 💡 en une phrase.
- Petits écrans : la barre « Journée tenue · Focus » passe sur 2 lignes au lieu de déborder quand la journée est tenue.

## 22/11 (3) — Progrès → Stats (bêta) — index.html
- Carte de rang plus basse : écusson moyen (112 px) à côté du titre, « RANG C », « Rang B au niveau 22 » et la barre des rangs, puis « Ma progression » et « Ma carte de chasseur ». Environ 2 fois moins haute qu'avant.
- Ordre : rang, puis « Répartition des stats » (graphique), puis « Tes compétences », puis la gestion des compétences.
- En-tête compact des autres onglets : boutons son et réglages à 34 px, l'en-tête tient sur une ligne même à 320 px.

## 22/11 (2) — Textes qui passaient à la ligne (bêta) — index.html
Cause : le 19/11, les petits textes sont passés à 12 px minimum et les boutons à 40 px. Les libellés en capitales gardaient leur grand espacement, et les boutons prenaient la place des noms.
- En-tête : « AGUERRI » et « RANG C » ne se coupent plus au milieu (sur un écran étroit, « RANG C » passe entier à la ligne) ; boutons son et réglages à 34 px.
- Libellés en capitales (sous-titres, « Journée tenue », compteurs) : espacement réduit, ils tiennent sur une ligne.
- Objectifs : la ligne garde le nom, J-x et ✎ ; « Supprimer l'objectif » est dans la fiche (✎). Le nom a toujours au moins 150 px.
- Quêtes : la ligne garde ⏱ et ✎ ; « Reporter à demain » et « Supprimer » sont dans la fiche (✎). Les noms ne s'écrasent plus sur 5 à 10 lignes.
- Boutons de ligne à 34 px, avec une zone de toucher élargie à 42 px.
- Très petits écrans (≤ 340 px) : la barre « Journée tenue · Focus » tient dans son cadre.

## 22/11 — Barre d'onglets lisible (bêta sauf mention) — index.html
- Stats, Succès et Journal sont réunis dans un onglet « Progrès » (5 onglets au lieu de 7 : Jour, Quêtes, Agenda, Focus, Progrès). En haut de Progrès, trois boutons Stats / Succès / Journal ; l'app retient le dernier ouvert. Ils se débloquaient déjà ensemble pendant l'initiation.
- Vérifié de 320 à 393 px de large, sur les 8 thèmes : aucun nom coupé ni chevauché (avant, à 320 px : « Quêtes », « Agenda », « Succès », « Journal » coupés).
- Pour tous : la barre du bas prend le nombre réel d'onglets (avant : 7 colonnes même quand l'Agenda ou le Focus étaient éteints). Très petits écrans : la ligne « Journée tenue · Focus » ne dépasse plus de l'écran.

## 19/11 (6) — Confidentialité, lisibilité, haut de Jour, « Plus tard », rappels (bêta sauf mention) — index.html, confidentialite.html, beta.html
- Nouvelle page `confidentialite.html` (à mettre à la racine du site, à côté d'index.html) : ce qui reste sur le téléphone, ce qui part sur le serveur, qui y a accès, combien de temps, comment tout supprimer. Liens depuis l'Éveil (« En continuant, tu acceptes… »), l'écran du code, Réglages → Données et la page bêta. Contact à remplir (`ZK_CONTACT` dans index.html, `CONTACT` dans confidentialite.html).
- Bouton « 💬 Un bug, une idée ? » (Réglages) : s'affiche dès que `ZK_CONTACT` est rempli ; il ouvre ton e-mail ou ton Instagram avec la version de l'app.
- Lisibilité : plus aucun texte sous 12 px (avant : 60 à 82 % des textes de Jour, Quêtes, Succès, Journal). Seuls restent les « ? » ronds (11 px) et les chiffres des graphiques.
- Haut de Jour : bandeau d'installation sur une ligne (« 📲 Installer l'app ») ; sur Android, l'installation se fait d'un geste ; ailleurs, la consigne s'ouvre au toucher. Il n'apparaît plus que sur Jour.
- Pendant l'initiation, en-tête compact avec le prénom (la grande carte de rang revient après) : la carte d'initiation remonte d'environ 80 px.
- Rappels : après la 1re action, une ligne « 🔔 Active les rappels » active les notifications d'un geste. ✕ = plus tard (revient 3 jours après), 2e ✕ = jamais.
- Cartes d'objectif et de quête : « CT/MT » → « Court terme / Moyen terme », la lettre → « Diff. C » (difficulté, détail au survol).
- Démarrage : « Plus tard » sur chaque formulaire d'objectif. L'objectif va dans une carte « À PRÉCISER » sur Jour (Compléter / ✕). Un formulaire fermé sans enregistrer y va aussi.
- Après l'initiation : carte « QUÊTES BONUS » facultative (non-négociable de demain, 3 journées d'affilée, rappels, carte de chasseur), +10 XP chacune, masquable.
- Focus : pendant une session, plus d'astuce, plus d'en-tête ni de bandeau, plus de « + » flottant : Pause et Arrêter restent au-dessus de la barre d'onglets.
- Cibles tactiles : boutons d'icône, petits boutons, onglets et choix de Réglages à 40 px minimum ; cases, interrupteurs et « ? » avec une zone de toucher élargie.
- Succès : 12 écussons, puis « Voir les N autres ».
- Saisies : date d'examen passée → avertissement (2e « Enregistrer » pour garder) ; plus de 30 chapitres → message au lieu d'une coupe silencieuse ; cible 0 ou négative refusée avec message ; poids visé = poids actuel → « C'est ton poids actuel ».
- Pour tous : « 2 / semaine »… (rythme sportif) n'ont plus le fond blanc du navigateur ; niveau et encouragements du Serment venant du serveur affichés comme nombres seulement ; compte à rebours « J-x » juste aussi la semaine du changement d'heure.

## 19/11 (5) — 2e analyse : 8 jours d'affilée, petits écrans, annulations, suppression (bêta sauf mention) — index.html
Un nouvel utilisateur suivi 8 jours (un jour sauté, l'app laissée ouverte à minuit), écrans de 360 px, toutes les façons de quitter le démarrage, liens d'invitation (Android, iPhone, Instagram), suppression d'un examen en cours. Corrigé :
- Démarrage : toucher à côté le fermait, et il ne revenait jamais, même après rechargement (aucun module, aucun objectif). Il ne se ferme plus par erreur, et s'il a été interrompu il revient à la prochaine ouverture.
- Démarrage : annuler un formulaire d'objectif passe à l'objectif suivant (avant : les suivants étaient perdus).
- App restée ouverte à minuit (pour tous) : le jour change tout seul dans la minute (avant : « +53 XP auj. » et « Journée tenue » de la veille restaient affichés, et les actions après minuit comptaient pour la veille, tant que l'app n'était pas masquée puis rouverte). Le bilan de la semaine s'ouvre aussi dans ce cas le lundi.
- Bilan de la semaine : « journées tenues » compte les jours depuis ton arrivée (avant : « 2/7 » pour quelqu'un arrivé le jeudi).
- Sécurité des données (pour tous) : si la sauvegarde principale est introuvable au démarrage alors que des sauvegardes automatiques existent, l'app reprend la plus récente au lieu de repartir de zéro.
- Petits écrans : les boutons de la fenêtre « Un module pour toi ? » ne débordent plus (« L'activer » en grand, puis « Pas pour moi » / « Plus tard ») ; boutons du Focus sur deux lignes si besoin ; Nutrition : « Calories » et « objectif ? » ne se chevauchent plus.
- « 1 séances », « 1 livres », « 1 jours » → « 1 séance », « 1 livre », « 1 jour ».

## 19/11 (4) — Audit complet : même genre de problèmes cherchés partout (bêta) — index.html
Les 6 parcours du démarrage rejoués de bout en bout (examens, sport, journées, lecture, manger, projet, et sport + manger), et chaque quête d'initiation ouverte comme depuis la carte. Corrigé :
- Journée tenue : faire avancer un objectif à la main (compteur +, palier coché, pesée) compte aussi comme une action (une par objectif). La fenêtre « Journée tenue » liste tout ce qui compte.
- Quêtes d'initiation qui menaient au mauvais endroit : « Atteins ton objectif d'eau » ouvrait Quêtes, où l'eau n'est pas (maintenant : la carte Hydratation de Jour s'affiche et brille) ; « Ajoute ton premier examen » ouvrait la liste de tous les types (maintenant : le formulaire Examen) ; « Fais ta première action » ne faisait rien (maintenant : la prochaine quête brille).
- Projet en étapes : une étape tapée sans toucher « + » est gardée à l'enregistrement (avant : « Ajoute au moins un palier » et l'objectif n'était pas créé). Consigne claire dans le formulaire du démarrage ; « Aucune sous-tâche » devient « Aucun palier pour l'instant : écris une étape, puis + ».
- Les objectifs du démarrage prennent la compétence de la réponse (lecture → Apprentissage, manger → Nutrition, journées → Discipline) ; avant, ils allaient tous sur Focus.
- « Perdre 5 kg » au démarrage : en tapant ton poids actuel, la cible se calcule seule (84 → 79).
- Paliers entiers pour les livres et les jours de protéines (avant : « Prochain palier : 2,5 jours »).
- Premier jour : l'eau affiche « Objectif du jour : 3000 ml » au lieu de « En retard de 1950 ml » à quelqu'un qui vient d'arriver.
- Suggestions qui doublaient une quête d'initiation : lecture → « Lire 5 pages maintenant » (au lieu de « Choisir mon livre », déjà demandé par « Ajoute le livre que tu lis ») ; manger → « Une portion de protéines à chaque repas » et « Faire ma liste de courses » (au lieu de « Noter mon repas », déjà une quête).
- Analyse du joueur (Succès) : « — » tant qu'il n'y a rien à mesurer (avant : « 100 % » de complétion et « Focus » catégorie la plus productive à 0 XP).

## 19/11 (3) — Lecture, journée tenue, nutrition, séance, compétences (bêta) — index.html
- Lecture : bouton « ▶ Je commence à lire · 25 min » sur le livre pas encore commencé, et « Lire 25 min » dans sa fiche, même pendant l'initiation (avant : aucun bouton tant que le Focus était fermé). Commencer à lire ouvre le Focus pour le livre. Sans module Focus : « 📖 Je commence à lire ».
- Journée tenue : avoir lu aujourd'hui (pages ou session de lecture), chaque livre fini et chaque repas noté comptent comme des actions (avant : finir un livre ne comptait pas). La quête « Tiens ta première journée » affiche « 1 sur 2 actions aujourd'hui » et ce qui compte.
- Nutrition : « Estimer » devient « ✓ J'ai mangé » (et « ✓ J'ai mangé ça » après avoir choisi la taille du repas) ; le repas noté s'appelle « Mangé · repas normal · ~25 g de protéines ». Dans Jour : « ✓ J'ai mangé (dîner) ».
- Nouvel objectif « 🍗 Protéines » : il avance chaque jour où l'objectif de protéines est atteint. Conseillé au démarrage pour « Mieux manger » (ou un texte avec « manger », « repas »…). Le créer allume Nutrition.
- Première séance en deux touches : type + durée, « ✓ Séance faite » ; « Détailler les exercices » ouvre le formulaire complet.
- Stats : « Tes compétences » en liste, avec le rang, le niveau, l'XP jusqu'au niveau suivant, l'XP gagnée aujourd'hui et ce qui fait monter chaque compétence (d'après tes réglages).

## 19/11 (2) — Objectif « Livres lus » relié à Lecture (bêta) — index.html
- Nouveau type d'objectif « 📖 Livres lus » : il avance tout seul à chaque livre marqué « fini » dans Lecture (comptés à partir de la création de l'objectif). Exemples : « Lire 12 livres cette année », « Finir 1 livre ce mois ».
- Démarrage : avec « Lire plus », ou si l'objectif contient « livre », c'est ce type qui est conseillé ; la cible est tirée du texte (« Lire 12 livres » → 12).
- Créer un objectif « Livres lus » allume le module Lecture s'il était éteint (sinon rien ne le ferait avancer).
- Source aussi disponible dans le formulaire : « Livres finis (module Lecture) ».

## 19/11 — Retours sur la simulation d'un nouvel utilisateur (bêta) — index.html
Parcours rejoué avec de vrais touchers (Android, serveur simulé) : un étudiant « Examens + Sport », puis « Passer » à l'Éveil et « Passer » au démarrage. Corrigé :
- Le prénom tapé à l'Éveil s'affiche dans l'en-tête, dans tous les thèmes (avant : « Chasseur » écrit en dur).
- « Passer » à l'Éveil ne saute que le prénom : la suite est la même qu'avec « Accepter » (avant : ancien accueil, sans initiation ni bêta). « J'ai déjà un compte » ne change pas.
- Démarrage : un objectif par réponse, deux au plus (« Ton objectif 1 sur 2 », « 2 sur 2 » avec « Pas d'objectif pour ça »). Le type conseillé suit la réponse en cours : examens → Examen, sport → Régularité au sport, lire → Compter.
- Examens : « Un examen = une matière, avec sa date » ; si la personne écrit « session », « semestre », « examens »…, l'avertissement passe en orange et demande une seule matière. Après chaque examen enregistré : « ✓ Examen ajouté · Tu as d'autres examens ? » avec « + Une autre matière » ou « C'est tout ». Le formulaire rappelle de ne mettre que les chapitres de cette matière.
- Étape « Ton premier pas » : ce qu'est une habitude (routine, série de jours) et une quête (une fois) est expliqué ; suggestions tirées des deux objectifs (3 au plus). Lecture : « Lire 20 min chaque soir ». Objectif « Lire 12 livres » : unité « livres » et cible 12 déjà remplies.
- Les bandeaux (« Ta route est tracée », « Succès débloqué », quêtes d'initiation) attendent la fin des formulaires du démarrage au lieu de les recouvrir ; la fiche de l'examen ne s'ouvre plus d'office pendant le démarrage.
- Un seul compteur partout : « DÉBLOCAGES 0/3 », puis « 2/3 »… (carte, fenêtre, feuille de route). Plus de « Étape 1 sur 3 » qui saute à « 3 sur 3 », ni de « Dernière étape » à l'arrivée.
- Ce qui s'ouvre en même temps est annoncé dans une seule fenêtre (« SESSION DE FOCUS + AGENDA »). Seules les conditions qui restent sont écrites (plus de « crée ton premier objectif » quand il existe).
- Focus, 1re visite : « Comment ça marche » (session, pause, ce que ça compte) et le jeu expliqué (ombres, armée, boss de la semaine), avec le choix « ⏱ Pomodoro classique » ou « ⚔ Le jeu ». Changeable à tout moment : ⚙ du Focus → Armée des ombres. Le boss n'ouvre plus sa propre fenêtre par-dessus.
- Plus de doublons sur Jour : l'étape d'examen n'est plus répétée sous l'objectif quand « Révisions » l'affiche ; la 1re action n'est plus aussi en « Prochaine quête » quand la carte d'initiation l'affiche.
- Plan de révision : le jour où il est créé ne compte plus comme un jour raté (avant : « 1 jour sans révision » dès le jour 2).
- « 0/5 j de révision » devient « 0/5 jours révisés pour l'XP complète ».
- Nouveau : à partir du 2e jour, au plus un jour sur deux, une fenêtre propose un module encore éteint (sport, lecture, nutrition, eau) avec une image : « L'activer », « Plus tard » (revient dans 7 jours) ou « Pas pour moi » (plus jamais).

## 18/11 (7) — Relecture complète de l'initiation (bêta) — index.html, beta.html
Parcours rejoué de bout en bout avec des comptes neufs (examens + sport ; lire ; journées). Corrigé :
- La fenêtre « ⚡ Débloqué » annonce l'onglet qui vient vraiment de s'ouvrir (avant : « Session de focus débloquée » alors que c'était l'Agenda). Une fenêtre à la fois, dans l'ordre ; si deux onglets s'ouvrent ensemble : « Et agenda s'ouvre aussi : c'est la fenêtre suivante ». Numéro juste (« 1 sur 3 »).
- Ordre garanti : l'Agenda attend que le Focus soit ouvert (le plan de révision lance des sessions de focus).
- La carte du plan de révision n'apparaît dans Jour qu'une fois l'Agenda ouvert (avant : « ▶ Lancer » menait à un Focus encore fermé).
- « Ta première action aujourd'hui » du démarrage devient la prochaine quête du jour (« PROCHAINE QUÊTE · TA PREMIÈRE ACTION ») ; avant, l'app affichait « Tout est fait » alors qu'elle n'était pas faite.
- Carte d'initiation : « Fais ta première action — « Ouvrir mon cours » » avec un bouton ✓ pour la cocher.
- La quête qui ouvre un onglet rapporte bien ses +10 XP, et le bandeau dit « Fais ta première action » (avant : « Valide ta première routine » même pour une quête).
- Bouton « Continuer » grisé tant qu'aucune réponse n'est cochée.
- beta.html : « Tes premiers pas » suit le nouveau démarrage (plusieurs choix ; Agenda par focus ou par examen).

## 18/11 (6) — Démarrage guidé : ce qui est conseillé est mis en avant (bêta) — index.html
- Type d'objectif conseillé, surligné en doré « ★ conseillé », d'après ce que la personne écrit (« être régulier au sport » → Régularité au sport, « perdre 5 kg » → Poids, « courir un semi » → Course, « lire 12 livres » → Compter, « réussir mes partiels » → Examen, « lancer mon site » → Projet en étapes) ; sinon d'après ses réponses. Il est présélectionné ; si elle choisit autre chose, un rappel « ★ Conseillé pour toi » reste affiché.
- « Tu veux aussi suivre ? » : les modules conseillés selon l'objectif sont surlignés (poids → Sport, Eau, Nutrition ; sport → Eau ; lecture → Lecture…). Rien n'est coché d'office.
- Écran « Ton premier pas » : une habitude et une première action proposées selon le type d'objectif (la première « ★ conseillé ») ; un toucher remplit le champ.

## 18/11 (5) — Démarrage guidé : le type d'objectif est choisi (bêta) — index.html
- Écran « Ton objectif » : « Quel genre d'objectif ? » avec les types proposés selon tes réponses (examens → Examen ; sport → Régularité, Force, Course, Poids ; lire → Habitude, Compter ; manger → Poids, Habitude ; projet → Projet en étapes, Heures de travail), « ✅ Simple (réussi ou pas) » et « ➕ Autre ».
- Objectif typé : après « C'est parti », le vrai formulaire de l'objectif s'ouvre avec le bon type et ton nom déjà rempli (« Dernière étape : précise ta cible et ta date »). Plus d'objectif « oui / non » à court terme créé par défaut.
- Objectif simple : « Pour quand ? » (ce mois-ci, dans 3 mois, cette année, pas de date) ; l'horizon (court, moyen, long) suit la date.

## 18/11 (4) — Initiation selon tes réponses, plusieurs choix au début (bêta) — index.html
- Démarrage guidé, écran 1 : plusieurs réponses possibles (cases à cocher + « Continuer »). Les modules de toutes les réponses sont allumés ; « Tu veux aussi suivre ? » ne repropose pas ceux déjà inclus.
- Les réponses sont gardées (`settings.zjPaths`) et la carte d'initiation affiche « TON PARCOURS : … ».
- Les quêtes d'initiation suivent les réponses : examens → « Ajoute ton premier examen », sport → « Enregistre ta première séance », lire → « Ajoute le livre que tu lis », mieux manger → « Note ton premier repas » et l'eau, projet → « Fais avancer un objectif », journées → « Choisis un non-négociable ». Puis celles des modules allumés. La carte en montre 3 à la fois.
- Pour un étudiant (réponse « examens »), l'Agenda s'ouvre avec son premier examen (au lieu d'une session de focus).
- Nouvelles quêtes : « Ajoute ton premier examen » et « Note ton premier repas » (+10 XP chacune).

## 18/11 (3) — Questions du début et compteur de l'initiation (bêta) — index.html
- Compteur : seules les étapes à débloquer comptent (Focus, Agenda, Stats). Un compte neuf démarre à « ÉTAPE 1 SUR 3 » (avant : « 2 sur 4 », Jour et Quêtes comptés comme une étape). Une seule étape : « DERNIÈRE ÉTAPE ».
- Démarrage guidé : deux nouveaux choix, « 📖 Lire plus » (modules Lecture et Focus) et « 🍽 Mieux manger » (Nutrition et Eau).
- Écran « Ton objectif » : question facultative « Tu veux aussi suivre ? » (Sport, Lecture, Eau, Nutrition, Focus) ; les modules cochés sont allumés dès le début.
- Nouvelle quête d'initiation quand la Lecture est allumée : « Ajoute le livre que tu lis » (+10 XP).

## 18/11 (2) — Initiation : chaque onglet se débloque par ses quêtes (bêta) — index.html, beta.html
- Jour et Quêtes sont ouverts dès le début (avant : Quêtes fermé le premier jour, impossible de faire la quête demandée).
- Les autres onglets s'ouvrent par des quêtes, plus par des jours tenus : Focus = valider sa première action (routine OU quête) ; Agenda = terminer une session de focus ; Stats, Succès, Journal = tenir une journée et créer un objectif. Ouverture le jour même.
- Toucher un onglet verrouillé ouvre sa fiche : à quoi il sert, les quêtes pour l'ouvrir (« Montre-moi »), et « Débloquer maintenant ».
- Carte « [ SYSTÈME ] · INITIATION · ÉTAPE x SUR y » : prochain déblocage et ses quêtes ; lien « ⚙ Choisir mes modules (sport, lecture, nutrition…) ». Les étapes d'un module éteint (Focus, Agenda) sont sautées.
- Démarrage guidé « Réussir mes examens » : le module Agenda est allumé aussi (le plan de révision y vit).
- beta.html : la section « Tes 7 premiers jours » devient « Tes premiers pas : chaque onglet s'ouvre par une quête ».
- Module Prière : inchangé, éteint pour tout le monde ; l'interrupteur n'existe que sur un appareil admin.

## 18/11 (1) — Page bêta + nouveaux comptes en bêta avec le parcours des 7 jours — beta.html, index.html
- Nouveau fichier `beta.html` (à la racine du dépôt) : page pour recruter les testeurs (pour qui, captures réelles de l'app, les 7 premiers jours, déroulé de la bêta, formulaire, installation iPhone / Android, questions). Aucun prix, aucune promesse.
- Formulaire « beta » géré par Netlify Forms (prénom, contact, les 3 questions, téléphone). À activer une fois : Netlify → Site → Forms → « Enable form detection », puis redéployer. Réponses visibles dans Netlify → Forms.
- Formulaire : question facultative « Si ZENKAI t'aide, je peux raconter ton histoire ? » (non / oui sans mon nom / oui avec mon prénom), accord redemandé avant toute publication.
- index.html : l'essai du parcours sur un compte existant (Réglages → Synchro → Admin → 🧭) montre aussi les quêtes d'initiation ; l'initiation d'origine est remise à la fin de l'essai.
- index.html : `ZK_NEW_BETA = true`. Un NOUVEAU compte (Éveil terminé, 0 XP) démarre en bêta, donc avec le parcours des 7 jours et l'initiation fusionnée. Les comptes existants ne changent pas. Un lien avec `?beta=0` garde l'ancienne app. Retour arrière : mettre `ZK_NEW_BETA = false`.

## 17/11 (8) — Plan de révision : « Mon rythme », jour de rattrapage, marge, taille des chapitres (bêta) — index.html
- Nouvelle fenêtre « ⚙ Mon rythme » (bouton dans le plan) : chaque jour de la semaine en Normal / Léger (la moitié du maximum) / Off ; jour de rattrapage au choix (dimanche par défaut, ou aucun) ; maximum d'étapes par jour ; marge avant l'examen (courte, normale, longue) ; dates off (voyage, stage…).
- Jour de rattrapage : rien n'y est prévu d'avance. Les jours ratés depuis le dernier rattrapage y sont reportés, au lieu de charger les autres jours. À jour : « Rattrapage · tu es à jour ».
- Marge : le programme finit avant l'examen, environ 15 % du délai (3 à 7 jours en normale, 2 à 4 en courte, 4 à 10 en longue). Ces jours servent aux reprises et au rattrapage. Avant : 3 jours fixes.
- Taille des chapitres : bouton P / M / G sur chaque chapitre de la fiche de l'examen. Une étape d'un petit chapitre compte une demi-étape dans la journée, d'un gros une étape et demie.
- Rythme réel et date « prêt le » : calculés sur tes jours de travail prévus seulement (un jour off ne te met pas en retard).
- Le planning jour par jour affiche « Jour off », « Date off », « Rattrapage : seulement si tu as pris du retard ». Explications « Comment c'est calculé ? » mises à jour.

## 17/11 (7) — Plan de révision : reprises plus tôt, relecture explicite (bêta) — index.html
- La reprise d'un point de théorie arrive 1 à 3 jours après « Comprendre » (avant : 20 % du délai avant l'examen, soit 10 jours pour un examen à 50 jours, d'où des journées de « comprendre » seulement).
- L'étape 2 de la théorie s'appelle « Réexpliquer, puis relire » : réexpliquer de mémoire, puis relire le cours et corriger d'une autre couleur.
- « Comprendre » annonce la relecture à l'étape suivante. Explication « Comment c'est calculé ? » mise à jour.

## 17/11 (6) — Plan de révision : chaque étape lancée a sa quête (bêta) — index.html
- Lancer une étape du plan en pomodoro crée sa quête (« Théorie 1 · comprendre »), liée à la session comme une quête normale : elle s'affiche dans « Quête en cours » et dans Quêtes.
- Fin de session : « Quête validée » donne l'XP de la quête et coche l'étape ; « Pas encore » garde la même quête pour la session suivante (pas de doublon).
- Cocher l'étape à la main (carte du Jour, « C'est fait ») valide aussi sa quête ; cocher la quête dans Quêtes fait aussi avancer l'étape.
- Une quête du plan dont l'étape a été franchie autrement (fiche de l'examen) disparaît toute seule.

## 17/11 (5) — Bug : quête liée restée accrochée à la révision espacée — index.html
- « Réviser » (révision espacée) gardait la quête liée de la session précédente : maths faites hier → maths encore liée à la révision de chimie aujourd'hui. La quête est maintenant détachée, la session porte seulement le chapitre révisé.

## 17/11 (4) — Parcours des 7 jours et initiation fusionnés (bêta) — index.html
- Un seul accueil pour un nouveau compte : pendant le parcours, les quêtes d'initiation apparaissent dans la carte « JOUR X SUR 7 », le jour où ce qu'elles demandent est ouvert (J1 : première routine ou quête, journée tenue ; J2 : premier objectif, non-négociable ; J3 : un pomodoro ; J4 : eau, séance ; J5 : semaine type ; J6 : faire avancer un objectif ; J7 : rappels, carte de chasseur).
- Plus d'étapes « Éveil / Discipline / Chasseur » en parallèle ni de bandeau « étape terminée » pendant le parcours. +10 XP par quête comme avant.
- Jour 7 atteint : le parcours et l'initiation se terminent ensemble (« INITIATION TERMINÉE », +30 XP).
- « Tout ouvrir maintenant » : l'initiation classique reprend là où elle en était, avec les quêtes déjà faites.
- Les astuces d'onglet ne répètent plus ce que la fenêtre « Débloqué » vient d'expliquer.

## 17/11 (3) — Révision espacée chapitre par chapitre (bêta) — index.html
- Bouton 🔁 sur chaque chapitre de la fiche d'un examen : allumé, le chapitre peut être révisé en espacé (« 📄 Réviser » apparaît) ; éteint, rien.
- L'interrupteur de la matière allume ou éteint tous ses chapitres d'un coup et indique « 2/3 chapitres ».
- « CHOISIR LES MATIÈRES » (Agenda → Mes révisions) montre aussi les chapitres de chaque matière à toucher un par un.
- La question « quel chapitre ? », « Mes révisions », « À revoir aujourd'hui » et le choix dans Focus ne montrent que les chapitres choisis.

## 17/11 (2) — Révision espacée au choix, matière par matière (bêta) — index.html
- La révision espacée s'active pour chaque examen, éteinte par défaut : interrupteur « 🔁 Révision espacée » en bas de la fiche de l'examen, et « CHOISIR LES MATIÈRES » dans Agenda → Mes révisions.
- Matière éteinte : pas de « 📄 Réviser » sur ses chapitres, pas de bouton dans Focus, pas de question « quel chapitre ? », ses chapitres n'apparaissent ni dans « Mes révisions » ni dans « À revoir aujourd'hui ».
- Les chapitres déjà planifiés sont gardés (cachés) et reviennent si on rallume la matière.
- Le plan de révision garde sa feuille blanche pour les reprises de théorie, mais ne planifie rien dans la révision espacée pour une matière éteinte.

## 17/11 (1) — Questions de fin de session (bêta pour le point 2 et 3) — index.html
- Quête reliée au Pomodoro : « c'est fini ? » revient à chaque session tant que la quête n'est pas validée (avant : plus de question après un « Pas encore »).
- « Tu as bossé sur quel chapitre ? » n'apparaît plus quand l'examen est déjà dans le plan de révision (le plan gère lui-même les reprises). Elle reste pour un examen sans date.
- Carte « À revoir aujourd'hui » dans Jour : un ✕ pour retirer une révision planifiée (comme dans Agenda → Mes révisions).

## 16/11 (10) — Agenda plus clair : planning jour par jour, fiche d'étape, un seul calendrier (bêta) — index.html
- « Ma journée » revient en haut d'Agenda ; le plan de révision passe dessous.
- Le plan montre ce que tu fais jour par jour, avec le nom de chaque étape (7 jours, puis « Voir tout le plan » jusqu'au dernier examen). La bande de chiffres est retirée.
- Toucher une étape ouvre une fiche : l'examen, le chapitre, ce qu'il faut faire en une phrase, « ▶ Lancer » ou « ✓ C'est fait ». Le bouton du plan nomme l'étape (« Commencer : … ») et la session affiche l'étape et l'action.
- Un seul calendrier, « Mon mois » : journées tenues + échéances (quêtes datées, objectifs, examens), toucher un jour ouvre son détail, mois à venir accessibles. Le « Calendrier des quêtes et objectifs » en double est retiré.

## 16/11 (9) — Plan de révision en étapes cochées, plus en temps (bêta) — index.html
- Le plan compte en étapes : comprendre un point de théorie, le réexpliquer sans notes, faire une série avec la correction, la refaire seul. « 3 étapes aujourd'hui », « 2 faites », maximum réglé en étapes par jour.
- Une journée est faite quand ses étapes sont cochées, peu importe le temps passé. Le rythme (et la date « prêt le ») se calcule sur les étapes vraiment cochées.
- Une session lancée depuis le plan coche l'étape quand on répond « Fait » à la fin (« Pas fait » ne coche rien).
- Le temps reste affiché pour information : « environ 1h40 de travail · 1h40 passées aujourd'hui » dans Jour, temps passé et restant dans Agenda.
- Les étapes cochées sont notées par jour (et retirées si on décoche).

## 16/11 (8) — Plan de révision : corrections après relecture (bêta) — index.html
- Quand le maximum de sessions par jour bloque, l'examen le plus proche est servi d'abord (avant : partage proportionnel, le premier examen pouvait ne pas être fini à temps alors que le plan disait « dans les temps »).
- Les 7 prochains jours sont simulés un par un (ce qui est fait un jour n'est plus compté le lendemain).
- À 2 jours d'un examen, le dimanche n'est plus un jour tampon, et le travail restant se répartit sur les 2 jours au lieu de tout mettre le premier. Le plan ne propose plus de monter le maximum à ce moment-là.
- Rythme réel : mesuré depuis le début du plan (3 jours au moins, 14 au plus). Avant, 2 jours de révision étaient divisés par 14 et le plan annonçait un faux retard.
- Un nouveau plan après un ancien ne signale plus de « jours sans révision » le premier jour.
- Carte du Jour : « Tu as fait ce qui était prévu » quand le plan du jour est fait ; l'examen du jour est affiché.
- Maximum par jour réglable jusqu'à 10. Explications « Comment c'est calculé ? » mises à jour.

## 16/11 (7) — Module Lecture (bêta) — index.html
- Nouveau module « Lecture », éteint par défaut : il s'allume en ajoutant un livre (bouton + → Livre) ou dans Réglages → Modules.
- Un livre : titre, nombre de pages (facultatif), genre (facultatif, dans une liste ou écrit à la main). Dans Jour : le livre en cours, sa progression, la date de fin au rythme des 7 derniers jours, le logo pomodoro (le même que dans les quêtes) et les pages en un toucher (+10, +20, page exacte).
- Relié au Pomodoro : le logo pomodoro à côté du livre lance une session de focus sur le livre ; à la fin, le temps est ajouté au livre et l'app demande de combien de pages tu as avancé.
- XP (compétence Apprentissage) : la session rapporte l'XP d'un focus ; +5 XP toutes les 10 pages, 30 XP par jour au plus ; +50 XP quand le livre est fini.
- « Mes livres » : livres en cours et finis (date, durée, pages, genre), total par année, temps en sessions, filtre par genre.

## 16/11 (6) — Révision par type de chapitre, « blocus » seulement près de l'examen (bêta) — index.html
- La feuille blanche ne sert plus que pour la théorie. Un chapitre qui ne contient que des exercices se révise avec « Exercices sans correction » (refaire, se corriger, noter où ça bloque) ; un chapitre mixte garde la feuille blanche avec un exercice à refaire. Le bouton du Focus s'appelle « Révision espacée · sans notes ».
- Le plan s'appelle « Révisions » et « Mon plan de révision » tant que le premier examen est à plus de 21 jours, « Blocus » et « Mon blocus » ensuite. Le calcul ne change pas.

## 16/11 (5) — Parcours des 7 premiers jours (bêta) — index.html
- Un nouveau compte ne voit d'abord que l'onglet Jour, avec une carte « [ SYSTÈME ] Jour 1 sur 7 ». Les autres onglets sont affichés avec un cadenas et s'ouvrent au fil des jours où au moins une action est faite : Quêtes, eau et bouton + au jour 2, Focus au jour 3, Agenda au jour 5, Stats, Succès et Journal au jour 7. Chaque ouverture est annoncée par une fenêtre « Débloqué ».
- Un jour raté ne referme rien. Toucher un onglet verrouillé montre ce qui s'ouvre et quand ; « Tout ouvrir maintenant » met fin au parcours.
- Le parcours n'est créé qu'à l'Éveil d'un nouveau compte, et seulement si la bêta est active (constante ZJ_OPEN à passer à true pour l'ouvrir à tous). Les comptes existants ne changent pas.
- Pour l'essayer sur ton compte sans rien effacer : Réglages → Synchro → Admin → « 🧭 Essayer le parcours des 7 jours », puis « ⏭ Jour suivant (essai) » dans la fenêtre des déblocages.

## 16/11 (4) — Plan de blocus (bêta) — index.html
- Dès qu'un examen a une date et des chapitres, l'app calcule un plan de révision. Dans Jour : les étapes à faire aujourd'hui, un bouton « ▶ Lancer » qui démarre la session liée au chapitre (feuille blanche pour une reprise de théorie) et une case pour valider l'étape.
- Dans l'Agenda, « Mon blocus » : pour chaque examen, le pourcentage prêt, les étapes restantes et la date où il sera prêt à ton rythme réel (14 derniers jours, jours vides compris), avec l'avance ou le retard ; les sessions prévues sur 7 jours ; « Comment c'est calculé ? ».
- Marge : rien de prévu le dimanche, et les 2 derniers jours avant chaque examen servent aux reprises. Jour manqué : le plan se recalcule tout seul, sans double journée. Un seul réglage : le maximum de sessions par jour. Si tout ne rentre plus, l'app le dit et propose le nombre de sessions qui suffit.
- Les étapes validées gardent leur date (pour espacer la reprise) et chaque examen garde ses minutes par jour (40 jours).

## 16/11 (3) — Focus allégé, bilan du soir en une question (bêta) — index.html
- Focus, avant de démarrer : le boss, la classe, le minuteur, l'intention et un grand bouton DÉMARRER. La compétence, le focus strict, le Reset, les réglages, le plein écran et les totaux sont sous « ⚙ Options » (un toucher les déplie). Dès que la session tourne ou est en pause, les boutons habituels reviennent. Un examen déjà choisi reste affiché.
- Bilan du soir : une seule question pour toutes les routines non faites (la raison choisie est notée pour chacune, comme avant).

## 16/11 (2) — Transitions et bandeaux (bêta) — index.html
- Changer d'onglet : le contenu glisse du côté de l'onglet touché (0,2 s) et la page revient en haut tout de suite. Le fond des fenêtres apparaît en fondu (la fenêtre garde son animation d'origine ; correctif du soir : elle ne clignote plus à l'ouverture). Rien ne bouge si le téléphone demande moins d'animations.
- Bandeaux : 2 visibles au maximum, les suivants s'affichent à la suite (avant : jusqu'à 8 empilés).
- Les « +XP » qui s'envolent ne passent plus sur les bandeaux.
- Premier lancement : plus de bandeau de bienvenue par-dessus la fenêtre « Étape 1 sur 3 ».

## 16/11 — Revue avant gel : Focus, Agenda, Jour (bêta) — index.html
- Focus : le boss n'apparaît plus deux fois (la carte du haut suffit, le bloc Armée garde le sbire du jour) ; barre du boss sur une ligne ; le bloc Armée affiche le niveau de ta classe à la place de « puissance » ; « Mes heures » montre la semaine en cours, de lundi à dimanche.
- Armée et boss : textes à 12 px au minimum ; fenêtre Armée sans la ligne de raretés par classe ; présentation du lundi : « 7h30 de focus pour le battre ».
- Agenda : explication de la semaine type en une phrase ; le calendrier des quêtes et objectifs est replié sous « Mes journées » (un toucher l'ouvre).
- Jour : gourde plus petite avec 3 boutons (+250 ml, +500 ml, Autre…) ; « Autre… » ouvre la gourde complète (toutes les quantités, frise, réglages), toucher la gourde ouvre toujours les 7 derniers jours ; lignes de routine réduites au nom, à l'heure et à la série ; bouton « ▶ Lancer » à côté des sessions du jour.
- Quêtes : le bloc Hydratation est retiré (il est dans Jour).

## 15/11 (2) — L'armée frappe le boss toute seule, niveaux de classe (bêta) — index.html
- À la fin de chaque session, l'armée frappe le boss de la semaine toute seule. Rien à faire : il suffit d'enchaîner les sessions. L'écran de fin de session ne change pas : le coup ne s'affiche pas, la barre du boss baisse et sa fenêtre indique le dernier coup (« dernier coup : −61 PV »).
- Les dégâts partent toujours des minutes de la session, avec un bonus : ombre rare ×1,1, épique ×1,25, légendaire ×1,5 ; niveau de la classe +10 % (Élite) ou +20 % (Maréchal) ; tes 3 derniers généraux chargent avec toi (+5 % chacun). Pour compenser, les PV des nouveaux boss sont augmentés de 15 %.
- Chaque classe évolue sur 3 niveaux : Soldat, Élite à 10 ombres, Maréchal à 30. Nouveaux dessins pour les 15 ombres (5 classes × 3 niveaux). La montée de niveau se voit dans la fenêtre Armée (niveau + barre de progression) et dans la nouvelle forme de l'ombre ; l'écran de fin de session reste celui d'avant.
- Fenêtre Armée : niveau et progression de chaque classe (ex. « Élite · 10/30 vers Maréchal »), « meilleur niveau » à la place de « puissance ».
- Bug corrigé : « 2 généralaux » → « 2 généraux ».

## 15/11 — Boss et faiblesses (bêta) — index.html
- 9 boss au lieu de 4, chacun avec une faiblesse que l'app mesure seule : la Flemme (session lancée avant 10 h), le Brouillard (session de 45 min ou plus), le Seigneur du Scroll (focus strict sans quitter l'app plus de 20 s), le Lendemain (lancée à l'heure de ta plage à 10 min près, ou dans les 5 min après avoir ouvert l'app), l'Hydre aux Onglets (intention écrite ou quête liée), le Briseur de Chaînes (2e session d'un combo), le Doute (session qui tient ta journée), le Voleur de Matins (session sur une non-négociable du jour).
- Coup critique : une session qui exploite la faiblesse donne +1 rareté à l'ombre (jusqu'à épique ; la légendaire reste réservée au coup final). Affiché sur la carte de révélation, sous la barre du boss et dans sa fenêtre.
- Boss final, le Roi des Excuses : verrouillé dans le bestiaire (« ? ») tant que les 8 autres n'ont pas été battus au moins une fois. PV +30 %. Faiblesse : frapper chaque jour de la semaine, sans exception.
- Chaque lundi, une fenêtre présente le nouveau boss (dessin, faiblesse, PV, règles expliquées la 1re fois), en affichage Complet seulement.
- Écran de victoire en plein écran quand le boss tombe : coup final (flash, entaille, barre à 0 PV, vibration), le boss se brise en particules, « VICTOIRE », bilan qui défile (jours de combat, heures de focus infligées, coups critiques). Puis « Maintiens : LÈVE-TOI » : en gardant le doigt appuyé, l'ombre du boss se relève en violet et rejoint ton armée comme général. Butin (général + ombre légendaire) et silhouette noire du boss de lundi. Toucher l'écran passe l'animation.
- Nouveaux dessins pour l'Hydre, le Briseur, le Doute, le Voleur et le Roi (3 formes chacun).
- Bug corrigé : sur certains appareils, la bêta se désactivait toute seule après une synchro (la version du serveur effaçait le réglage). Le réglage est maintenant aussi gardé sur l'appareil et réappliqué après chaque synchro.

## 14/11 (4) — Tout le nouveau passe en BÊTA (visible seulement sur ton compte) — index.html
- Tout ce qui a été ajouté depuis le 08/11 (« Se mettre au travail », armée et boss, révisions, plages qui se lancent, routines évolutives, ton pourquoi, calendrier des journées) n'est visible que sur les comptes où la bêta est activée. Les autres comptes gardent l'app d'avant, sans rien perdre.
- Activer : ouvrir l'app une fois avec ?beta=1 à la fin de l'adresse, ou bouton « 🧪 Activer la bêta sur ce compte » dans Réglages → Synchro → Admin (appareil admin). Le réglage suit le compte sur tous les appareils synchronisés. Désactiver : ?beta=0 ou le même bouton.
- Pour sortir de la bêta (tout le monde), il suffira de changer une ligne (zkBeta).

## 14/11 (3) — Retours de Moustapha : feuille blanche, ton pourquoi, agenda — index.html
- « Je me lance » retiré de l'onglet Jour. La relance démarrage dit maintenant « lance une session, même courte ».
- Calendrier « Mes journées » (tenue / à moitié / ratée) déplacé dans l'Agenda. Il reste dans le Journal seulement si l'Agenda est coupé. « Ce que disent tes soirs » reste dans le Journal.
- Agenda : bouton Pomodoro à côté de chaque quête du jour (dans les plages et dans la chronologie).
- Feuille blanche + révision espacée : bouton « 📄 Réviser » sur chaque chapitre d'un examen, bouton « Feuille blanche » dans le Focus quand un examen est choisi, et « ▶ Réviser » dans « À revoir aujourd'hui ». Écran en 3 étapes (sans le cours → compléter avec le cours → « Ça allait » / « J'ai galéré »), puis la session se lance. Le chapitre est replanifié tout seul (1, 3, 7, 14, 30 j) et la prochaine date s'affiche sous le chapitre.
- Ton pourquoi : une phrase, écrite dans Mes rappels (« ✍ Mon pourquoi »). Elle s'ajoute au dernier appel du soir et s'affiche sur l'onglet Jour quand la série est en danger (journée ratée hier, pas encore tenue aujourd'hui).
- Bug corrigé : au stade « Brume », l'ombre était une image floue qui faisait penser à un bug d'affichage. Elle se forme maintenant de bas en haut au rythme de la session, avec sa silhouette en filigrane.
- Boss de la 1re semaine (commencée en cours de semaine) : au moins 2 h de PV (avant : parfois 1 h, battu en une session).
- Agenda : panneau « Mes révisions » avec tous les chapitres planifiés (à revoir aujourd'hui, cette semaine, plus tard), « ▶ Réviser » ou « Avancer », ✕ pour retirer un chapitre, et un raccourci « 📄 » par examen.
- Mode Masqué de l'armée : la question « Tu as bossé sur quel chapitre ? » s'affiche quand même après une session liée à un examen. Après une feuille blanche, elle n'est plus posée en double.
- Routine évolutive : l'option « 📈 Monter petit à petit » n'apparaît que si le nom contient un nombre, avec l'exemple exact (« 20 pompes » → « 22 pompes »). Une heure (« Debout à 7 h », « 6h30 ») n'est jamais évolutive.

## 14/11 (2) — Armée des ombres, boss, révisions espacées, plages qui se lancent, routines évolutives — index.html
- Focus : avant la session, tu choisis la classe de l'ombre à invoquer (Mage, Guerrier, Archer, Assassin, Gardien). Pendant la session, elle apparaît en 4 stades (Brume, Forme, Armure, Éveil). En plein écran aussi.
- 1 session terminée = 1 ombre. Rang selon la durée : moins de 45 min = soldat, 45 min = chevalier, 90 min = élite. Rareté sans hasard : 3e session de 25 min ou plus dans la journée = rare, 4e = épique, 90 min = +1, boss de la semaine vaincu = légendaire.
- Fin de session : carte de révélation (rareté, n° de l'ombre, prochaine rareté). Session lâchée (Arrêter après plus d'une minute, ou « j'ai lâché » en focus strict) : l'ombre se dissipe. Rien de déjà acquis n'est retiré.
- Boss de la semaine : PV = heures de focus visées, calculées sur tes 2 dernières semaines (+10 %), jamais au-dessus de ta meilleure semaine. 1re semaine au prorata des jours restants. 1 min de focus = 1 PV, barre en direct pendant la session, phases à 50 % et 20 %. Battu : il rejoint ton armée comme général et revient plus tard un rang au-dessus (nouvelle forme). Pas battu : il s'échappe, le suivant garde le même objectif. 4 boss qui tournent : Seigneur du Scroll, Flemme, Lendemain, Brouillard.
- Sbire du jour : PV = ton objectif de sessions du jour. Battu : l'ombre de cette session est au moins rare.
- Carte « Armée des ombres » sous le minuteur, fenêtre « Mon armée » (classes, raretés, généraux, dernières invocations) et fenêtre « Boss » (dégâts par jour, bestiaire).
- Révision espacée automatique : session liée à un examen → un toucher sur le chapitre travaillé. L'app le ressort à J+1, J+3, J+7, J+14, J+30 dans « À revoir aujourd'hui » (onglet Jour), avec « ▶ Réviser ». Fin de la révision : « Ça allait » (étape suivante) ou « J'ai galéré » (on repart à J+1).
- Planning : la plage en cours (Étude, Travail, Projet) a un bouton « ▶ Lancer » qui ouvre le Focus avec la quête ou l'examen de la plage. Option « Début de plage » dans Mes rappels (coupée par défaut).
- Routines évolutives : option choisie à la création (ou en modifiant) la routine, coupée par défaut, routines quotidiennes avec un nombre dans le nom (pas d'heure). Après 2 semaines tenues à 85 % : proposition discrète sur l'onglet Jour (« 20 pompes » → « 22 pompes »), une fois toutes les 2 semaines au plus.
- Affichage de l'armée au choix (Réglages du Pomodoro ⚙, ou fenêtre « Mon armée ») : Complet (grande ombre, révélation), Discret (une ligne : classe, stade, PV du boss ; pas d'effets lourds, plus léger pour la batterie) ou Masqué (le Focus comme avant ; les ombres et les dégâts sont quand même comptés).
- Nouveaux dessins des ombres (5 classes) et des 4 boss (3 formes chacun, une par rang), détourés depuis les planches de Moustapha. Visages entièrement noirs. Plus légers à afficher que les anciens effets de fumée (environ 400 Ko d'images dans index.html).
- Rien de nouveau côté serveur.

## 14/11 — Se mettre au travail — index.html
- Onglet Jour : « Je me lance » (2 min, sur une routine ou une quête du jour) tant que rien n'est lancé, et « Reset 2 min » (respiration guidée, compte comme une action de la journée, une fois par jour).
- Focus strict (option) : si tu quittes l'app plus de 20 s pendant une session, au retour : « Écran éteint, je continue » ou « J'ai lâché · on recommence la session ».
- Heures par compétence automatiques (« Mes heures » sous le minuteur), avec paliers.
- Bilan du soir (à partir de 20 h) : note de la journée, ce qui a freiné, pourquoi une routine a raté. +5 XP une fois par jour.
- Journal : calendrier « Mes journées » (tenue, à moitié, ratée) et « Ce que disent tes soirs ».
- Mes rappels : « Relance démarrage » (seulement si rien n'est lancé à l'heure choisie).

## 08/11 (3) — Toucher la gourde : tes 7 derniers jours — index.html
- Toucher la gourde (Jour ou Quêtes) ouvre « Mon eau · 7 derniers jours » : une petite gourde par jour avec les litres, dorée quand l'objectif est atteint, celle d'aujourd'hui entourée. En dessous : jours à 100 %, moyenne, jours d'affilée à 100 %.
- Rien de nouveau à enregistrer : les données viennent de l'historique (waterMl, waterGoalHit). Les jours sans donnée affichent « — ».
- Vérifier : toucher la gourde sur Jour.

## 08/11 (2) — Relance eau dans « Mes rappels » — index.html
- Nouveau rappel « 💧 Relance eau » (désactivé par défaut, Réglages → Notifications → Mes rappels) : part seulement si rien n'est noté depuis 2 h, 2 h 30 ou 3 h (au choix) ET si tu es en retard sur ton rythme, entre 10 h et 19 h, 2 fois par jour au plus. Même app fermée (canal des objectifs, aucun changement serveur). Noter un verre décale la relance.
- Les jours où l'app n'est pas ouverte : « Pas encore d'eau notée aujourd'hui ».
- Quand la relance est activée, l'ancien rappel local de 18 h ne part plus.
- Vérifier : activer la relance, régler 2 h, noter un verre, fermer l'app : la notification arrive 2 h plus tard si tu es en retard (jusqu'à 10 min de décalage).

## 08/11 — Écrans guidés : plus de bandeaux par-dessus — index.html
- Pendant une routine guidée ou une séance guidée (étapes, puis « Un pas de plus »), les bandeaux (niveau, succès) et l'XP flottant ne recouvrent plus l'écran. L'XP est déjà affiché sur l'écran de fin ; les bandeaux de niveau et de succès s'affichent un par un après « Continuer » (3 au plus).
- Vérifier : routine avec étapes → toutes les étapes → l'écran « Un pas de plus » est net ; après « Continuer », les éventuels « Succès débloqué » apparaissent.

## 07/11 (4) — Bugs de l'analyse du 07/11, « Mes rappels », un seul rappel le soir — index.html
- Une seule série : l'en-tête affiche la série de journées tenues (avant : la meilleure série de routine, « 12 j » à côté de « série de 26 j »).
- Journée tenue avec les pastilles Focus : « 🔥 26 j » au lieu de « série de 26 j » (les pastilles sortaient de la carte à 390 px).
- Ligne Prière repliée : « 1 h 27 » au lieu de « dans … » coupé.
- Le bouton + s'efface quand on fait défiler vers le bas et revient dès qu'on remonte (il cachait le ✓ de la Prochaine quête, ✎, ✕ et « Meilleur combo ») ; un peu plus de marge en bas de page.
- Quêtes → Routines : le nom sur sa ligne, fréquence, heure et série en dessous (les noms étaient coupés).
- APP_VERSION passe à 131 (toujours pas affiché).
- Prière : rappel « à l'heure », « 5 min avant » ou « 10 min avant » (réglages Prière et Mes rappels).
- Réglages → Notifications → « 🔔 Mes rappels… » : tous les rappels au même endroit, chacun activable (prières, tahajjud, heure fixe, ne rate pas deux fois, objectifs, journée type, relance Focus, fin de session Focus, dernier appel, non-négociables de demain), avec le nombre de rappels qui peuvent encore sonner aujourd'hui (avertissement au-delà de 6).
- Dernier appel (20:30 par défaut, réglable) : une seule notification le soir. Journée pas tenue : « Journée 1/3 · il te reste : … · 2 actions pour la tenir », plus le choix des non-négociables de demain s'il le faut. Journée tenue : seulement le choix de demain, ou rien. Il remplace le rappel du soir de 20:00 (le serveur ne l'envoie plus : hasPendingTasks = false). Les jours où l'app n'est pas ouverte, un dernier appel générique part quand même.
- Relance Focus (désactivée par défaut, 14:00) : seulement si tu as moins de sessions que ton objectif.
- Tout passe par le canal des objectifs (aucun changement serveur). La liste envoyée est triée par jour pour que les rappels du jour ne soient jamais coupés. Le serveur est remis à jour quand la journée devient tenue et à chaque pomodoro.
- Vérifier : Réglages → Notifications → Mes rappels ; régler le dernier appel 2 min plus tard, fermer l'app sans tenir la journée : une notification « Journée x/3 · il te reste … » arrive (jusqu'à 10 min de décalage).

## 07/11 (3) — Sport en premier dans Quêtes, séances types, une liste par séance — index.html
- Onglet Quêtes : Sport en haut, puis Quêtes, Objectifs, Routines, Hydratation. Les routines (cochées dans Jour) passent en liste compacte de gestion : nom, fréquence, heure, série ; toucher = fiche des 30 jours, ✎ = modifier, « + Ajouter une routine ».
- Mes séances : plus de découpages proposés (Full body A · B, Push · Pull, Upper · Lower · Full, Pecs+Dos · Épaules+Bras · Jambes, un muscle par jour, Street workout), en plus de Push · Pull · Legs, Upper · Lower, Full body.
- Séance type : quand les séances sont réglées, « Enregistrer comme modèle » est remplacé par « 💾 Enregistrer comme ma séance Push type · sans la faire ». Les exercices sont gardés (STATE.workouts.splitTpl), le brouillon est vidé, aucune XP, rien n'est compté comme fait. La carte affiche « prête · N exos » et « ▶ Lancer », qui ouvre la séance avec ces exercices. Une séance déjà faite repart de sa dernière fois.
- Une liste par séance dans le formulaire : passer de Push à Pull ne garde plus les exercices de Push. Chaque puce (y compris « Autre ») retrouve ce qui a été saisi pour elle, sinon sa dernière fois, sinon sa séance type, sinon rien.
- Boutons plus clairs : « ✓ Push faite » (ou « ✓ Séance faite ») au lieu de « Terminer », avec une ligne qui dit à quoi sert chacun (Faite = enregistrée avec XP, Plus tard = elle t'attend sans XP, Annuler = rien n'est gardé).
- « + Nouvelle séance » avec des séances réglées ouvre directement la suivante dans l'ordre, avec ses exercices.
- Vérifier : régler Push · Pull · Legs ; Push → ajouter 2 exercices → 💾 → la carte Push dit « prête · 2 exos » et il n'y a aucune séance dans l'historique ; ouvrir Pull, ajouter Tractions, toucher Push puis Pull : chaque puce garde sa propre liste.

## 07/11 (2) — Sport : « Mes séances » (Push / Pull / Legs, Upper / Lower, course) — index.html
- Réglage unique (⚙ Sport → « Mes séances », ou « régler › » dans Sport) : choix rapide (Push · Pull · Legs, Upper · Lower, Full body, Aucun), tes propres noms, un interrupteur « mettre en avant la suivante dans l'ordre ». Côté course : « Je cours » ajoute Footing · Fractionné · Sortie longue, avec des noms libres. Stocké dans STATE.workouts.splits.
- Sport : une carte par séance, avec la date et les exercices de la dernière fois, puis « ↻ Refaire » (ou « + Commencer » si elle n'a jamais été faite). La suivante dans l'ordre porte « AUJOURD'HUI » ; une séance faite aujourd'hui porte « FAITE ✓ » et la suivante « PROCHAINE ». La partie Course n'apparaît que si des séances de course sont réglées.
- Formulaire : « QUELLE SÉANCE ? » avec une puce par séance, plus « Autre ». « Refaire » pré-coche la séance de départ ; « + Nouvelle séance » pré-coche la suivante dans l'ordre. Choisir une séance sur un formulaire vide reprend sa dernière fois (exercices, séries, charges). Une séance de course passe le type en « Course à pied » ; un fractionné s'ouvre en mode répétitions. Chaque séance enregistrée garde son nom (w.split, aussi dans le brouillon).
- Sans réglage, rien ne change : cartes « Refaire » d'avant, plus un lien « Push / Pull / Legs ? Règle tes séances ›». Les anciennes séances n'ont pas de nom : les cartes se remplissent au fur et à mesure.

## 07/11 — Écran Jour et objectifs comme avant le 04/11, Prière visible partout — index.html
- Ordre du Jour rétabli comme avant le 04/11 : carte de retour (si absence), initiation, journée tenue, rappel des pénalités, MAINTENANT / ENSUITE (journée type), serment, engagement d'hier soir, rappel du soir, OBJECTIFS, prière, puis AUJOURD'HUI (prochaine quête, routines, eau, pomodoro). Retour demandé par Moustapha après usage réel.
- Cartes d'objectifs rétablies comme avant : case ou +/−, point de priorité, départ et cible, prochain palier, −10 % / +10 %, CT ou MT, compétence, XP, ✎ et ✕. La ligne « Cette semaine : … » est gardée.
- Prière repliée par défaut sur une ligne : 🕌, la prochaine prière et son heure, le temps restant, 5 points (vert = à l'heure, doré = rattrapée) et un bouton rapide pour la dernière prière passée et pas encore notée (« ✓ » tant que la suivante n'a pas commencé, sinon « ↺ » rattrapée). Toucher la ligne ouvre la carte complète ; « Réduire ▴ » la referme ; le choix est gardé. 🌙 apparaît pendant le dernier tiers de la nuit.
- La case Focus (compteur 1/4) essayée à côté de la journée tenue est retirée : elle ne plaisait pas.
- ENSUITE | PRIÈRE : la prochaine prière est dans une petite case à droite de MAINTENANT / ENSUITE (« Icha 18:54 », avec « Maghrib à noter » en vert s'il reste une prière à cocher). Un toucher ouvre la carte complète dans une fenêtre ; après avoir noté, on revient à la fenêtre. Sans plage d'agenda en cours ou à venir, la prière seule reste sur une ligne repliée. Eau et nutrition sont inchangées.
- Focus en pastilles à côté de la journée tenue : « FOCUS » puis une pastille ⏱ par session du jour. Pleine = faite, ▶ sur la suivante (un toucher ouvre Focus et lance la session), un anneau qui se remplit pendant la session, or quand l'objectif est atteint ; « +N » au-delà de 6. Seulement si le module Focus est actif, avec un interrupteur dans les réglages Pomodoro (« Pastilles Focus à côté de la journée tenue ») ; sans pastilles, la journée tenue garde toute la largeur.
- Prière : activée une fois depuis un appareil admin (Réglages → Affichage → Module Prière), elle suit la synchro sur tes autres appareils, app installée comprise. Avant, il fallait que chaque appareil soit reconnu comme admin.

## 05/11 (2) — Fiche routine, « Refaire » une séance, menu + — index.html
- Toucher le nom d'une routine (Jour ou Quêtes) ouvre sa fiche : série, record, cette semaine, et une grille des 30 derniers jours (faite / pas faite / repos / pas encore suivie), avec Modifier et Supprimer. Les jours viennent de doneLog, rempli depuis le 10/10. Record : r.best, nouveau, plus un calcul sur doneLog qui applique la règle « ne rate jamais deux fois ».
- Sport : « + Nouvelle séance » remonte en haut. En dessous : « Refaire en un toucher » (les 2 dernières séances différentes : le formulaire s'ouvre avec les mêmes exercices, le même type et la même durée), puis les 3 dernières séances (un toucher ouvre l'historique). Les cartes « Refaire » sont cachées tant qu'une séance est en cours, et « Refaire » rouvre la séance en cours au lieu de l'écraser.
- Menu + : une grille de choix courts (Routine, Quête, Objectif, Séance, Eau +250 ml, Focus, Repas si le module est actif) à la place des grandes cartes à lire.

## 05/11 — Module Prière (version admin seulement) — index.html
- Visible seulement sur un appareil admin, à activer dans Réglages → Affichage → « Module Prière ». Les autres joueurs ne voient rien.
- Carte sur « Aujourd'hui », au-dessus de la liste du jour : prochaine prière, temps restant, et les 5 prières du jour. Toucher une prière : à l'heure, rattrapée ou pas encore.
- Horaires calculés dans l'app, sans serveur ni API. Ville choisie à la main (Belgique, France, Dakar, Casablanca, Montréal), au choix : méthode (Ligue islamique mondiale, UOIF, ISNA, Égypte), Asr standard ou hanafite, règle d'été pour les hautes latitudes (1/7 de la nuit par défaut), et un décalage par prière pour coller à la mosquée.
- Vérifié pour Bruxelles avec la Ligue islamique mondiale : le 05/11, Fajr 05:48, Dhuhr 12:27, Asr 14:45, Maghrib 17:10, Icha 18:57. Le 21/06, sans la règle d'été, il n'y aurait ni Fajr ni Icha ; avec, Fajr 04:25 et Icha 23:04.
- Rappels à l'heure, même app fermée : canal des objectifs (aujourd'hui + 2 jours), sans changement serveur. Pas de rappel pour une prière déjà notée.
- Aucune XP, aucune pénalité. Ne compte ni pour la journée tenue ni pour le classement. Historique gardé 4 mois (STATE.prayer.log).
- Tahajjud : ligne sous les 5 prières. La nuit est comptée de Maghrib à Fajr ; la fenêtre affiche le milieu de la nuit et le début du dernier tiers (nuit du 5 au 6/11 à Bruxelles : milieu 23:30, dernier tiers dès 01:37, Fajr 05:50). La nuit est rangée à la date du matin qui la termine ; on peut la noter jusqu'à Dhuhr. Rappel au début du dernier tiers, avec un décalage réglable. Désactivable dans les réglages Prière.

## 04/11 (3) — Sécurité et corrections de la revue — index.html, netlify/functions/oath.js, subscribe.js, send-reminders.js, _redirects, .gitignore
- Fichiers du repo plus servis par le site (_redirects) : README.md, CORRECTIFS.md, CLAUDE.md, package.json, netlify.toml, code des fonctions. Vérifier : ouvrir /README.md sur le site → page 404.
- .gitignore : CLAUDE.md, .env, node_modules.
- Classement : l'id public est un HMAC avec la variable Netlify OATH_ID_SECRET (avant : simple hachage du code, retrouvable). Sans la variable, ancien calcul + message d'erreur dans les logs.
- Classement : jour et semaine en vraie heure de Bruxelles (avant : +2 h fixes, remise à zéro le dimanche à 23 h en hiver).
- subscribe : code d'accès obligatoire et vérifié ; refusé → l'abonnement de l'appareil est supprimé et l'app repasse en rappels locaux.
- Routine à heure fixe ratée la dernière fois : plus de 3 notifications. L'avertissement « pas deux » passe dans les rappels 30 min avant et à l'heure (warnDate).
- Synchro : avant d'adopter un remplacement (import, restauration, tout effacer) venu d'un autre appareil, une copie de cet appareil est gardée + message.
- Import d'une vieille sauvegarde : fillMissingState ne court-circuite plus les migrations (thème, XP totale).
- Textes de synchro corrigés : « toutes les 2 min » et « fusionnées ».

## 04/11 (suite) — Rappels app fermée, brouillon de séance, séries exactes — index.html, netlify/functions/send-reminders.js, netlify/functions/subscribe.js
- Rappels : les routines et quêtes à heure fixe partent du serveur, 30 min avant puis à l'heure, app fermée. Il faut avoir activé les notifications. Avec le push actif, l'app n'envoie plus ces rappels elle-même. Limite : une routine cochée sur un appareil peut encore être rappelée sur l'autre.
- Brouillon : la séance en saisie est gardée à chaque changement et après chaque série guidée. Toucher à côté la garde ; « Annuler » demande confirmation.
- Séries guidées : le détail est enregistré (8 × 80, 6 × 80, 4 × 60 kg). sets, reps et kg restent la meilleure série, donc records et XP ne changent pas.
- Charge : gardée au centième (1,25 kg reste 1,25 kg).
- Retour après au moins 3 jours d'absence : aucune pénalité d'XP ce jour-là (eau, pomodoro, série rompue, heure limite), les séries repartent de zéro. Une carte remplace le guide et propose une seule action parmi 3 ; le récap hebdo est sauté cette semaine-là. Avant 3 jours, les règles ne changent pas.
- Démarrage : état incomplet complété au chargement ; si la sauvegarde reste inutilisable, l'app essaie les sauvegardes automatiques, puis affiche un écran de secours (exporter, restaurer, réessayer).
- Import et restauration : testés avant de remplacer ; en cas d'échec, les données actuelles restent. Import, restauration et « tout effacer » passent sur les autres appareils (STATE.syncEpoch), même avec moins d'XP.
- Synchro : pas d'envoi en fermeture au-delà de 60 Ko ; les données partent à la prochaine synchro.
- XP : supprimer une quête ou une routine validée aujourd'hui retire son XP du jour ; 3 créations ou passages en rang A/S par jour au maximum ; XP d'une quête plafonnée à celle de son rang ; décocher retire la journée parfaite ; dette d'XP affichée sur l'écran Jour.
- Platine : Pionnier n'est plus exigé hors bêta.
- Séance guidée : écran gardé allumé (repos compris), à vérifier sur un vrai téléphone.
- Interface : boutons +/− agrandis, champs à 16 px sur tactile (plus de zoom forcé sur iPhone), contraste de --text-faint relevé dans tous les thèmes, numéro de version retiré des réglages, textes des réglages à jour.
- Divers : accents et majuscules ne séparent plus les exercices ; fiche sans « + » ni « charge ajoutée » pour un exercice non lesté ; calendrier : un objectif chiffré ou un examen ouvre sa fiche ; plage « ce jour seulement » : rappel local plus répété toutes les 30 s.
- Écran Jour (validé) : engagements et liste du jour d'abord, puis journée tenue, initiation sur une ligne (la liste s'ouvre au toucher), puis objectifs. La carte du guide est retirée ; le guide reste dans les réglages.
- Fiches d'objectifs (validé) : nom, %, barre, prochain palier, « Cette semaine : … ». Passent dans le détail : départ et cible, terme, XP, récompense, modifier, supprimer, −10 % et « Objectif atteint ». Retirés : la case vide des objectifs automatiques et le point de priorité (le tri par priorité reste).
- Texte : « -X XP GAGNÉE » devient « -X XP AUJOURD'HUI » ; le récap hebdo affiche « XP DE LA SEMAINE » si le total est négatif.

## 04/11 — Classement de la semaine, ce qui te rapproche, démarrage (validé le 04/11) — index.html, netlify/functions/oath.js
- Classement : trié par journées tenues depuis lundi, à la place du niveau. Remise à zéro chaque lundi, même score = même place. Il faut toujours un serment pour y figurer.
- Limite connue : le score vient de l'appareil. Le serveur le plafonne aux jours écoulés, sans le vérifier davantage.
- Ce qui te rapproche : une ligne sur les objectifs reliés à des données (séances, exercice, focus, course, routine, eau). Rien sur les objectifs manuels, au ressenti, à étapes, examen ou poids.
- Démarrage pour un nouveau joueur, après l'éveil : ce qu'il veut changer, son objectif, une habitude et sa première action, tous écrits par lui. Ses modules sont réglés selon son choix ; « Passer » rouvre l'ancien écran des modules.

## Fichiers
- index.html (app), admin.html (nouveau : /admin.html), sw.js, netlify.toml, badges/ (nouveaux écussons)
- netlify/functions : access.js (nouveau), sync-state.js, members.js, oath.js, zapier-webhook.js, subscribe.js, send-reminders.js, broadcast.js, pomo-notify.js, pomo-timer.js, vapid-key.js

## Variables Netlify
- ADMIN_SECRET : mot de passe de /admin.html
- ACCESS_MODE=closed : bêta privée (codes d'invitation, 2 appareils par code). Absente = app ouverte.
- ZAPIER_WEBHOOK_SECRET : automatisation Skool (facultatif)

## Principaux changements depuis le build 77
- Bêta privée : codes, liens d'invitation, page admin, suivi d'usage (niveau, jours actifs), classement réservé aux membres, écusson Pionnier.
- iPhone : lien d'invitation dans Safari → « Utiliser ZENKAI dans Safari » (par défaut) ou installer l'app ; Safari et l'app installée comptent comme 2 appareils. Mac Safari fonctionne comme un ordinateur normal.
- Objectifs : création en 2 étapes, poids, jours de routine, km de course, examens par chapitres, nouveau barème d'XP (jusqu'à 1200 XP + paliers).
- Sport : séance en cours sans XP, refaire la dernière, cases « fait », XP par séries (rendement décroissant), course (min:s, records par distance, fractionné, km/semaine), XP par sport.
- Objectif sportif : champ « Ton record actuel / Ton max actuel / Ton temps actuel » (facultatif) ; la barre part de ce niveau. Séance : résumé « Aujourd'hui · type · durée » (modifier), objectifs en tête des exercices.
- Paliers pour tous les objectifs : valeur affichée (« 5 000 € », « 115 kg », « 26:45 »), « Prochain palier » sous la barre, XP à chaque palier, récompense perso facultative par palier ; objectifs à étapes : chaque étape paie sa part (30 % de l'XP). Fiche objectif (toucher le nom ou la barre) : paliers + courbe de progression jusqu'à l'échéance ; saisie d'un montant (+ 350 €) pour les compteurs à grosse cible. Séance : « 🏆 Nouveau record » et « 🎯 50 % → 63 % » affichés pendant la saisie. Palier franchi (objectifs chiffrés et ressenti) : fenêtre animée (paliers I-II-III, XP, récompense, prochain palier), après la fenêtre de record s'il y en a une ; étape cochée : simple bandeau. Paliers arrondis lisibles (7 300 € → 1 800 · 3 600 · 5 400), pas de doublon pour les petites cibles, paliers perso (nom de phase, valeur, récompense) dans « Plus d'options » ; un palier est franchi quand la valeur affichée est atteinte.
- Initiation en 3 étapes, Journée tenue, modules activables, récap hebdo, agenda (plages + routines du jour).
- Sauvegarde : bandeau si le stockage est plein, 3 sauvegardes automatiques.
- Anti-triche : chaque annulation reprend son XP, plafonds journaliers (séances, objectifs, quêtes à volonté).
- Rappels serveur : non-négociables à partir de 7 h ; sw.js : seule l'app sert de copie hors ligne.

## Retour arrière
- Accès bloqué : retirer ACCESS_MODE et redéployer.
- Problème dans l'app : renvoyer le zip du build 77 (les sauvegardes v78 restent lisibles par la v77).

## Mise à jour du 14/10 (index.html, admin.html, access.js, members.js)
- Logo : icône et manifeste posés dès l'ouverture (avant, seulement après l'écran du code et jusqu'à 4 s plus tard → pas de logo sur l'écran du code et pour « Sur l'écran d'accueil »).
- iPhone : le bandeau ne dit plus « Installe l'app AVANT de commencer » (Safari est un vrai choix) ; bandeau masquable (✕) partout.
- Synchro : une copie serveur nettement plus ancienne que l'appareil n'écrase plus ses données ; la copie écartée est restaurable (Réglages → Données → Sauvegarde auto).
- Lien ouvert dans Instagram / TikTok / Snapchat : écran « ouvre-le dans Safari / Chrome » (bouton Chrome sur Android, ⋯ → navigateur externe sur iPhone, copier le lien) AVANT d'utiliser le code — plus d'appareil gaspillé.
- Lien ouvert dans Instagram alors que l'accès était déjà mémorisé : l'écran « ouvre dans Safari / Chrome » s'affiche aussi (avant, Instagram se réenregistrait en silence et prenait une place).
- Admin : chaque appareil est listé (« iPhone · Safari », « iPhone · Instagram », « Android · App installée »…) avec un ✕ pour en retirer un seul. Les appareils enregistrés avant cette mise à jour reçoivent leur nom à leur prochaine ouverture.
- Routine certains jours (demande bêta) : choix des jours L M M J V S D (raccourcis Lun-ven / Week-end) pour une routine quotidienne. Jour non prévu : « repos aujourd'hui », pas de pénalité, la série continue.
- Eau : plus de pénalité de nuit pour qui n'a jamais noté son eau (un nouveau testeur perdait de l'XP chaque jour sans comprendre).

## Mise à jour du 18/10 : simplification (loi de Hick), version validée — index.html seul
Rien n'est supprimé, tout est rangé.
- Écran Jour : panneau Objectifs vide et carte « Quêtes à heure fixe » vide masqués ; ils reviennent dès qu'il y a quelque chose dedans.
- Onglet Journal : apparaît dès qu'il y a une première journée dans l'historique (le lendemain).
- Initiation : seule la prochaine quête est détaillée, avec un « Montre-moi » violet ; les autres sont en gris et restent touchables.
- Stats : gestion des compétences derrière « ⚙ Gérer mes compétences ».
- Routine : compétence toujours visible ; heure, fréquence, matinale et pénalité dans « + Plus d'options » (ouvert automatiquement en modification si réglé).
- Quête : compétence toujours visible ; priorité, échéance, heure, répétition et sous-tâches dans « + Plus d'options ».
- Séance : « Annuler » (texte) · « ⏸ Plus tard » (encadré) · « ✓ Terminer » (bouton principal, le plus large). Toucher à côté de la fenêtre ferme aussi.
- Réglages : « Fermer » en bouton texte.
- Bandeau d'installation : n'apparaît plus sur l'écran tout neuf, mais dès la première action (premier XP gagné), le jour même.
- Inchangé par rapport à avant : bandeau « Bienvenue / Valide ta première action », succès « Initié », boutons violets de l'onglet Quêtes, 6 cases de difficulté des objectifs.
- Retour arrière : renvoyer le zip zenkai-maj-14oct.zip (version précédente, données compatibles).

## Mise à jour du 21/10 — index.html seul
- Prochaine quête : 1re ligne du bloc « Il te reste aujourd'hui » (quête non-négociable, puis routine ou quête à heure fixe la plus proche). Bouton ✓ (routine simple → écran « Un pas de plus ») ou ▶ (routine à étapes).
- Tout est fait : quand plus rien n'est à faire aujourd'hui → bilan du jour + choix de la quête non-négociable de demain. Les plages de l'agenda ne bloquent pas, elles sont annoncées (« Encore au planning : 23:00 Révisions »).
- Routines guidées : « Étapes guidées » dans le formulaire (modèles Soin du visage, soir, cheveux, Échauffement), une étape à la fois (Passer / Fait), validée si au moins la moitié des étapes est faite. Compétence Apparence créée au besoin.
- Séance guidée : « ▶ Mode guidé · série par série » dans la séance : reps et charge −/+, record en direct, repos 2:00 (+30 s, Prêt), écran de fin, puis « Terminer la séance » (records et XP comme avant).
- Hydratation : tes contenants (jusqu'à 3 boutons, réglables : ex. 500 seul), bouton « ↶ » qui annule le dernier ajout exact, rythme « en avance / en retard / dans le rythme » selon ta journée d'eau (8 h–22 h réglable), frise des verres du jour et « dernier verre il y a… » dans l'onglet.

## Mise à jour du 21/10 (suite) — index.html seulement
- Eau : les 6 boutons d'avant sont rétablis (+25, +50, +100, +250, +500, −100 ml) sur Jour et dans Quêtes. En plus : rythme de la journée, frise et heure du dernier verre, jusqu'à 3 contenants perso en boutons supplémentaires (⚙ Réglages de l'eau).
- Nutrition (module facultatif, désactivé par défaut : Réglages ⚙ → Mes modules → 🍽 Nutrition) : 4 repas en quêtes (estimer Léger/Normal/Copieux + protéines Peu/Une main/Deux mains, ou aliment précis au gramme), raccourcis en un tap, « Comme hier », base de ~33 aliments courants + aliments perso, mode « Protéines seulement », barres de la semaine. Objectifs saisis par l'utilisateur (aucune recommandation calculée). XP : +10 par repas (4 max), +20 à l'objectif protéines ; retirer un aliment reprend l'XP. Carte sur Jour, entrée dans le bouton +, repas du moment proposé en « Prochaine quête ».
- Thème Ombre et or (Réglages → Style visuel) : la mise en page Monarque en noir chaud et or.
- Record : bouton « 📤 Partager ce record » → image story 1080×1920 (sans nom de l'app), partage natif ou téléchargement.
- Nutrition (retours du 21/10) : « une main / deux mains » remplacé par Peu / Une portion / Double portion avec les grammes et un exemple (« 1 steak ou 3 œufs »). Réglages : tu choisis ce qui est mis en avant sur Jour (cercle : calories, protéines, glucides ou lipides) et ce qui s'affiche en plus (barres), avec aperçu en direct ; objectifs tous facultatifs. Le détail complet (les 4 valeurs) reste visible dans la fenêtre Nutrition. Raccourcis et semaine suivent la valeur mise en avant.
- Repas prévus (facultatif) : depuis la fenêtre Nutrition (« 📅 Prévoir » sur un repas, « Prévoir le même » s'il est déjà noté, ou « 📅 Prévoir un repas »). Nom, repas, aujourd'hui / demain / chaque semaine (jours au choix), heure facultative, aliments précis ou raccourcis, total kcal/prot./gluc./lip. en direct. Le repas apparaît dans l'Agenda (Ma journée, ligne orange, aussi les jours suivants), en Prochaine quête et sur la carte Nutrition. « ✓ Mangé » (ou la case dans l'Agenda) ajoute tous ses aliments d'un coup avec leurs valeurs ; « Pas cette fois » le masque pour la journée. Retirer les aliments reprend l'XP.
- Correctif : un raccourci touché sur Jour ne rouvre plus la fenêtre Nutrition fermée.
- 21/10 (v79) : eau — « Annuler le dernier ajout » retiré (le −100 ml reste). Agenda — bouton « 🍽 + Repas » pour prévoir un repas le jour affiché (aussi sur l'écran d'accueil de l'agenda) ; après l'enregistrement on revient sur ce jour ; toucher un repas dans l'agenda l'ouvre pour le modifier. Nutrition — seuls calories et protéines sont proposés comme objectifs ; glucides et lipides passent derrière « + Objectif glucides ou lipides » (leurs valeurs restent visibles dans la fenêtre Nutrition).
- 21/10 (v80) : nutrition — une valeur sans objectif s'affiche quand même en barre (pointillés) avec un lien « objectif ? » qui ouvre les réglages.
- 21/10 (v81) — le style des écrans guidés étendu au reste de l'app :
  - A « Validé » : écran de fin court (1,8 s, un toucher le ferme, ne bloque rien) pour une quête accomplie, un objectif atteint, l'eau à 100 %, un repas prévu validé, une session Focus terminée, une routine/quête créée. Si un autre écran est déjà affiché (record, palier, rang), on garde le bandeau.
  - B Pomodoro : seul le mode plein écran change (grand cercle qui se vide, segments des sessions, Arrêter / Démarrer-Pause, passe au vert pendant la pause). L'onglet normal est inchangé.
  - C Listes vivantes : barre à segments (routines du jour) sur Jour et dans Quêtes ; la case cochée « pop » avec une onde.
  - D Création guidée : « + Ajouter une routine », « + Nouvelle quête » et le bouton + ouvrent 4 écrans (nom/idées, compétence, difficulté avec les 6 cases, jours ou date). « Tout sur un écran » ouvre le formulaire complet pré-rempli. La modification garde le formulaire.
  - Correctif Ombre et or : les écrans guidés (routine, séance) ne s'affichaient pas dans ce thème ; les règles recolorées ne copient plus que les couleurs.
  - Nutrition : glucides et lipides sans objectif = valeur seule (sans barre ni lien).
- 21/10 (v82) — objectifs : la prochaine étape s'affiche sous chaque objectif à étapes ou examen, avec « ✓ Fait » (plus besoin d'ouvrir l'objectif). La case d'un objectif à étapes valide l'étape suivante. Étape franchie → écran Validé doré avec la barre des étapes (au lieu du bandeau) ; examen : une étape = l'onde, un chapitre entièrement fait ou maîtrisé = écran « Chapitre terminé / maîtrisé ». Correctif : la ligne ne fait plus déborder la page sur petit écran.
- 21/10 (v83) — règle des couleurs des écrans Validé : couleur du thème pour le quotidien (quête, routine, étape d'objectif, chapitre terminé, Focus, séance sans record — nouvel écran « Séance terminée ») ; bleu = eau ; orange = nutrition ; or + rayons + lueur = victoire rare (objectif atteint, chapitre maîtrisé ; le record garde son écran doré). En Ombre et or, l'or rare est plus clair que l'or du thème.
- 21/10 (v84) — l'or est réservé aux records et à l'objectif atteint : « Chapitre maîtrisé » passe dans la couleur du thème ; la ligne « Prochaine étape » et son bouton « ✓ Fait » aussi (ils étaient dorés).
- 21/10 (v85) — correctif : la ligne « Prochaine étape » réutilisait par erreur le nom de classe de la ligne « Prochain palier » (objectifs chiffrés), qui s'affichait en encadré depuis la v82 ; classe renommée (zk-gstep), affichage d'origine rétabli.
- 21/10 (v86) — examens : « Prochaine étape » en version compacte (une ligne : état · chapitre — étape · ✓ Fait).
- 21/10 (v87) — écran de fin de séance avec record : la coche passe en or (elle était violette). Correctif : dans les écrans de fin guidés (« Un pas de plus », fin de séance), le bouton principal s'écrasait en fine barre ; il a retrouvé sa hauteur.

## Audit complet du 21/10 (v88) — corrigé
- Nutrition : aliment perso de nouveau sélectionnable dans la recherche ; un aliment ajouté après avoir fermé « Prévoir un repas » va bien dans la journée (et plus dans un brouillon fantôme) ; changer la compétence Nutrition déplace l'XP du jour au lieu de la reprendre sur une autre (plus de transfert d'XP en boucle) ; l'XP du jour est rangée par date (deux appareils ne mélangent plus deux jours) ; aliments perso et raccourcis ont un identifiant (plus de perte à la synchro) ; « repas estimé » et quantités conservés (« Comme hier », « Prévoir le même ») ; le lien « objectif ? » de l'aperçu ne remet plus les réglages à zéro ; annuler la suppression d'un repas prévu garde les modifications ; bandeau « repas prévu » avec la bonne date ; repas hebdo absents des semaines avant leur création, ponctuels passés retirés de la liste ; quantité bornée à 2000 g ; fenêtre restée ouverte après minuit protégée ; repas prévu sur un créneau déjà noté → confirmation (plus de double comptage) ; suppression d'une compétence réassigne aussi la Nutrition.
- Prochaine quête : ne propose plus que les repas PRÉVUS dans leur créneau (avant : bloquée sur le repas du moment, « Tout est fait » jamais affiché) ; une quête non-négociable répétable déjà faite, expirée ou « à volonté » ne bloque plus la carte (avant : 2e toucher = XP reprise).
- Séance guidée : les exercices de distance (course…) ne disparaissent plus à l'enregistrement ; fermer pendant un repos garde les séries faites.
- Records : au-delà de la limite de séances du jour, plus de « +XP bonus » affiché à tort ; l'écran « Objectif atteint » ne se superpose plus à la carte record ; image de partage préparée à l'avance (le partage fonctionne sur iPhone), secours : image affichée (appui long pour l'enregistrer) ; textes de l'image limités à la largeur.
- Écran Validé : le toucher qui le ferme ne coche plus rien en dessous ; XP affichée = XP réellement donnée (examen, eau qui franchit palier + objectif).
- Objectifs : décocher une étape reprend son XP.
- Création guidée : une idée n'active plus en cachette la pénalité de retard ; heure et date lues aussi sur iPhone (événement change).
- Pomodoro : le titre de l'onglet revient après le plein écran.
- Mise en page : plus de débordement horizontal de la page Quêtes sur petit écran (320–360 px), dans tous les thèmes.
- 21/10 (v89) — Pomodoro : plus d'écran « Validé » à la fin de chaque session de 25 min (retour au petit bandeau « POMODORO TERMINÉ »). Le plein écran reste.
- 21/10 (v90) — Pomodoro : l'écran « Validé » revient une seule fois par jour, quand le cycle est bouclé (objectif de sessions atteint, ex. 4/4), avec les segments des sessions et l'XP session + bonus ; les autres sessions gardent le petit bandeau.
- 21/10 (v91) — Passage de rang « Sceau » : l'ancien écusson flotte au-dessus d'un sceau posé au sol (le cadran à graduations, dans la couleur de l'ancien rang) qui tourne de plus en plus vite et aspire l'énergie ; l'écusson s'y enfonce, le sceau prend la couleur du nouveau rang, une colonne de lumière monte, le nouvel écusson descend et se pose (flash coloré, onde), puis le sceau se redresse derrière lui et continue de tourner (1 tour en 12 s). Boutons au bout de 3,7 s. Animation pilotée image par image (plus fluide sur iPhone), sons et vibration recalés ; « animations réduites » : état final direct.
- 21/10 (v92) — Examen réussi : l'XP dépend des jours de révision (jours différents où une étape avance ou un pomodoro lié est fait) et plus de l'âge de l'objectif. XP complète après 1 (E), 2 (D), 3 (C), 5 (B), 7 (A), 10 (S) jours ; « 📅 x/5 jours de révision » affiché dans la fiche. Avant : un examen ajouté peu avant la date rapportait presque 0 XP, et un examen créé il y a longtemps rapportait tout sans révision. Les examens créés avant cette version gardent le meilleur des deux calculs.
- 21/10 (v92) — Anneaux (protéines/calories, pomodoro plein écran, routine guidée) : la lueur est appliquée à l'anneau entier ; sur iPhone elle ne dessine plus un rectangle autour du cercle.
- 21/10 (v95) — Démarrage : quitter l'app (changer d'app, verrouiller l'écran) PENDANT le chargement écrivait une sauvegarde vide (« null ») à la place des données ; au lancement suivant l'app restait bloquée sur « CONNEXION AU SYSTÈME… » (bug présent depuis longtemps, vu en préprod). Corrigé : aucune sauvegarde tant que les données ne sont pas chargées, une sauvegarde vide est refusée, et une sauvegarde illisible est remplacée par la dernière sauvegarde automatique. En cas d'erreur au démarrage, le message s'affiche au lieu d'un écran figé.
- 22/10 (v96) — Retours de test de Moustapha :
  - Séance guidée : les exercices de distance (course…) font partie du guidé : distance (±0,5 km) et temps (±1 min) préremplis avec la dernière sortie, « ✓ Fait » ; le fractionné est affiché tel quel. Écran de fin « 2 séries · 1 sortie ».
  - Examens dans la liste : la case ne sert plus qu'à VALIDER, le jour de l'examen (ou après) → « Comment s'est passé l'examen ? » Réussi / Pas cette fois / Plus tard. Avant la date, un simple 📚 (plus de fausse case à cocher) ; la fiche s'ouvre par « ouvrir › ». Les jours de révision (« 📅 2/5 j ») sont affichés dans la ligne.
  - Création guidée d'une routine : 5e étape « Des étapes à suivre ? » (modèles Soin du visage, Échauffement…, ou ses propres étapes) ; une idée comme « Soin du visage » préremplit ses étapes.
  - Focus : cycles. Réglages : sessions par cycle (1 à 8) et grande pause (1 à 45 min), préréglages 25/5 ×4 (grande pause 15), 50/10 ×2 (20), 90/20 ×1. Après chaque cycle : grande pause et écran « Cycle terminé » ; l'objectif du jour garde son bonus. Plein écran : « Cycle 2 · 3/4 ».
  - Nutrition : 14 repas types dans « Prévoir un repas » (petit-déj., déjeuner/dîner, collation), sans porc ni alcool, valeurs calculées depuis la table d'aliments (ex. poulet 150 g, riz 200 g, brocoli 150 g, huile 10 g = 648 kcal, 56 g de protéines).
  - Plusieurs examens (rubrique « Mes examens ») : chaque examen dont la date est arrivée a son bouton « ✓ Déclarer le résultat » (il n'existait que pour un examen seul) ; les jours de révision sont affichés sur chaque ligne.
  - Course en mode guidé : distance et temps se tapent aussi exactement (5,37 km · 31:45 · 1:02:10) en touchant le chiffre ; les boutons − / + restent (±0,5 km, ±1 min).
- 22/10 (v99) — Guide de l'app : 28 fonctions en 8 rubriques (journée, routines, quêtes, objectifs, sport, focus, eau/nutrition/agenda, toi et l'app), une phrase chacune et un bouton « Essayer » qui ouvre l'endroit exact ; un module coupé propose « Activer ». Accès : carte « Tout ce que l'app sait faire » sur Jour (une fois, masquable), bouton dans Réglages, et un « ? » à côté des titres (Routines, Quêtes, Objectifs, Séances, Gourde, Pomodoro, Semaine type, Compétences…) qui ouvre la bonne rubrique.
- 22/10 (v99) — Pomodoro sur une quête : possible aussi pour les quêtes répétables ; le temps passé s'affiche lisiblement (⏱ 1h15).
- 22/10 (v100) — Boutons « ? » à côté des titres retirés pour l'instant (à remettre plus tard) ; le guide reste accessible par la carte de Jour et le bouton des Réglages.
- 22/10 (v101) — Boutons « ? » remis à côté des titres (Il te reste aujourd'hui, Routines, Quêtes, Objectifs, Séances, Gourde, Pomodoro, Ma journée / Semaine type, Compétences) : ils ouvrent directement la bonne rubrique du guide.
- 22/10 (v102) — Lignes d'objectif (Jour et Quêtes) : l'échéance (⏰ J-43) et les boutons ✎ ✕ passent sur la ligne du nom, en plus petit ; la barre, les paliers (départ / cible) et les textes prennent toute la largeur au lieu d'être compressés dans la moitié gauche.

## 25/10 — Ombre et or : chrono du pomodoro invisible
- Le chrono (et le titre CHASSEUR) apparaissait comme un rectangle clair : la règle Ombre et or utilisait `background:` qui annule le découpage du dégradé sur le texte. Remplacé par `background-image:`.


## 27/10 — Fiche de progression par exercice
- Sport → Historique : touche un record pour ouvrir la fiche de l'exercice. Aussi le bouton 📈 à côté d'un exercice déjà pratiqué, pendant la saisie d'une séance.
- Séries : record au poids du corps, le plus lourd, courbe des reps au poids du corps, courbe de la charge ajoutée, meilleur résultat à chaque charge, progression sur 4 semaines.
- Course : tes temps sur 1 km / 5 km / 10 km / semi / marathon (au prorata dans une sortie plus longue), plus longue sortie, meilleure allure. Autres distances : km par séance.
- Aucune donnée nouvelle : tout est calculé à partir des séances déjà enregistrées.

## 27/10 (3) — Records selon la charge
- Deux sortes de records sur un exercice en séries : la charge max (le plus lourd jamais soulevé), et plus de reps qu'avant à la même charge (poids du corps compris, ex. « Tractions · à +5 kg », « Développé couché · à 70 kg »).
- Un record de reps à une charge ne compte que si tu n'as jamais fait autant de reps avec plus lourd. La 1re fois à une charge n'est pas un record.
- Pendant la saisie : « à +5 kg : 8 reps max » sous l'exercice, et l'annonce du record avant de terminer.

## 27/10 (2) — Exercice déjà fait = tes anciennes perfs
- Dès que le nom correspond à un exercice déjà fait (tapé ou choisi dans les suggestions du clavier), la ligne vide se remplit avec ta meilleure perf : séries, reps, kg. Pour un exercice fait au poids du corps et lesté, l'app prend la même sorte que ta dernière séance.
- Rien n'est écrasé : seulement si reps et kg sont vides. Même chose avec les boutons de tes objectifs.
- Bug corrigé : en tapant « Développé », la ligne passait toute seule en mode Distance (« Dévelo » était lu comme « vélo »).

## 02/11 — Séance guidée : repos
- La série suivante affichait « ensuite », qui débordait de sa case. Elle affiche maintenant l'objectif en gris (« → 8 »). Les textes des cases ne débordent plus (points de suspension si besoin).
- Le cercle du repos : la lueur était coupée par des traits droits sur iPhone (filtre CSS rogné par Safari). Elle est maintenant dessinée par le SVG lui-même.
- Charge en séance guidée : la charge peut être tapée exactement (ex. 17,5 ou 1,25 ; vide = poids du corps). Le pas des boutons − et + se change d'un toucher sur « ± 2,5 kg » sous la charge (1 → 2,5 → 5 kg), retenu pour les séances suivantes.
- Repos au choix en séance guidée : entre séries (2 min par défaut) et entre exercices (3 min par défaut). Choix 1 min, 1:30, 2 min, 3 min, 4 min directement sur l'écran de repos, retenu pour les séances suivantes. Boutons −30 s / +30 s. Entre deux exercices, l'écran affiche « Puis : <exercice suivant> ».

## 04/11 — Ne rate jamais deux fois
- Routines : rater UNE occurrence prévue (un jour, un jour prévu, une semaine ou un mois) ne casse plus la série ni ne coûte la pénalité de série rompue. En rater deux d'affilée casse la série (et la pénalité tombe, comme avant).
- La routine affiche « ⚠ raté la dernière fois : pas deux » le jour où il faut la refaire, et un rappel « Ne rate pas deux fois » s'affiche une fois par jour au lancement.
- Série de journées tenues : même règle (un jour non tenu toléré, deux d'affilée cassent la série). Le jour raté ne compte pas dans le nombre.
- Décocher une routine cochée après un raté remet la vraie dernière fois (le raté reste un raté).
- Journée tenue : la fenêtre explique la règle (« Ne rate jamais deux fois »), et l'affichage dit « série de N j » au lieu de « N j d'affilée ».
- Notification « Ne rate pas deux fois » (app fermée, via le canal des rappels déjà en place, aucun changement côté serveur) : le jour où il faut rattraper une routine ratée, 1 h avant son heure (07:00 au plus tôt), sinon à 09:00. Routine avant 8 h (ex. se lever) : rappel la veille à 21:00 si elle n'est pas faite. Cocher la routine met le serveur à jour en quelques secondes, donc pas de faux rappel.
