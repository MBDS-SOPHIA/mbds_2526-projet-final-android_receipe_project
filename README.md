# Mini-projet — MealCompanion Social

> Vous avez le choix entre réalisé finaliser l'application MealCompanion realisé en TD ou proposer votre propre sujet (à valider ensemble). 

## Organisations 
- Groupe de 3 ou 4 étudiants (max)
- Personne ne travaille seul

> Une fois les groupes constitués, utiliser le TP le plus avancée comme base de codes pour le mini-projet.


## 1. Contexte

Pendant les TPs, vous avez construit **MealCompanion** : un client TheMealDB avec architecture moderne (Compose, Hilt, ViewModel, navigation type-safe, Room, multi-module).

Le mini-projet prend cette base et lui **ajoute une couche sociale** : authentification, favoris partagés, communauté autour des recettes, avis, et au moins une fonctionnalité différenciante de votre choix. L'app devient **votre app** — vous décidez du périmètre, de l'identité visuelle, et des arbitrages produit.

---

## 2. Objectifs pédagogiques

1. Intégrer un **backend serverless** (Firebase Auth + Firestore + Storage) dans une app Compose.
2. Concevoir et appliquer un **modèle de données social** (utilisateurs, recettes, avis, follows).
3. Gérer les **règles de sécurité** côté Firestore : qui peut lire, écrire, modifier quoi.
4. Aller au-delà du "ça marche" : penser **UX**, **mode hors-ligne**, **conflits**, **suppression de compte**.
5. **Présenter** un produit fini : démo (vidéo de l'équipe), code lisible, README complet.

---

## 3. Cahier des charges fonctionnel

### 3.1 Fonctionnalités obligatoires (le minimum vital)


**A — Authentification Firebase**

- Email/password **et** Google Sign-In (au moins l'un des deux est obligatoire, les deux ensemble c'est parfait et si vous en rajoutez d'autres c'est encore mieux).
- Écrans Login / Sign-up / Mot de passe oublié.
- État connecté persistant : l'utilisateur reste connecté après fermeture.
- Bouton Déconnexion accessible depuis un écran Profil.
- Gestion propre des erreurs (email déjà pris, mot de passe trop court, pas de réseau…).

**B — Profil utilisateur**

- Création automatique d'un document `users/{uid}` à la 1ʳᵉ connexion (nom, email, avatar par défaut, date d'inscription).
- Écran Profil modifiable : pseudo, bio, photo de profil (upload sur Firebase Storage).
- Affichage des stats : nombre de favoris, nombre d'avis postés.

**C — Recettes (depuis TheMealDB, conservé)**

- Tout ce que vous aviez : liste, détail, filtre par catégorie, recherche.
- Désormais, **chaque recette affiche ses avis et sa note moyenne** (voir D).

**D — Avis et notes**

- Sur l'écran détail d'une recette, un utilisateur authentifié peut **noter (1-5 étoiles)** et **commenter** la recette.
- Un utilisateur ne peut poster **qu'un seul avis par recette** (peut le modifier ou le supprimer).
- Affichage de la **note moyenne** + nombre d'avis dans la liste **et** sur le détail.
- Les avis affichent : auteur (pseudo + avatar), note, texte, date.
- Tri des avis : récents en premier, ou note décroissante (au choix de l'utilisateur).

**E — Favoris partagés (Firestore)**

- Le bouton ❤ devient personnel : il sauvegarde dans `users/{uid}/favorites`.
- L'écran Favoris affiche les favoris du compte connecté.
- Cohérence multi-device : se connecter sur un 2ᵉ appareil retrouve les favoris.
- Mode hors-ligne : Firestore offre une persistance automatique, à activer et tester.

**F — Communauté autour d'une recette**

- Sur le détail d'une recette, afficher la **liste des utilisateurs qui l'ont mise en favori** (limité aux 10 derniers, par exemple).
- Cliquer sur un utilisateur ouvre son profil public (pseudo, bio, ses favoris publics, ses avis).
- Choix produit à faire : un utilisateur peut **rendre ses favoris privés** ? À vous de trancher et de justifier.

**G — Suppression de compte (RGPD)**

- Bouton "Supprimer mon compte" dans Profil, avec confirmation.
- Action : supprime le `users/{uid}`, les `reviews` de l'utilisateur, ses `favorites`, son avatar dans Storage, et révoque l'auth Firebase.
- C'est une exigence légale, pas un bonus.

### 3.2 Fonctionnalités à choisir (≥ 6 parmi la liste)

Vous **devez** en implémenter au moins **six** pour viser une note correcte. Si vous les impmémentez toutes, je vous donne 20/20, promis :) 

1. **Recettes utilisateur** — un utilisateur peut publier ses propres recettes (titre, photo, ingrédients, étapes). Stockage : Firestore + Storage. Modération : son créateur peut supprimer, vous mettez en place un signalement basique.

2. **Système de follow** — suivre d'autres utilisateurs, voir un fil d'actualité (`feed`) avec leurs avis récents et recettes publiées.

3. **Notifications push (FCM)** — recevoir une notification quand quelqu'un commente votre recette, vous follow, ou aime une de vos publications. Topic-based ou token-based.

4. **Recherche avancée** — par ingrédient (TheMealDB le permet : `filter.php?i=Chicken_breast`), par temps de préparation (sur vos recettes maison), par note minimale.

5. **Liste de courses** — depuis une recette, ajouter ses ingrédients à une liste de courses agrégée (Firestore). Possibilité de cocher les ingrédients achetés.

6. **Planificateur de repas** — calendrier hebdomadaire où on glisse des recettes (drag & drop ou pickers).

7. **Recommandations** — page "Pour vous" calculée côté client (catégories préférées sur la base des favoris) ou côté serveur (Cloud Function).

8. **Mode hors-ligne complet** — l'app reste pleinement fonctionnelle sans connexion : lecture des recettes en cache (Room du TP5), favoris locaux qui se synchronisent au retour réseau, file d'avis en attente.

9. **Partage et deeplinks** — partager une recette ouvre un lien `https://mealcompanion.app/recipe/{id}` qui ouvre l'app (App Links vérifiés). Bonus : générer une vignette image (Cloud Function + Open Graph).

10. **Widget d'accueil** — un widget Glance affichant la "recette du jour" ou les 3 derniers favoris.

11. **Internationalisation** — au minimum FR + EN, avec `LocalContext.current.resources` propre. Bonus : un 3ᵉ langage RTL (arabe par exemple) pour tester les `start/end` paddings.

12. **Accessibilité** — `contentDescription` partout, navigation TalkBack testée, tailles de police adaptatives (font scale jusqu'à 200%), audit WCAG AA des contrastes. Document `docs/a11y.md` détaillant les choix.

13. **Analytics et qualité** — Firebase Analytics avec un plan de tracking documenté (10-15 événements), Crashlytics activé, performance monitoring (cold start, latence d'écran). Inclure une capture du dashboard.

14. **Tests automatisés** — coverage > 50 % sur `:data`, tests d'instrumentation Room (du TP5), tests UI sur 1 écran avec `compose-ui-test`. Workflow GitHub Actions qui lance les tests sur chaque PR.

15. **Dynamic color (Material You)** — l'app s'adapte au thème de l'utilisateur sur Android 12+, avec un fallback Material 3 propre.
    
16. Utiliser l'IA pour générer des résumés automatique des recettes 

> Toutes autres fonctionnalités jugées utiles pour rendre l'application plus attayante.

---

## 4. Cahier des charges technique

L'architecture du TP "Multi-module" est **conservée** et **étendue** :

```
:app           → UI, ViewModels, Navigation
:data          → Repositories qui orchestrent toutes les sources
:api           → TheMealDB (déjà fait)
:persistence   → Room + DataStore (déjà fait)
:firebase      → NOUVEAU : Auth, Firestore, Storage (à créer)
:shared        → Modèles métier, interfaces de repos
```

Le module `:firebase` cache les SDK Firebase exactement comme `:api` cachait Retrofit. Les ViewModels ne **doivent pas** voir `FirebaseAuth`, `FirebaseFirestore`, `DocumentSnapshot` — ils voient des `User`, `Review`, `NetworkResult<...>` venant de `:shared`.

**Contraintes Kotlin / Compose** :

- Compose stable, Material 3.
- Navigation **type-safe** (Compose Nav 2.8+).
- `StateFlow` + `collectAsStateWithLifecycle`. Pas de `LiveData`.
- ViewModel : injection de constructeur via Hilt, jamais de `Context` en propriété.
- Aucune exception réseau / Firestore qui fuit vers la couche UI — tout passe par `NetworkResult` (ou un équivalent renommé `Resource` / `DataResult` si vous préférez).

**Contraintes Firebase** :

- `firestore.rules` versionné dans le repo (pas juste cliqué dans la console).
- Tests de règles dans `firestore.rules.test.js` (émulateur Firestore) **fortement valorisé**.
- Pas de clés API en clair dans le repo : `google-services.json` peut être commité (c'est public côté Firebase) mais **rien d'autre**.
- Index Firestore documentés dans `firestore.indexes.json`.

**Contraintes Git** :

- Un seul repo, branches par feature, PRs revues par votre binôme (rendu obligatoire d'au moins **3 PRs revues mutuellement**).
- Gestions de tags : `s1-end`, `s2-end`, `s3-end`, `s4-final`.
- Gestion de CHANGELOG
- README à jour à chaque tag.

---

