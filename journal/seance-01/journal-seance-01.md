# Journal de la séance 1 : HTML, CSS et Bootstrap

|                          |                                                                                                                       |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| **Numéro ETU**           | 3227                                                                                                                  |
| **Nom et prénom**        | Robinson Solomampionona Randy                                                                                         |
| **Date**                 | 21 Décembre 2026                                                                                                      |
| **Durée réelle**         | 4h30                                                                                                                  |
| **Dépôt public**         | [GitHub - Randy3227-cmd/harmonisation-competence · GitHub](https://github.com/Randy3227-cmd/harmonisation-competence) |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md`                                                                              |
| **Dernier commit**       | 21 déc 16:30 - Seance 01                                                                                              |

---

## 1. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence                        | 1   | 2   | 3   | 4   |
| --------------------------------- | --- | --- | --- | --- |
| Structure d'une page HTML         | ☐   | ☐   | ☒   | ☐   |
| Formulaire HTML                   | ☐   | ☐   | ☒   | ☐   |
| CSS (sélecteurs, boîte, priorité) | ☐   | ☒   | ☐   | ☐   |
| Grille Bootstrap                  | ☒   | ☐   | ☐   | ☐   |
| Tests responsive                  | ☐   | ☒   | ☐   | ☐   |

---

## 2. Journal des étapes

Une ligne par étape, remplie pendant le travail.

| Heure | Partie | Actions réalisées              | Difficulté rencontrée                                                            | Solution trouvée                            |
| ----- | ------ | ------------------------------ | -------------------------------------------------------------------------------- | ------------------------------------------- |
| 11:05 | 1      | remplissage des trous          | validator.w3.org n'est pas disponible                                            | utilisation de validator.unl.edu            |
| 11:26 | 2      | remplissage des trous          | aucune                                                                           | -                                           |
| 11:40 | 3      | habiller avec bootstrap        | oubli du notion bootstrap                                                        | réapprentissage                             |
| 14:00 | 4      | responsivité                   | aucune                                                                           | -                                           |
| 14:50 | 5      | from scratch de la page detail | détail sans bordure                                                              | utilisation de card pour ajouter la bordure |
| 15:14 | 6      | thème claire <-> theme sombre  | quand je suis en mode sombre et que je change de page, ça devient un thème clair | utilisation de localstorage                 |

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse : Meta viewport permet de faciliter la création d'une site responsive
>
> Il faut séparer thead et tbody pour organiser la table, thead pour l'en tete et tbody pour le corps du tableau

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse : id pour identification d'un élément html, name pour nommer un champ dans un formulaire. name servira à PHP

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse : la navigation se replie à 992px, la classe est navbar-expand-lg

---

## 3. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

### Échange n° 1

- **Partie / niveau** : 1/1
- **Essai seul avant le prompt** (durée, résultat) :
- **Prompt envoyé** : à quoi sert meta viewport?
- **Réponse retenue** (résumé) : La balise `meta viewport` permet au navigateur d'adapter la zone d'affichage d'une page web à la largeur de l'écran de l'appareil, afin de faciliter la création d'un site responsive.
- **Réponse rejetée ou modifiée**, avec la raison :
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) :
- **Apprentissage** (une phrase, avec vos mots) : meta viewport permet de faciliter la création d'une site responsive

### Échange n° 2

- **Partie / niveau** : 2/1

- **Essai seul avant le prompt** :

- **Prompt envoyé** : quelle est la difference entre id et name?

- **Réponse retenue** : L'attribut id permet d'identifier de manière unique un élément HTML dans une page.

  L'attribut name permet principalement de donner un nom à un champ de formulaire afin que sa valeur puisse être identifiée et envoyée au serveur lors de la soumission du formulaire.

- **Réponse rejetée ou modifiée** :

- **Vérification effectuée** :

- **Apprentissage** : la différence entre id et name : id pour identification d'un élément html, name pour nommer un champ dans un formulaire

### Échange n° 3

- **Partie / niveau** : 3/2

- **Essai seul avant le prompt** :

- **Prompt envoyé** : comment faire un Barre responsive  avec boutton repli sur bootstrap

- **Réponse retenue** : utilisation du composant Navbar

- **Réponse rejetée ou modifiée** :

- **Vérification effectuée** :

- **Apprentissage** : utilisation de navbar pour le menu, navbar toggler pour le menu hamburger, collapse navbar-collapse pour afficher ou masquer le menu

  data-bs-toggle="collapse" data-bs-target="#menu" : pour indiquer que on peut afficher ou masquer l'élement qui a l'id "menu"

### Échange n°4

- **Partie / niveau** : 3/2

- **Essai seul avant le prompt** : 

- **Prompt envoyé** : comment centré le contenu dans un conteneur ,  marges verticales cohérentes

- **Réponse retenue** : tu peux utiliser les classes utilitaires pour **centrer le contenu dans un conteneur et gérer les marges verticales de manière cohérente**, sans écrire beaucoup de CSS.

- **Réponse rejetée ou modifiée** :

- **Vérification effectuée** :

- **Apprentissage** : container text-center pour centrer un texte

  d-flex justify-content-center pour centrer un element

###  Échange n°5

- **Partie / niveau** : 3/2

- **Essai seul avant le prompt** : 

- **Prompt envoyé** : dans un tableau comment faire des Lignes rayées, survol, état affiché en pastille de couleur (vert, orange, rouge)

- **Réponse retenue** :  Avec Bootstrap 5, tu peux obtenir tout cela très facilement grâce aux classes `table-striped`, `table-hover` et `badge`.

- **Réponse rejetée ou modifiée** :

- **Vérification effectuée** :

- **Apprentissage** : table table-striped pour les lignes rayées, table-hover pour le survol, utilisation du composant badge pour les couleurs ( ex : badge text-bg-danger pour la badge couleur rouge)

### Échange n°6

- **Partie / niveau** : 3/2

- **Essai seul avant le prompt** : 

- **Prompt envoyé** : comment faire pour qu'un boutton soit petit avec contour en bleu

- **Réponse retenue** :  Avec Bootstrap 5, utilise `btn-outline-primary` et `btn-sm`.

- **Réponse rejetée ou modifiée** :

- **Vérification effectuée** :

- **Apprentissage** : `btn-outline-primary`: pour un boutton avec countour en bleu, btn-sm pour que ça soit petit.

###  Échange n°7

- **Partie / niveau** : 3/2

- **Essai seul avant le prompt** : 

- **Prompt envoyé** : comment faire pour que les champs soient en plein largeur et les deux date cote à cotes dès la largeur md

  voici le formulaire

  <form action="#" method="post">

  ```html
   <form>
           <label for="emprunteur">Nom de l'emprunteur</label>
          <input class="width: 100%" type="text" id="emprunteur" name="emprunteur" required>
          <br>
          <label for="email">E-mail</label>
          <input type="email" id="email" name="email" required>
          <br>
          <label for="equipement">Équipement</label>
          <select id="equipement" name="equipement">
              <option value="VP-001">Vidéoprojecteur</option>
              <option value="TV-001">Télevision</option>
              <option value="OND-001">Onduleur</option>
          </select>
          <br>
          <label for="date_sortie">Date de sortie</label>
          <input type="date" id="date_sortie" name="date_sortie" required>
          <br>
          <label for="date_retour">Retour prévu</label>
          <input type="date" id="date_retour" name="date_retour" required>
          <br>
          <label for="remarques">Remarques</label>
          <textarea id="remarques" name="remarques" rows="3"></textarea>
          <br>
          <button type="submit">Enregistrer le prêt</button>
      </form>
  ```

- **Réponse retenue** :  , tu peux utiliser le système de grille (`row` et `col-md-6`) pour obtenir exactement ce résultat

- **Réponse rejetée ou modifiée** :

- **Vérification effectuée** :

- **Apprentissage** : `

  | Classe Bootstrap | Rôle                                                       |
  | ---------------- | ---------------------------------------------------------- |
  | `form-control`   | Donne au champ une largeur de 100 % et un style Bootstrap. |
  | `form-select`    | Applique le style Bootstrap à une liste déroulante.        |
  | `row`            | Crée une ligne pour organiser les colonnes.                |
  | `col-md-6`       | Occupe 6 colonnes sur 12 à partir de `md`, soit 50 %.      |
  | `mb-3`           | Ajoute une marge inférieure.                               |
  | `form-label`     | Applique le style Bootstrap au label.                      |

###  Échange n°8

- **Partie / niveau** : 3/2

- **Essai seul avant le prompt** : 

- **Prompt envoyé** : comment faire pour  que le footer soit un Texte discret, centré, séparé du contenu

- **Réponse retenue** :  Pour obtenir un footer avec un **texte discret, centré et séparé du contenu**, tu peux utiliser les classes Bootstrap suivantes :

  ```html
  <footer class="text-center text-muted border-top mt-5 py-3">
      <small>&copy; 2026 ITUniversity - Tous droits réservés.</small>
  </footer>
  ```

- **Réponse rejetée ou modifiée** :

- **Vérification effectuée** :

- **Apprentissage** : `

| Classe        | Rôle                                                             |
| ------------- | ---------------------------------------------------------------- |
| `text-center` | Centre le texte horizontalement.                                 |
| `text-muted`  | Rend le texte discret (gris).                                    |
| `border-top`  | Ajoute une bordure supérieure pour séparer le footer du contenu. |
| `mt-5`        | Ajoute une marge supérieure de 48 px.                            |
| `py-3`        | Ajoute un espace intérieur vertical de 16 px en haut et en bas.  |
| `small`       | Réduit légèrement la taille du texte.                            |

###  Échange n°9

- **Partie / niveau** : 3/2

- **Essai seul avant le prompt** : 

- **Prompt envoyé** : comment faire pour qu'il y a un bordure qui renferme le detail de l'element avec le boutton emprunter?

  <!DOCTYPE html>

  <html lang="en">

  <body>
      <header>
          <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
              <div class="container">

  ```html
   <main>
  
          <h2 class="text-center mb-3">Navigation</h2>
          <a href="liste.html" class="text-muted">← Retour à la liste</a>
          <div>
              <div class="d-flex justify-content-center">
                  <div class="row">
                      <div class="col-md-4 mb-3">
                          <p>VP-001</p>
                      </div>
  
                      <div class="col-md-4 mb-3">
                          <p>Vidéoprojecteur</p>
                      </div>
  
                      <div class="col-md-4 mb-3">
                          <p class="badge text-bg-success">Disponible</p>
                      </div>
  
                      <div class="col-md-4 mb-3">
                          <p>Salle B-12</p>
                      </div>
  
                      <div class="col-md-4 mb-3">
                          <p>acheté en 2023</p>
                      </div>
  
                  </div>
              </div>
              <div class="d-flex justify-content-center">
                  <a href="formulaire.html" class="btn btn-outline-primary">Emprunter</a>
              </div>
          </div>
          <div>
              <h3 class="text-center mb-3">Historique des prets</h3>
              <div class="d-flex justify-content-center">
                  <ul class="row">
                      <li class="col-md-6 mb-3">Rakoto · 12/11 → 14/11</li>
                      <li class="col-md-6 mb-3">Rasoa · 03/11 → 05/11 </li>
                  </ul>
              </div>
          </div>
  
      </main>
  
  ```

  </body>

  </html>

- **Réponse retenue** :  Tu peux utiliser le composant card

- **Réponse rejetée ou modifiée** :

- **Vérification effectuée** :

- **Apprentissage** : utilisation du composant card pour créer une cadre avec bordure

###   Échange n°10

- **Partie / niveau** : 3/2

- **Essai seul avant le prompt** : 

- **Prompt envoyé** : dans un tableau comment faire des Lignes rayées, survol, état affiché en pastille de couleur (vert, orange, rouge)

- **Réponse retenue** :  Avec Bootstrap 5, tu peux obtenir tout cela très facilement grâce aux classes `table-striped`, `table-hover` et `badge`.

- **Réponse rejetée ou modifiée** :

- **Vérification effectuée** :

- **Apprentissage** : table table-striped pour les lignes rayées, table-hover pour le survol, utilisation du composant badge pour les couleurs ( ex : badge text-bg-danger pour la badge couleur rouge)

## 4. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l'éviter |
| ------------------- | ------------- |:----------:| ---------------- |
|                     |               |            |                  |

---

## 5. Défi de niveau 3 (si réalisé)

1. **Défi choisi** (A, B, C ou D) : A

2. **Démarche suivie** : modification de la balise html en ajoutant data-bs-theme="dark"

   rajout d'un boutton pour changer le thème, et ajouter du javascript pour l'évènement de changement de thème

   <script>
   
   const btn = document.getElementById("themeToggle");
   
     
   
   btn.addEventListener("click", function () {
   
   const html = document.documentElement;
   
   const theme = html.getAttribute("data-bs-theme");
   
     
   
   html.setAttribute("data-bs-theme", theme === "light" ? "dark" : "light");
   
     
   
   btn.textContent = theme === "light" ? "☀️ Mode clair" : "🌙 Mode sombre";
   
   });
   
   </script>

3. **Résultat** (captures dans `journal/seance-01/captures/`) :

4. **Limites constatées** : quand je suis en mode sombre et que je change de page, ça devient un thème clair

Pour le défi C (Tailwind), complétez la comparaison :

| Critère                                   | Bootstrap | Tailwind |
| ----------------------------------------- | --------- | -------- |
| Nombre de classes sur la page liste       |           |          |
| Lisibilité du HTML                        |           |          |
| Rapidité pour obtenir un premier résultat |           |          |
| Liberté de personnalisation               |           |          |

---

## 6. Auto-évaluation finale (sans IA, de mémoire)

**1. Quatre balises sémantiques de structure et leur rôle**

> header : défini l'en tete d'une page
>
> nav : défini le menu 
>
> footer : défini le pied du page
>
> h2 : sous titre du page

**2. Pourquoi associer `label` et champ avec `for` et `id` ?**

> faciliter l'utilisation du formulaire

**3. Effet de `col-md-6` à 500 px, puis à 900 px**

> 

**4. Différence entre `container` et `container-fluid`**

> 

**5. Priorité entre `style.css` et Bootstrap pour une même propriété**

> 

**6. Intérêt et coût d'un framework CSS**

> utilisation d'un css existant sans créer un nouveau afin de réduire le temps de developpement
>
> code structuré et conventionnel

---

## 7. Bilan

- **Une notion maintenant claire** : Bootstrap
- **Une notion encore floue** : col-md-6 / col-md-4 , ....
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) : 
- **Part du travail assistée par l'IA** (estimation en %) : 70%
- **Question à poser en début de séance 2** :  Effet de `col-md-6` à 500 px, puis à 900 px

### Niveau perçu après la séance

| Compétence                        | 1   | 2   | 3   | 4   |
| --------------------------------- | --- | --- | --- | --- |
| Structure d'une page HTML         | ☐   | ☐   | ☐   | ☒   |
| Formulaire HTML                   | ☐   | ☐   | ☐   | ☒   |
| CSS (sélecteurs, boîte, priorité) | ☐   | ☐   | ☒   | ☐   |
| Grille Bootstrap                  | ☐   | ☐   | ☒   | ☐   |
| Tests responsive                  | ☐   | ☐   | ☐   | ☒   |

---

## 8. Liste de contrôle avant rendu

- [x] Pages validées sans erreur
- [x] Numéro ETU renseigné en tête de journal
- [x] Journal placé dans `journal/seance-01/` du dépôt public
- [x] Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`
- [x] Sources placées dans `seance-01/`, commits poussés
- [x] Tag `seance-01` créé et poussé
