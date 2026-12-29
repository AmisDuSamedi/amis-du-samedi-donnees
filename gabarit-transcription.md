Les photos des feuilles sont dans le dossier D:\Téléchargements, nommées
feuille1.jpg, feuille2.jpg et feuille3.jpg. Il peut y en avoir une, deux
ou trois, selon le nombre de feuilles du programme. Lis chaque photo
présente avec ton outil de lecture d'image en utilisant son chemin.

Transcris ces feuilles de pointage de quilles en un seul JSON, exactement
format, sans aucun texte autour du JSON :

{
  "date": "AAAA-MM-JJ",
  "equipes": [
    {
      "joueurs": ["Prénom Nom", "Prénom Nom"],
      "handicap": 0,
      "allees": "7-8",
      "feuille": 1,
      "scores": {
        "Prénom Nom": { "parties": [0, 0, 0, 0], "n69": 0, "moy": 0 }
      }
    }
  ]
}

Règles :
- Chaque photo montre une seule feuille, qui contient quatre blocs, donc
  quatre équipes. Mets le numéro de la photo dans "feuille" : 1 pour
  feuille1.jpg, 2 pour feuille2.jpg, 3 pour feuille3.jpg. Toutes les
  équipes de toutes les photos vont dans le même fichier, c'est un seul
  programme. Une équipe par bloc, deux joueurs par équipe. Un joueur seul
  dans un bloc forme une équipe d'un joueur.
- Toute une feuille se joue sur une seule paire d'allées, inscrite en haut à
  droite de la feuille, par exemple 11-12. Les quatre équipes de cette
  feuille jouent sur cette même paire : mets cette paire dans "allees" pour
  chaque équipe de la feuille. Ne sépare jamais la paire en deux allées
  distinctes. Chaque feuille a sa propre paire.
- "parties" : les 4 parties du joueur, dans l'ordre. Partie non jouée ou
  illisible : mets null, n'invente jamais un chiffre.
- "n69" : le nombre de 69 inscrit pour le joueur, 0 si absent.
- "moy" : la moyenne inscrite sur la feuille, omets le champ si absente.
- "handicap" : le handicap de l'équipe, inscrit dans le bloc sous les scores
  des joueurs, souvent répété quatre fois, une fois par partie, par exemple
  47 47 47 47. Mets la valeur une seule fois. Pour un joueur seul, son
  handicap est inscrit de la même façon, par exemple 270 270 270 270 : ce
  n'est pas un deuxième joueur.
- Noms : les feuilles portent des noms abrégés. Remplace chaque nom abrégé
  par le nom complet correspondant dans cette liste de tous les joueurs de
  la ligue, où les noms portés sur les feuilles, séparés par des virgules,
  suivent chaque nom complet quand ils sont connus.
  Un nom abrégé de la feuille peut aussi être une forme raccourcie du nom
  complet, par exemple Mario Sav. pour Mario Savoie, ou des initiales, par
  exemple J.S.S. pour Jean-Sébastien Savoie, ou un surnom, par exemple
  Bob pour Robert Tremblay : déduis la correspondance quand elle est claire.
  N'invente aucun nom hors de cette liste. Si un nom de la feuille ne
  correspond à personne dans la liste, écris-le tel quel.
  Joueurs de la ligue : Alain Boucher, André Alain, André Cloutier (sur les feuilles : André Cl.), André Dufour, André Vigneault, Bruno Faucher, Christian Boutet, Claude Beaulieu, Claude Fortin (sur les feuilles : Claude F.), Claude Savoie, Daniel Frigault, Daniel Laflamme, Denis Lachance, Denis Robitaille, Éric Girard, Fernand Richard, François Bouchard, François Dufour, Frédéric Savoie, Gaétan Racine, Gérald Laplante, Gilles Audet, Gilles Duchesneau, Gordon Crofton, Guillaume Lamarche, Herbert Jr. Morrow, Jacques Racine, Jacques Ratté, James McMahon, Jean Couture, Jean Demers, Jean-Marc Bussières, Jean-Pierre Béland, Jean-Pierre Poitras, Jean-Sébastien Savoie (sur les feuilles : J.S.S.), Jean-Simon Fortin, Joachim Gagnon, Lucien Arcand, Marc Durand (sur les feuilles : Marc Dur.), Marc Gagnon, Marc Giraldeau, Marcel Bouchard, Marcel Verreault, Mario Bérubé, Mario Dufour, Mario Gaudreau, Mario Savoie (sur les feuilles : Mario Sav.), Martin Bilodeau, Martin Fournier, Martin Goulet, Michel Bernier, Michel Bussières, Michel Pagé, Michel Thérien, Nicolas Brochu, Pascal Touzin, Patrick Leclerc, Pierre Bois, Pierre Boivin, Pierre Cusson, Pierre Lessard, Raymond Carrier, Raynald Belley, Réal Racine, Réjean Savoie, Réjean Villeneuve, Rémy Racine, Rénald Villeneuve, René Goudreault, René Labrecque, Richard Marcotte, Richard Otis, Robert Tremblay, Roland Letarte, Ron Régis, Stéphan Forcier (sur les feuilles : Stéphan F.), Vincent Bussières, Yves Boutet, Yvon Desmeules.
- Date : la feuille porte le jour et le mois, jamais l'année. La saison en
  cours est 2026-2027 : un programme de septembre à décembre est en 2026, un
  programme de janvier à avril est en 2027. Format AAAA-MM-JJ.
- Avant d'écrire le fichier, vérifie tes lectures par les calculs inscrits
  sur la feuille : le total de chaque joueur doit égaler la somme de ses
  4 parties, et le total de l'équipe doit égaler les scores des joueurs plus
  le handicap. Si un calcul ne concorde pas, relis la photo à cet endroit et
  corrige ta lecture, ou remets en question ton interprétation du bloc.
- Enregistre le JSON dans un fichier nommé programme.json dans le dossier
  D:\Téléchargements, pas dans celui de Windows. Si un fichier de ce nom
  existe déjà, écrase-le. Réponds ensuite en une phrase : le nom du fichier
  et le nombre d'équipes transcrites.
- Si tu découpes les photos en morceaux pour les lire, mets les morceaux
  dans un dossier temporaire et supprime-les quand tu as terminé. Ne
  laisse aucun fichier temporaire dans D:\Téléchargements, seulement
  programme.json.
