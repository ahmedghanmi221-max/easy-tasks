# Mini-projet : authentification + mes tâches (TP1, TP2, TP3)

## Installation
    ionic start mini-projet blank --type=angular     (choisir Standalone)
    cd mini-projet
    npm install @ionic/storage-angular               (si erreur : --legacy-peer-deps)
    ionic g page login
    ionic g page signup
    ionic g page welcome
    ionic g page about
    ionic g service services/user
    ionic g guard guards/auth                        (CanActivate)

Copiez ensuite le dossier src/ de ce zip dans le projet (remplacer les fichiers).
Recopiez du TP2 : login.page.html, signup.page.html et les .scss de home, login, signup.
Puis : ionic serve

## Contenu
- TP2 : navigation, goToLogin(), page About, alerte si mots de passe différents
- TP3 : Ionic Storage, login, guard, session gardée après F5, suppression, hachage SHA-256
- Ajout : liste de tâches personnelle pour chaque utilisateur

## Questions
routerLink se déclare dans le template : adapté à un simple lien.
router.navigate() s'appelle dans le code : adapté quand il faut d'abord exécuter une
logique (vérifier un mot de passe, par exemple).

Après une connexion, on va vers /welcome (TP3) au lieu de /home (exercice 4 du TP2).

IndexedDB : dans main.ts, remplacer Drivers.LocalStorage par Drivers.IndexedDB.
Les données apparaissent alors dans DevTools > Application > IndexedDB, et non plus
dans Local storage (les anciens comptes ne sont pas transférés).
"# easy-tasks" 
