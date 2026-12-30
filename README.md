DreamBooks - Application Web de Gestion et Présentation de Livres

1. Informations générales

- Nom et prénom de l'étudiant : Marrar Khadija
- Intitulé du projet : DreamBooks – Site web de présentation et de gestion de livres.

2. Description du projet

DreamBooks est une application web développée avec le framework Laravel. Elle permet de présenter des livres, des auteurs et différentes catégories de livres à travers une interface web.

L'application dispose également d'un espace d'administration permettant de gérer les informations relatives aux livres, aux auteurs, aux catégories, aux médias et aux membres de l'équipe.

3. Objectifs du projet

Les principaux objectifs sont :

- Développer une plateforme web dédiée aux livres.
- Présenter les livres et leurs auteurs.
- Organiser les livres par catégories.
- Faciliter la gestion du contenu grâce à une interface d'administration.
- Permettre aux visiteurs de contacter l'administration.
- Mettre en pratique le développement web avec Laravel.

4. Technologies utilisées

Les technologies utilisées dans ce projet sont :

- Backend : PHP 8 et Laravel 9.
- Frontend : HTML, CSS et JavaScript.
- Framework CSS : Tailwind CSS.
- JavaScript : Alpine.js.
- Base de données : MySQL.
- Gestion des dépendances PHP : Composer.
- Gestion des dépendances JavaScript : NPM.
- Outil de compilation : Vite.

5. Fonctionnalités réalisées

5.1. Partie Frontend (Visiteur)

- Affichage de la page d'accueil.
- Présentation des livres.
- Affichage des catégories.
- Consultation des détails d'un livre.
- Présentation des auteurs.
- Consultation des détails d'un auteur.
- Affichage de la galerie.
- Présentation de la page À propos.
- Formulaire de contact avec envoi d'e-mail.

5.2. Partie Backend (Administration)

- Gestion des auteurs : ajout, modification et suppression.
- Gestion des catégories : ajout, modification et suppression.
- Gestion des livres : ajout, modification et suppression.
- Gestion des médias.
- Gestion des membres de l'équipe.
- Activation et désactivation des éléments.
- Gestion du profil administrateur.
- Modification du mot de passe.
- Authentification des utilisateurs.

6. Fonctionnalités restantes

Les fonctionnalités suivantes sont à vérifier et à compléter selon l'état final du projet :

- Amélioration des tests et de la validation des formulaires.
- Renforcement de la sécurité de l'espace d'administration.
- Optimisation de l'affichage sur les appareils mobiles.
- Amélioration de la documentation technique.
- Préparation du déploiement en production.

7. Prérequis

Pour installer et exécuter le projet, il faut disposer de :

- PHP version 8.0.2 ou supérieure.
- Composer.
- MySQL.
- Node.js et NPM.
- Un serveur local comme XAMPP ou Laragon.
- Git.

8. Installation et configuration

Étape 1 : Cloner le projet

git clone 

Étape 2 : Accéder au dossier

cd dreambooks-laravel

Étape 3 : Installer les dépendances PHP

composer install

Étape 4 : Installer les dépendances JavaScript

npm install

Étape 5 : Configurer le fichier d'environnement

Créer le fichier ".env" :

cp .env.example .env

Générer la clé de l'application :

php artisan key:generate

Créer une base de données nommée "dreambooks" dans phpMyAdmin.

9. Importation de la base de données

Le projet utilise les migrations Laravel pour créer la structure de la base de données.

Après avoir créé la base de données et configuré le fichier ".env", exécuter :

php artisan migrate

Pour exécuter également les données initiales, si des Seeders sont disponibles :

php artisan db:seed

10. Lancement du projet

Pour compiler les ressources frontend :

npm run dev

Dans un autre terminal, démarrer le serveur Laravel :

php artisan serve

Accéder ensuite à l'application depuis le navigateur :

http://127.0.0.1:8000
