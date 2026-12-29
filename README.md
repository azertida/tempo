# Tempo

*Tempo* : « le temps » et « le rythme », en italien.

Un agenda pensé autrement, pour une seule personne, qui sépare **ce qui revient** de **ce qui arrive**.

## Principes

1. **Séparer ce qui revient de ce qui arrive.** La trame (sans date, stable) en fond ; la semaine réelle par-dessus.
2. **L'habillage de Corsia** : mêmes couleurs (palette des catégories accordée à Corsia, le bleu en tête), mêmes polices, même sobriété.
3. **À l'ouverture, la journée en cours.** La semaine est à un geste, avec la rangée de jours en bas de l'écran, à portée de pouce.

## Comment ça marche

- **Mes trames** : une trame par type de période (périodes de cours, sans cours…). Chaque trame est une semaine type faite de blocs : un jour, une catégorie, une heure de début et de fin.
- **Mon calendrier** — *quelle semaine je vis* : les périodes, c'est-à-dire quelle trame s'applique du … au … (cours, vacances…). Un congé peut avoir sa propre trame, ou aucune. Le calendrier **change** la semaine type. Quand deux périodes se chevauchent, la plus récemment ajoutée l'emporte (un congé au milieu d'une période de cours, par exemple). En dehors des périodes, une trame par défaut, ou rien.
- **Ma journée** (écran d'ouverture) : les blocs de la trame en teinte pâle et les rendez-vous en carte pleine, avec « En cours », « Ensuite », le temps libre entre deux blocs et une ligne violette pour l'heure qu'il est. En bas de l'écran, toujours visibles, les 14 prochains jours, avec un point de couleur par élément de la journée, dans l'ordre chronologique (quatre par ligne sur deux lignes ; au-delà de huit, les sept premiers et « +n »), et un cadre en pointillés pour les congés.
- **Rendez-vous** (« + Rendez-vous » sur Ma journée) : un titre, une date, une heure de début et de fin, une catégorie facultative. Quand un rendez-vous tombe pendant un bloc de la trame, la carte l'indique (« pendant Club »). Toucher un rendez-vous permet de le modifier ou de le supprimer. Pendant la saisie, ce qui est tapé reste en place, même si on change de jour ou quitte l'appli un instant.
- **À faire** (« + À faire » sur Ma journée) : une tâche avec un titre et une échéance, sans heure. Les tâches du jour s'affichent en haut de la journée, avec une case à cocher ; une tâche non faite à son échéance reste affichée aujourd'hui, en rouge brique, « en retard ». Dans la rangée, chaque tâche à faire est un anneau bleu (rouge brique si elle est en retard), avant les points de la journée. Les tâches n'ont pas de couleur de catégorie, et les tâches sans échéance n'ont pas leur place dans Tempo.
- **Chaque mois** (dans Mes trames) : les tâches qui reviennent à date fixe, quelle que soit la période (« le 5 de chaque mois »). Ce qui revient reste du côté des trames. Le jour venu, la tâche apparaît dans « À faire », cochable pour ce mois-là ; non faite, elle reste affichée en retard jusqu'à ce qu'on la coche ou que la suivante arrive, sans s'empiler. Un 29, 30 ou 31 tombe le dernier jour des mois plus courts.
- **Circonstances** — *dans quel cadre je la vis* (bouton « + Circonstance » sous Ma journée) : ce qui colore des jours sans changer la trame ni occuper de créneau. Un contexte subi (grève, météo exceptionnelle, travaux), un contexte vécu (trois jours en famille pendant des vacances) ou une fenêtre pour agir (renouveler un passeport). Un intitulé, du… au… Un bandeau sable, marqué « Circonstance » et coiffé d'un trait, s'affiche en tête de journée, et un fin trait en haut de la carte du jour. Saisie à la main uniquement.

  *Le test : si ça change ce que je fais d'habitude, c'est le calendrier ; si ça dit dans quel cadre je le vis, c'est une circonstance. Les deux s'empilent : dix jours de congé au calendrier, dont trois en famille en circonstance.*
- **Plus tard** (sous Ma journée, replié par défaut) : les rendez-vous et les tâches au-delà des 14 jours de la rangée, triés par date, pour vérifier ce qui est noté, les modifier ou les supprimer.
- **Chevauchements** : quand deux rendez-vous (ou un rendez-vous et une séance Corsia) se chevauchent, chacun l'indique en violet (« ⚠ en même temps que … ») et le jour porte un petit ⚠ dans la rangée.
- **Couleurs réservées** : le bleu clair (séances Corsia), le bleu-gris (rendez-vous sans catégorie) et le violet (heure, « pendant », ⚠) ne sont jamais donnés à une catégorie. Les catégories ont douze couleurs ; une catégorie qui portait une couleur réservée ou retirée en reçoit une libre (l'ardoise, retirée, devient le chocolat ; sinon l'ocre en priorité).
- **Saisons** : le fond se teinte à peine selon la saison météo — crème doré en automne (1er septembre), gris perle en hiver (1er décembre, cartes et bordures refroidies), vert Lacoste clair au printemps (1er mars), lavande en été (1er juin). La barre d'état du téléphone suit.
- **Exceptions** : toucher un bloc de la trame, puis « Pas ce jour-là » ; il apparaît barré ce jour-là seulement, et la trame reste intacte.
- Les rendez-vous, exceptions et tâches faites passés depuis plus de 60 jours s'effacent tout seuls ; une tâche non faite ne s'efface jamais.
- **Corsia** (dans « Ce que Tempo garde ») : on colle le lien de secours de Corsia. Tempo y lit le cercle et les habitudes, puis demande au serveur de Corsia le programme des cours et les fermetures (au plus toutes les 30 minutes). Les séances habituelles apparaissent dans Ma journée en bleu clair, une heure chacune, sauf pendant les fermetures ; « Pas ce jour-là » fonctionne aussi pour elles. Les « cette fois » et « pas cette fois » restent dans Corsia ; si les habitudes changent, on recolle le lien.
- **Reprendre de Ma trame** : le fichier exporté par Ma trame s'importe une fois ; chaque modèle devient une trame, les catégories gardent leur nom et prennent les couleurs de Tempo (les couleurs de Ma trame ne sont pas reprises).

## Données

Tout reste sur le téléphone (stockage local, préfixe `tempo.`). Pas de serveur à soi (seule exception : si Corsia est liée, Tempo lit le programme des cours sur le serveur de Corsia, sans rien y envoyer de ses données), pas de compte, pas d'accès à l'agenda du téléphone, aucun appel extérieur (les polices sont hébergées avec l'appli).

Sur iPhone, l'appli installée sur l'écran d'accueil a son propre stockage, séparé de Safari : la **sauvegarde** (fichier JSON) sert à changer de téléphone ou à réinstaller.

## Fichiers

- `index.html` : l'appli (HTML, CSS, JavaScript), avec `VERSION` affichée en bas de l'écran.
- `sw.js` : mise en cache hors connexion — **augmenter `CACHE_NAME` à chaque mise à jour**.
- `manifest.webmanifest`, `icones/`, `polices/`.

## Crédits

- Polices : Fraunces et Atkinson Hyperlegible, licence SIL OFL 1.1 (voir `polices/`).
