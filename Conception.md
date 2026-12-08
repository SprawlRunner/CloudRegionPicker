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
| prix | prix | double | Tri et comparaison |
| servicesCles | servicesCles | List<String> | Caractéristiques |
| coordonnees | coordonnees | double | Options de region |
| source | source | String | Affichage |
| date | date | String | Affichage | 

---

## 3.3 Champs réellement conservés

Dans l’application nous ne gardons que :

* id, fournisseur, nom, pays, zone, latenceMs, nbZones, prixIndicatif, servicesCles, source, dateDonnees

> Le champ `coordonnées` sert uniquement pendant la recherche et n’est pas stocké.

---

# 4. Modèle de données local

### Table SQLite : Region

| Champ  | Type       | Source                 |
| ------ | ---------- | ---------------------- |
| id | INTEGER PK | JSON.id |
| fournisseur  | TEXT | JSON.fournisseur |
| nom | TEXT | JSON.nom |
| pays | TEXT | JSON.pays |
| zone | TEXT | JSON.zone |
| latence_ms | INTEGER | JSON.latenceMs |
| nb_zone | INTEGER | JSON.nbZone |
| prix | REAL | JSON.prix |
| services | TEXT | JSON.servicesCles |
| date | TEXT | JSON.date |

### Table SQLite : Comparaison
| id | INTEGER PK | interne |
| region_a | TEXT | choix utilisateur |
| region_b | TEXT | choix utilisateur |
| date_comparaison | TEXT | date systeme du choix |

---

# 5. Données échangées entre activités

## 5.1 Tableau récapitulatif

| De → Vers                            | Données transmises | Format              |
| ------------------------------------ | ------------------ | ------------------- |
| MainActivity → DetailActivity | regionId | String |
| MainActivity → CompareActivity | regionA, regionB | String |
| MainActivity → HistoryActivity  | aucune | ------ |

---

## 5.2 Détail des Intents

### a) MainActivity → DetailtActivity

```java
Intent versDetail = new Intent(this, DetailActivity.class);
versDetail.putExtra("regionId", region.getId());
startActivity(versDetail);
```

**Données :**

| Clé     | Type   | Rôle              |
| ------- | ------ | ----------------- |
| regionId | String | Id de la région choisi |

---

### b) MainActivity → CompareActivity

```java
Intent versComparaison = new Intent(this, CompareActivity.class);
versComparaison.putExtra("regionA", regionA.getId());
versComparaison.putExtra("regionB", regionB.getId());
startActivity(versComparaison);
```

| Clé    | Type   | Rôle |
| ------ | ------ | ------- |
| regionA  | String | Première région comparée |
| regionB | String | Deuxième région comparée |


---

### c) MainActivity → HistoryActivity

| Clé | Type | Usage        |
| --- | ---- | ------------ |
| aucune  | ------  | ------ |

---

# 6. Description détaillée du traitement API

## 6.1 Étapes fonctionnelles

1. Au lancement l'application lit le fichier JSON
2. Transforme les données et rempli la base de donnée SQL
3. Le mainActivity lit les régions et affiche les choix
4. L'utilisateur filtre et choisi deux régions
5. Appui sur le bouton de comparaison
6. Affichage côte à côte des deux régions
7. Vérification réseau et chargement source publique en option

---

## 6.2 Parsing JSON – champs utilisés

Pseudo-code :

```
Pour chaque élément dans docs :
   id  = json["id"]
   nom = json["nom"]
   fournisseur = json["fournisseur"]
   pays   = json["pays"]
```

Ces 4 champs sont transformés en :

```
class Book {
   String id
   String nom
   String fournisseur
   String pays
}
```

---

# 7. Diagrammes

---

## 7.1 Diagramme de séquence

```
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
| JSON absent ou illisible    | Message Erreur          |
| Champs absent dans le JSON | “Service indisponible” |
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
