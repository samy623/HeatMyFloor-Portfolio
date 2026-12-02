# HeatMyFloor - Planificateur de Planchers Chauffants 🏠🌡️

*[English version](https://github.com/samy623/HeatMyFloor-Showcase)*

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

## 🔎 Fonctionnalités Implémentées

### Interface Utilisateur (GUI)
L'interface a été conçue pour maximiser l'ergonomie via trois zones distinctes :
- **Palette d'outils (Gauche)** : Création rapide d'objets et contrôles de zoom.
- **Canvas Interactif (Centre)** : Zone de dessin vectoriel supportant le zoom, le scroll et le drag-and-drop.
- **Inspecteur de Propriétés (Droite)** : Permet l'édition précise des coordonnées et dimensions.

### Système de Gestion de Pièce
* **Création Dynamique :** L'utilisateur peut définir des dimensions de pièce personnalisées.
* **Validation Temps Réel :** Le système empêche physiquement la superposition d'objets (Collision Detection).
* **Unités Impériales :** Gestion native des pieds et pouces avec conversion automatique.

### Modes d'Édition
L'application sépare la logique en deux modes distincts (Pattern State) :
1.  **Mode Architecture :** Placement des murs et des meubles.
2.  **Mode Ingénierie (Fil) :** Installation du câblage chauffant avec validation des contraintes (orientation, offset).

### Fonctionnalités Avancées
* **Historique d'actions :** Système d'Annuler/Rétablir (Undo/Redo) via le pattern Command.
* **Persistance :** Sauvegarde et chargement des plans (Sérialisation).
