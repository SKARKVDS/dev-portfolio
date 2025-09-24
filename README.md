# 🚀 Portfolio – Développement d'applications

Bienvenue sur mon portfolio GitHub !  
Vous trouverez ici un aperçu de mes projets (académiques et personnels) classés par thème.  


## 📚 Projets Académiques

# Pet-Connect  
*(Projet académique collaboratif avec deux autres étudiants)*  

Application web complète permettant aux utilisateurs de publier, rechercher et gérer des annonces liées à des services pour animaux, avec la possibilité d’échanger via une section blog intégrée.  

---

## 🎯 Objectifs

- Développer une plateforme intuitive dédiée à la gestion de services pour animaux  
- Offrir aux utilisateurs la possibilité d’interagir et d’échanger via un espace blog / messagerie interne  
- Garantir une interface fluide et un backend sécurisé  

---

## 🛠️ Stack technologique

### Frontend
- Vue.js  
- Vue Router  
- Nuxt.js  
- Axios (requêtes HTTP)  
- Bibliothèque UI pour les composants graphiques (par ex. Vuetify, BootstrapVue, etc.)  
- Interface responsive (adaptée aux mobiles et tablettes)  
#![lien git]: [https://github.com/SKARKVDS/Pet-Connect-Front-Deploy](https://github.com/SKARKVDS/Pet-Connect-Front-Deploy)

### Backend
- Node.js avec Express  
- Base de données (MongoDB ou SQL selon le cas)  
- ORM / bibliothèque de requêtes (Mongoose, Sequelize, etc.)  
- Authentification sécurisée avec JWT  
- Middleware de validation (Joi, express-validator, etc.)  
- Mesures de sécurité (CORS, rate limiting)  
#![lien git]: [https://github.com/SKARKVDS/Pet-Connect-Front-Deploy](https://github.com/SKARKVDS/Pet-Connect-Back-Deploy)

---


# Puroguramu
*(Projet académique collaboratif avec un autre étudiant)*  
#![lien git]: [https://github.com/SKARKVDS/puroguramu](https://github.com/SKARKVDS/puroguramu)

Plateforme éducative (ASP.NET Core/Razor Pages) : leçons + exercices liés, création côté professeur, suivi des progrès et tests automatisés.
Squelette d’application modulaire **.NET** prêt pour la prod : séparation Domain/Infrastructure/App, **tests**, **CI** et **Docker**.  

## 📦 Projets (solution .sln)

- `Puroguramu.App` — composition applicative / démarrage
- `Puroguramu.Domains` — logique métier, entités, règles, ports
- `Puroguramu.Infrastructures` — adaptateurs techniques (persistance, I/O, APIs, etc.)
- `Puroguramu_Tests` — tests unitaires/d’intégration

## 🎓 Fonctionnalités pédagogiques

### Étudiants
- Parcours de **leçons** (objectifs, prérequis, ressources)
- **Exercices** liés aux leçons, avec énoncé clair et, si besoin, code de départ
- Soumission de solutions avec **retours guidés** (messages d’aide, validations configurables)
- Vue **progression** : leçons consultées, exercices réussis, tentatives

### Professeurs
- **Création / édition** des leçons et exercices
- Paramétrage des **consignes**, **tags**, **difficulté**, **barème**, **seuils de réussite**
- Possibilité d’associer les exercices aux leçons et de gérer leur publication
- **Suivi** des étudiants (avancement, résultats)

## 🧩 Modèle de domaine (extrait)
- `Lesson` : id, titre, objectifs, contenu/rich text, prérequis
- `Exercise` : id, titre, énoncé, ressources, difficulté, tags, barème
- `Submission`/`Attempt` : id, étudiant, exercice, code/réponse, statut, feedback, score
- `Student` / `Teacher` : profils et rôles
- (Extensible) **LanguageConfig** : configuration du langage cible (*X*), règles de validation

## 🔧 Évaluation & feedback
- **Tests / validations** configurables (règles de correction, seuils)
- Messages d’aide et **feedback** contextualisé (succès/erreur)
- Prévu pour évoluer vers des **exécuteurs par langage** et une **sandbox** (ex. Docker)

## 🚀 Roadmap pédagogique
- Ajouter des **banques d’exercices** réutilisables par leçons / chapitres
- Tableau de bord **enseignant** (statistiques, tentatives, heatmaps de réussite)
- Support **multi-langage** (C#, Java, Python, …) avec exécution isolée
- **Import/Export** de leçons/exercices (JSON/ZIP) pour partager des parcours

---


# stas.monitor / stas.thermometer
*(Projet académique solo)*

# Stas.Thermometer (Java / Gradle)
#![lien git]: [https://github.com/SKARKVDS/stas.thermometer](https://github.com/SKARKVDS/stas.thermometer)
Génération et persistance de mesures de Températures/Humidités via une base de données hébergé à l'école.

## Architecture
- modules : app / domains / infrastructures / presentations / views
- génération par chaîne de méthodes "écouteuses" (pattern event/observer)
- persistance BD (configurer via .env / properties)

## Expose / Transport
- Flux temps réel via une observation d'une base de donnée.


# Stas.Monitor (C# / Avalonia)
#![lien git]: [https://github.com/SKARKVDS/stas.monitor](https://github.com/SKARKVDS/stas.monitor).
Application desktop consommant le flux du backend stocké en base de donnée pour afficher
les mesures de température/humidité en **temps réel** avec **alertes** (seuils haut/bas via des couleurs).

## Fonctionnalités
- Affichage temps réel (indicateurs)
- Historique des mesures
- Alertes visuelles (seuils configurables)

## Exemple
<img width="995" height="680" alt="image" src="https://github.com/user-attachments/assets/e38c62f6-43ad-4178-915f-61bd6af0fe52" />
<img width="988" height="682" alt="image" src="https://github.com/user-attachments/assets/35bb1376-3c28-445a-8241-f23cb804992c" />

