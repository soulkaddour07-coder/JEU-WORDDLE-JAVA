# Find My Word – jeu de type Wordle en Java

Projet académique (SAÉ S2.01 « Développement d'une application », BUT Informatique, IUT de Villetaneuse – Université Sorbonne Paris Nord), réalisé en binôme par **Soulayman Kaddour** et **Sandro Kardava**.

**Find My Word** est une version simplifiée du jeu Wordle, jouable dans le terminal. Le programme choisit un mot secret de 5 lettres sans lettre répétée, et le joueur dispose de 6 tentatives pour le trouver.

## Règles du jeu

- Le joueur saisit son pseudo, puis propose des mots de 5 lettres.
- Une saisie invalide (pas 5 lettres, caractères non alphabétiques, lettre répétée) affiche un message d'erreur et ne compte pas comme un essai.
- Après chaque tentative, chaque lettre reçoit un résultat :
  - `OK` : la lettre est bien placée ;
  - `PRESENT` : la lettre est dans le mot, mais pas à cette place ;
  - `ABSENT` : la lettre n'est pas dans le mot.
- Score : 6 points si le mot est trouvé au 1er essai, 5 au 2e… et 1 au 6e.

Exemple d'affichage (mot secret : « cadre ») :

```
Tentative 1 : table
[ T ][ A ][ B ][ L ][ E ] -> ABSENT OK ABSENT ABSENT OK
```

## Lancer le jeu

Prérequis : Java (JDK 17 ou plus récent). Placez-vous dans le dossier `FindMyWord/`.

```bash
# Compilation
javac -cp lib/wordset.jar -d bin src/game/*.java

# Lancement (Linux / macOS)
java -cp "bin:lib/wordset.jar" game.Main

# Lancement (Windows)
java -cp "bin;lib/wordset.jar" game.Main
```

Le fichier de mots `data/mots.json` est lu avec un chemin relatif : lancez bien la commande depuis `FindMyWord/`.

## Conception

La modélisation UML a été faite avant le code (diagramme dans `FindMyWord/uml/`).

| Classe | Rôle |
|---|---|
| `Word` | Représente un mot et vérifie sa validité (longueur, lettres uniquement, pas de lettre répétée) |
| `Tentative` | Associe un mot proposé au résultat de chacune de ses lettres |
| `ResultatLettre` | Énumération : `OK`, `PRESENT`, `ABSENT` |
| `Game` | Logique de la partie : analyse des tentatives, fin de partie, calcul des points |
| `Joueur` | Pseudo, score et saisie au clavier |
| `Affichage` | Tout l'affichage texte (grille, messages, erreurs) |
| `WordRepository` | Interface décrivant une source de mot secret |
| `WordRepositoryAleatoire` / `WordRepositoryFixe` | Mot tiré au hasard (jeu réel) ou mot fixe (tests) |
| `Main` | Point d'entrée : assemble les objets et lance la partie |

Principes de programmation orientée objet mis en œuvre :

- **Encapsulation** : tous les attributs sont privés ; la validité d'un mot est calculée par `Word.estValide()`.
- **Polymorphisme** : `Game` utilise un `WordRepository` sans savoir s'il s'agit d'une source aléatoire ou fixe, ce qui permet de tester le jeu avec un mot connu sans modifier `Game`.
- **Séparation logique / affichage** : `Game` ne fait aucun affichage direct, il délègue à `Affichage`.

## Structure du dépôt

```
FindMyWord/
├── data/mots.json       # liste des mots
├── lib/wordset.jar      # bibliothèque de lecture des mots (fournie)
├── src/game/            # code source Java
├── tests/               # test de la bibliothèque WordSet
└── uml/uml.png          # diagramme de classes
Rapport_FindMyWord_Kardava_Sandro_Kaddour_Soulayman.pdf
```

## Auteurs

- Soulayman Kaddour – [github.com/soulkaddour07-coder](https://github.com/soulkaddour07-coder)
- Sandro Kardava

Étudiants en BUT Informatique, IUT de Villetaneuse.
