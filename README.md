# PFE-Project

Plateforme complète d'orchestration et d'automatisation de tests pour l’Union Internationale de Banques (UIB).

---

## Table des matières

1. [Aperçu](#aperçu)
2. [Modules](#modules)

   * [Front-end (pfe-CodeCycle-ui)](#front-end-pfe-codecycle-ui)
   * [Back-end (pfe-CodeCycle-api)](#back-end-pfe-codecycle-api)
   * [Suite de tests (pfe-CodeCycle-e2e)](#suite-de-tests-pfe-codecycle-e2e)
3. [Technologies utilisées](#technologies-utilisées)

---

## Aperçu

Ce projet PFE-Project offre une solution complète pour :

* Lancement et suivi d’exécutions de tests automatisés via une interface web.
* Exposition d’une API REST pour la gestion des utilisateurs, rôles et missions.
* Exécution et reporting de tests unitaires et fonctionnels (BDD).

---

## Modules

### Front-end (pfe-CodeCycle-ui)

Application Angular pour la gestion des campagnes de tests :

* Sélection de projets et scénarios Cucumber.
* Configuration et exécution de tests.
* Gestion des utilisateurs et missions.
* Visualisation des rapports en temps réel.
* Interface responsive basée sur Angular Material & Bootstrap.

### Back-end (pfe-CodeCycle-api)

API Spring Boot RESTful pour le pilotage de la plateforme :

* Inscription et authentification JWT.
* Contrôle d’accès par rôles (ADMIN, USER).
* CRUD pour utilisateurs, rôles et missions.
* Assignation de rôles et de missions.
* Recherche d’utilisateurs par rôle, nom ou mission.
* Support CORS pour intégration Front-end.

### Suite de tests (pfe-CodeCycle-e2e)

Projet Maven de tests automatisés :

* Tests unitaires JUnit.
* Scénarios BDD avec Cucumber.
* Modèle Page Object pour la maintenabilité.
* Génération de rapports HTML détaillés.

---

## Technologies utilisées

* **Front-end** : Angular 19, TypeScript, Angular Material, Bootstrap
* **Back-end** : Java 17+, Spring Boot, Spring Security (JWT), JPA/Hibernate, Maven
* **Tests** : Java 11+, Maven, Selenium WebDriver, Cucumber, JUnit 5, ChromeDriver
* **Base de données** : MySQL (configurable)
* **CI/CD** : GitHub Actions ou Jenkins

