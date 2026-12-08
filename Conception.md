# Conception

### Application : **Cloud Region Picker**

---

## 1. Objectif général

L’application **Cloud Region Piecker** permet :

* de charger un jeu de données JSON local ou une source publique
* de décrire fournisseur, zone, caractéristiques et latance indicative
* de filtrer et trier les régions selon plusieurs critère
* de comparer deux régions en affichant la source et la date des données
* de gérer les erreurs de saisie, les données absentes et les erreurs de réseau

Elle illustre :

* la lecture et le parsing
* le passage de données entre activités
* une base SQLite
* un adapter pour afficher la liste des régions
* la gestion du réseau

---

# 2. Architecture fonctionnelle

## 2.1 Liste des activités

| Activité           | Rôle                |
| ------------------ | ------------------- |
| MainActivity       | Menu principal      |
| DetailActivity     | Fiche détaillé d'une région     |
| CompareActivity     | Comparaison de deux régions |
| HistoryActivity | Historique de comparaison ? (dans base SQLite ?)   |

## 2.2 Navigation entre les activités

```Mermaid
flowchart TD
  main["MainActivity<br/>liste + filtres + tri"] -- "clic sur une région" --> detail["DetailActivity"]
  main -- "2 régions cochées + bouton Comparer" --> compare["CompareActivity"]
  main -- "Menu -> Historique" --> history["HistoryActivity"]
  detail -- "retour" --> main
  compare -- "retour" --> main
  history -- "Menu -> Page principale" --> main
```
---

# 3. Description de la soure de données

### Source : jeu de données JSON local

* Endpoint utilisé :

```
https://openlibrary.org/search.json?title=<MOTCLE>
```

---

## 3.1 Extrait du fichier

```json
{
  "source": "Pages publiques des fournisseurs",
  "dateDonnees": "2026-12-03",
  "regions": [
    {
      "id": "aws-eu-west-1",
      "fournisseur": "AWS",
      "nom": "Paris",
      "pays": "France",
      "zone": "eu-west",
      "latenceMs": 12,
      "nbZones": 3,
      "prixIndicatif": 8.50,
      "servicesCles": ["EC2", "S3", "RDS"],
      "coordonnees": { "lat": 48.86, "lon": 2.35 }
    },
  ]
}
```

---

## 3.2 Correspondance JSON → Application

| Champ JSON | Variable application | Type | Utilisation dans l’application |
| ------------------ | ------------------ | ------ | ------------------------------ |
| id        | id | String | Id de la réfion |
| fournisseur | fournisseur |  String | Filtre et affichage |
| nom | nom | String | Affichage liste et détails |
| pays      | pays | String | Filtre zone/pays |
| zone      | zone | String | Filtre et tri |
| latenceMs | latenceMs | Int | Filtre et tri |
| nbZone | nbZone | Int | Filtre et tri |
| prix | nbZone | Int | Filtre et tri |

---

## 3.3 Champs réellement conservés

Dans l’application nous ne gardons que :

* title
* author
* year
* isbn

> Le champ `key` sert uniquement pendant la recherche et n’est pas stocké.

---

# 4. Modèle de données local

### Table SQLite : BOOK

| Champ  | Type       | Source                 |
| ------ | ---------- | ---------------------- |
| id     | INTEGER PK | interne                |
| titre  | TEXT       | API.title              |
| auteur | TEXT       | API.author_name        |
| annee  | INTEGER    | API.first_publish_year |
| isbn   | TEXT       | API.isbn               |
| lu     | INTEGER    | utilisateur            |

---

# 5. Données échangées entre activités

## 5.1 Tableau récapitulatif

| De → Vers                            | Données transmises | Format              |
| ------------------------------------ | ------------------ | ------------------- |
| MainActivity → SearchActivity        | aucune             | -                   |
| SearchActivity → ResultActivity      | motClé             | String              |
| ResultActivity → BookDetailActivity  | objet Book         | Bundle Serializable |
| BookDetailActivity → LibraryActivity | id du livre ajouté | int                 |

---

## 5.2 Détail des Intents

### a) SearchActivity → ResultActivity

```java
Intent i = new Intent(this, ResultActivity.class);
i.putExtra("keyword", searchText);
startActivity(i);
```

**Données :**

| Clé     | Type   | Rôle              |
| ------- | ------ | ----------------- |
| keyword | String | Mot clé recherché |

---

### b) ResultActivity → BookDetailActivity

```java
Intent i = new Intent(this, BookDetailActivity.class);
i.putExtra("title", title);
i.putExtra("author", author);
i.putExtra("year", year);
i.putExtra("isbn", isbn);
```

| Clé    | Type   |
| ------ | ------ |
| title  | String |
| author | String |
| year   | int    |
| isbn   | String |

---

### c) BookDetailActivity → LibraryActivity

| Clé | Type | Usage        |
| --- | ---- | ------------ |
| id  | int  | Référence BD |

---

# 6. Description détaillée du traitement API

## 6.1 Étapes fonctionnelles

1. L’utilisateur saisit un mot clé
2. L’application vérifie la connexion réseau
3. Requête HTTP vers l’API
4. Réception JSON
5. Parsing
6. Transformation en objets `Book`
7. Affichage dans un RecyclerView

---

## 6.2 Parsing JSON – champs utilisés

Pseudo-code :

```
Pour chaque élément dans docs :
   titre  = json["title"]
   auteur = json["author_name"][0]
   annee   = json["first_publish_year"]
   isbn   = json["isbn"][0]
```

Ces 4 champs sont transformés en :

```
class Book {
   String titre
   String auteur
   int annee
   String isbn
}
```

---

# 7. Diagrammes

---

## 7.1 Diagramme de séquence – Recherche API

```
Utilisateur -> SearchActivity : saisie mot clé
SearchActivity -> NetworkManager : checkNetwork()
NetworkManager --> SearchActivity : OK

SearchActivity -> API OpenLibrary : requête HTTP
API OpenLibrary --> SearchActivity : JSON

SearchActivity -> JSONParser : parse()
JSONParser --> SearchActivity : List<Book>

SearchActivity -> ResultActivity : Intent + keyword
ResultActivity -> Adapter : afficher liste
```

---

## 7.2 Diagramme de séquence – Ajout d’un livre

```
Utilisateur -> ResultActivity : sélection livre
ResultActivity -> BookDetailActivity : Intent (title,author,year,isbn)

Utilisateur -> BookDetailActivity : bouton "Enregistrer"

BookDetailActivity -> DatabaseHelper : insertBook()
DatabaseHelper --> BookDetailActivity : id

BookDetailActivity -> LibraryActivity : Intent (id)
LibraryActivity -> DatabaseHelper : getAllBooks()
```

---

# 8. Diagramme de classes simplifié

```
+----------------+
|    Book        |
+----------------+
| titre : String |
| auteur: String |
| annee  : int   |
| isbn  : String |
+----------------+

+------------------+
| DatabaseHelper   |
+------------------+
| insertBook()     |
| getAllBooks()    |
| deleteBook()     |
+------------------+
```

---

# 9. Gestion des erreurs

| Situation        | Comportement           |
| ---------------- | ---------------------- |
| Pas de réseau    | Message Toast          |
| API indisponible | “Service indisponible” |
| Champ vide       | Blocage formulaire     |
| JSON invalide    | Message erreur         |

---

# 10. Planification des versions

| Version | Contenu               |
| ------- | --------------------- |
| 0.0.1   | Écrans de base        |
| 0.0.2   | Navigation            |
| 0.1.0   | Appels API            |
| 0.2.0   | Parsing JSON          |
| 0.3.0   | Base SQLite           |
| 1.0.0   | Application finalisée |

---
