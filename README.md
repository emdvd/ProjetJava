# ProjetJava

Auteur : Emma David — EPF, 2A


## Contexte

J'ai utilisé un petit programme Java comme support pour ce TP afin d'apprendre à suivre les modifications d'un projet avec Git et GitHub.


## Objectifs

Créer un dépôt GitHub et le cloner sur mon ordinateur.

Enregistrer les différentes étapes du travail avec des commits.

Envoyer mes modifications avec git push et récupérer celles du dépôt avec git pull.


## Fonctionnalités réalisées

Le programme permet de créer des objets Personne, de modifier leur nom, leur prénom et leur âge, de les présenter et de vérifier s'ils sont majeurs. La classe Main contient plusieurs exemples pour tester ces méthodes, notamment le passage de 16 à 18 ans et le cas d'un âge négatif.

## Technologies utilisées

Java et le JDK pour le programme et sa compilation.

Git pour le suivi des versions.

GitHub pour héberger le dépôt et consulter son historique.


## Structure

```
ProjetJava/
├── src/
│   ├── Main.java       # Point d'entrée : crée et manipule des objets Personne
│   └── Personne.java   # Classe Personne (nom, prénom, âge)
├── README.md
└── .gitignore
```

## Prérequis

Java (JDK) installé. Pour vérifier, tapez dans un terminal :

```bash
java -version
javac -version
```

## Ouvrir le projet

- **Avec un IDE** (IntelliJ, VS Code, Eclipse) : ouvrez le dossier `ProjetJava`, puis lancez `src/Main.java`.
- **Avec un éditeur de texte** : les fichiers `.java` s'ouvrent avec n'importe quel éditeur (Bloc-notes, TextEdit…).

## Exécuter le programme

Depuis un terminal, dans le dossier `ProjetJava` :

```bash
cd src
javac Main.java Personne.java
java Main
```

## Résultat attendu

```
Bonjour, je m'appelle Marie Dupont et j'ai 20 ans.
Bonjour, je m'appelle Lucas Martin et j'ai 16 ans.
Bonjour, je m'appelle Inconnu Inconnu et j'ai 0 ans.
Après modification : Personne [nom=Bernard, prenom=Léa, age=25]
Lucas est majeur ? false
Deux ans plus tard, Lucas a 18 ans. Majeur ? true
Âge invalide, il doit être positif.
Personne [nom=Dupont, prenom=Marie, age=0]
```
