# EXEMPLE DE GUIDE UTILISATEUR

> Niveau de rendu attendu en fin de projet

---

## Guide utilisateur

### Application BookTracker

---

### 1. Présentation générale

BookTracker est une application Android permettant de gérer facilement une bibliothèque personnelle de livres.

Elle fonctionne hors ligne mais propose une recherche en ligne lorsque l’appareil est connecté à Internet.

---

## 2. Écran principal

Au lancement de l’application, l’écran principal propose 3 boutons :

* **Ajouter un livre**
* **Rechercher un livre**
* **Voir ma bibliothèque**

![Home](./img/home.png)

---

## 3. Ajouter un livre manuellement

1. Cliquer sur **“Ajouter un livre”**
2. Remplir les champs :

   * Titre
   * Auteur
   * Année
3. Valider avec le bouton **Enregistrer**

Un message confirme l’ajout.


![Home](./img/add_book.png)

---

## 4. Consulter la bibliothèque

L’écran “Ma bibliothèque” affiche :

* la liste de tous les livres
* leur statut (lu / non lu)

Fonctionnalités :

* clic sur un livre → ouvre le détail
* bouton supprimer
* bouton “marquer comme lu”

![Books](./img/books.png)

---

## 5. Détail d’un livre

Depuis la liste, un clic permet d’ouvrir :

* titre
* auteur
* description
* statut de lecture

Actions possibles :

* modifier le statut
* supprimer le livre

---

## 6. Recherche en ligne

1. Aller dans **Rechercher un livre**
2. Saisir un mot clé
3. L’application vérifie la connexion réseau
4. Les résultats s’affichent dans une liste
5. Un livre peut être importé dans la base locale

![Search](./img/search_book.png)

---

## 7. Messages d’erreur possibles

| Message            | Signification          |
| ------------------ | ---------------------- |
| “Pas de connexion” | Internet indisponible  |
| “Champ vide”       | Formulaire incomplet   |
| “Aucun résultat”   | Recherche infructueuse |

---

## 8. Limitations connues

* Pas de synchronisation entre appareils
* Pas de gestion de comptes utilisateurs
* Recherche dépendante de l’API OpenLibrary

---

## 9. Améliorations futures

* Ajout de catégories
* Export PDF
* Partage entre utilisateurs
