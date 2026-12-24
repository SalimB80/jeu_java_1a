# Dungeon Crawler

Petit jeu 2D en Java (Swing), réalisé en première année à l'ENSEA. On dirige un personnage animé dans un niveau bordé d'arbres et d'obstacles.

<img src="docs/jeu.png" alt="Le personnage dans le premier niveau, entouré d'arbres" width="300">

## Lancer le jeu

Il faut un JDK (14 ou plus). Depuis la racine du dépôt :

```bash
javac -encoding UTF-8 -d out src/*.java
```

```bash
java -cp out MenuPrincipal
```

`Entrée` démarre la partie, les flèches déplacent le personnage, y compris en diagonale.

## Fonctionnement

Trois moteurs sont appelés toutes les 50 ms :

| Classe | Rôle |
|---|---|
| `GameEngine` | Lit le clavier et choisit la direction |
| `PhysicEngine` | Déplace le personnage s'il n'y a pas de collision |
| `RenderEngine` | Dessine le décor et le personnage |

Le décor est lu dans [`data/level1.txt`](data/level1.txt) : modifier ce fichier suffit à changer le niveau.

| Caractère | Élément |
|---|---|
| `T` | Arbre (bloquant) |
| `R` | Rocher (bloquant) |
| `P` | Piège (bloquant, sans dégâts pour l'instant) |
| espace | Herbe |
