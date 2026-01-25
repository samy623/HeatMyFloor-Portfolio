# HeatMyFloor - Planificateur de Planchers Chauffants 🏠🌡️

> ⚠️ **Note Importante :** Ce projet a été réalisé dans un cadre académique. Pour des raisons d'intégrité et de propriété intellectuelle, le code source complet n'est pas public. Ce dépôt sert de démonstration technique de l'architecture, de l'interface et des algorithmes développés.

![Vue d'ensemble complexe](HeatMyFloor_Hexagon.png)

## 🎯 Présentation Technique
**HeatMyFloor** est une application de bureau (Desktop) permettant aux ingénieurs de concevoir et valider l'installation de câbles chauffants. Le logiciel assure que l'installation respecte les normes électriques et physiques strictes (distances aux murs, rayons de courbure).

### 🛠 Stack Technologique
* **Langage :** Java (100%)
* **Interface Graphique :** Swing / Java2D (Rendu graphique personnalisé)
* **Architecture :** MVC (Modèle-Vue-Contrôleur)
* **Design Patterns :** Observer, Command (pour Undo/Redo), Singleton

## 🧠 Défis Techniques & Solutions

### 1. Algorithme de Remplissage & Collision
Le cœur du logiciel est un algorithme capable de générer un tracé de câble (orange) qui couvre la surface maximale tout en contournant les obstacles.
* Gestion des distances de sécurité dynamiques.
* Détection de collision Polygone/Polygone et calcul de géométrie vectorielle.

![Algorithme de contournement](HeatMyFloor_Pathfinding.png)

### 2. Modélisation de Données & Polymorphisme
L'application gère une hiérarchie de classes complexe pour les objets de la pièce :
* **Meubles Standards :** Tables, Lits (Obstacles simples).
* **Meubles Sanitaires :** Douches, Toilettes. Ces objets héritent d'une classe parente mais ajoutent la gestion des **drains** (trous d'évacuation), créant des zones d'exclusion internes circulaires au sein d'un obstacle rectangulaire.

![Configuration détaillée et gestion des drains](HeatMyFloor_Properties.png)

---

## 📖 Manuel d'Utilisation & Fonctionnalités

### Démarrage

#### Option 1 : Double-cliquer sur le fichier JAR
Si vous avez un fichier JAR (par exemple `equipe38.jar`), double-cliquez dessus pour lancer l'application directement.

#### Option 2 : Ligne de commande
```bash
java -jar equipe38.jar
