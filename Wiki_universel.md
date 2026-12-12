# Serre connectée

---

## 0) Info de base et liens

### Membres du groupe

- **AERTS Justin** || [Caribouspatial](https://github.com/Caribouspatial)
- **KINET Rayan** || [RayanKLEBOSS](https://github.com/RayanKLEBOSS)
- **SAUVENIÈRE Eliott** || [Eliott-web](https://github.com/Eliott-web)
- **STEVANT William** || [Wiwi-Stevant](https://github.com/Wiwi-Stevant)
- **LAMAND Gaylor** || [Zarkrun](https://github.com/Zarkrun)

### Liens utiles

**B.** lien vers le résumé des activités  
**C.** lien vers l'application  
**D.** lien vers le gestionnaire de sources  
**E.** lien vers le gestionnaire de tâches  
**F.** lien vers le gestionnaire de temps  

---

## 1) Client
Marc Migon

### A. Description du client
Administrateur des serres de l'UCL

### B. Description des utilisateurs cibles
Les personnes n'aillant pas de jardin ou d'espace pour une serre et ou qu'il n'on pas le temps de s'occuper de leurs plantations.

### C. Réunions avec le client
#### Réunion du mercredi 21/10. 
il nous a renseigné sur ce qui existe deja dans le milieu (aria pour le millieux scientifique)
il nous a aussi parler des problematique qu'il rencontrais : 
- un ordinateur dois constament etre allumé pour heberger le système.
- le système utilisé est très peux User friendly

Après lui avoir montrer la maquette de notre site web, il en était tres contant mais nous a donné quelques conseils pour la suite de notre projet.

il nous a aussi signalé que les 2 paramètre les plus essentielles était la température et l'humidité.  
- entre 20 - 25°C
- période d'arrosage suivis de periode de sécheresse (il faut être régulier)
- on peux utiliser une méthode d'arrosage vers le bas (système de marré), on remplis un bac d'eau dans le quel se trouve les plante et puis on vide la bac.

Cependant, la luminosité peut être retravaillé dans notre projet car : 
- l'unité utilisée sur la maquette n'est pas la bonne (Lux ->  µmole/m²)
- on allume la lumiere pendant la journé et on la coupe la nuit
- une simple led peux ne pas suffire 
  - besoin d'un diffuseur de lumiere
  - lumière RGB + UV + rouge lointain (voir materiel VGLED)

il nous conseille aussi d'ajouter un système de ventilation qui asspirerais l'air frais de dehors plutot que de soufler l'air chaud a l'extérieur. la ventilation et les fenêtres doivent être allumé ou ouverte la nuit.

il nous dit aussi que l'humidité du sol n'est absolument pas quelque chose d'essentiel.

---

## 2) Projet

### A.1 Description du projet

Création d'une serre miniature connectée pouvant monitorer la température et l'humidité, et gérer l'arrosage et l'aération.

### A.2 Maquettes ou schémas en support
<img width="3821" height="782" alt="image" src="https://github.com/user-attachments/assets/4c34fdb2-2b96-4a06-84c4-35dbfbc9b6fc" />

### B. Objectifs / valeur ajoutée

1) Possibilité de gérer à distance la serre et de visualiser nos consommations et évolution des plantes

### C. Contraintes  
Réussir a réalisé toutes nos taches dans une serre miniature.

---

## 3) Backlog

Dans le [Github Project](https://github.com/users/Eliott-web/projects/8)

### A. Types d'utilisateurs
Les personnes voulant cultiver leurs propre légume chez eux mais qui manque de place et de temps pour s'en occuper.

### B. Epic
1. température
2. humidité
3. eau
4. fenêtre
5. luminosité
6. automatisation 
7. alerte
8. pompe
9. dashboard
10. appareil afficheur

### C. User Stories
- Affichage Température
- Affichage humidité  du sol
- Affichage humidité  de l'air
- Consomation d'eau
- Gérer l'ouverture des fenêtres
- Gérer la fermeture des fenêtres
- Afficher l'état de la fenêtre
- Mesurer la luminosité
- Récupération de l'heure
- Alarme sonore en cas d'anomalie
- Allumer la pompe
- Éteindre la pompe
- Bouton manuelle pompe
- Option de rafraichissement
- Affichage l’état des plantes
- Affichage schéma Dashboard
- Allumer/Éteindre l'écran

## 4) 🔗 Intégration
Notre projet regroupe de nombreuses matières vues en cours comme : 
- L'électronique pour tout ce ce qui est capteur et récupération de données,
- Dev pour tout ce qui est de l'affichage, et instructions à passer au hardware
- Gestion de données pour le stockage des données
- Sécurité pour la protection de notre système

---

## 5) 🔄 Sprints
### Sprint 1 : 
durant ce sprint 1, nous nous sommes consentré sur la recherche d'idée de projet. nous sommes passée par plusieurs idées : 
- Un robot qui permet de cartographier les pieces d'une maison et d'y mesurer differentes métrique (temperature et humidité)
- un appareil qui permet d'afficher des dashboard et de les personnalisé
- un robot qui permet de jouer au Black Jack

### Sprint 2 : 
nous nous sommes fixé sur l'idée d'une serre connecté. une fois le theme choisis, nous avons commencer a rédigé les Epic et US.

#### EPIC / US : 
<img width="1604" height="1000" alt="image" src="https://github.com/user-attachments/assets/4901587b-8b43-4f9f-be67-9a7a03e5469d" />  

#### Planing Poker : 
une fois les US et TT bien définit, nous nous sommes lancé dans le Planing Poker et avons défini les US et TT a faire en priorité.  
<img width="1920" height="800" alt="image" src="https://github.com/user-attachments/assets/8628b387-a34d-41c8-8b76-601b8789ac64" /> 

Malheureusement, nous n'avons pas eu le temps de finir, donc nous avons reporter nos Objectif pour le Sprint 3.

# A COMPLETER
### Sprint 3 : 
- moteur pour fenetre
- pompe
- config MQTT sur raspberry
- construction de la serre
- réu client
- temperature et humidité  
mettre ce qui a été et pas été

### Sprint 4 : 
- affichage de l'état des fenetre
- automatisation de la fenetre  
mettre ce qui a été et pas été

### Sprint 5 : 
- automatisation pompe
- lumiere 
- automatisation
- graph avec les donné de la db  
mettre ce qui a été et pas été

---

## 6) 💻 Technologies

### DEV :
### Technologies et outils utilisés

- **React :** bibliothèque principale utilisée pour développer l'interface utilisateur (frontend).
- **Sequelize :** ORM utilisé pour gérer les interactions avec la base de données.
- **TypeScript :** permet de bénéficier d'un typage strict et d'améliorer la fiabilité et la maintenabilité du code.
- **API REST :** assure la communication entre le frontend et le backend.
- **Swagger :** permet de documenter l'API REST et de faciliter son utilisation.
- **Jest :** framework utilisé pour réaliser des tests automatisés et vérifier le bon fonctionnement du code.

**Choix technologiques :**

Nous avons choisi ces technologies car nous les connaissons déjà et les avons utilisées durant le cours de développement 3 (DEV3). Cela nous permet de nous appuyer sur des connaissances communes, de gagner du temps et de nous concentrer davantage sur le développement du projet.

### Electronique :
Nous avons utilisé un Raspberry Pi Zéro pour avoir un microcontrôleur qui ne chauffe pas trop et qui ne consomme pas trop.
Pour la communication entre le site web et l'électronique, nous avons choisi d'utiliser MQTT avec mosquitto car c'est relativement simple à mettre en place et que nous avons appris ça en cours.

---

## 7) 🛠️ Méthodologie

### A. Bonnes pratiques
Nous accordons une très grande importance à la communication. Nous échangeons en grande partie sur discord Nous utilisons des branches pour chaque features, et quand elle se retrouve stable et sans bug, nous là mergeons dans le main. Nous effectuerons également des tests unitaires et utiliser un pipeline CI/CD afin d'automatiser le processus.

### B. Organisation du code

**Structure du projet**

Nous avons organisé notre projet en trois dossiers principaux afin de séparer clairement les différentes parties de l'application et de faciliter le travail collaboratif :

- **`elec/`** : contient les éléments liés à la partie électronique du projet.
- **`server/`** : contient le code du serveur et la logique du back-end, notamment la gestion des données et les interactions avec les autres services.
- **`client/`** : contient le code du front-end, responsable de l'interface utilisateur et des interactions avec celle-ci.

Pour structurer notre code, nous nous appuyons sur le modèle **MVC (Model-View-Controller)**, qui permet de séparer les responsabilités :

- **Model :** gestion des données et de leur logique.
- **View :** affichage et interface utilisateur.
- **Controller :** gestion des requêtes et coordination entre les modèles et les vues.

Cette organisation permet de rendre le code plus lisible, modulaire et maintenable, tout en facilitant la répartition du travail entre les membres de l'équipe.

**Linter et conventions de code**

Nous avons utilisé Pylint comme linter pour analyser notre code Python, détecter les erreurs potentielles et vérifier le respect des conventions de programmation. Cela nous permet de garder un code propre, cohérent et facile à maintenir.

**Tests et validation**

Nous utilisons **Jest** comme framework de tests automatisés. Il nous permet de vérifier le bon fonctionnement des différentes parties de notre application, de détecter les régressions et de limiter l'apparition de bugs lors des modifications du code.

Les tests participent ainsi à garantir la fiabilité et la stabilité du projet tout au long de son développement.


### C. Git

Nous utilisons Git pour gérer les différentes versions de notre projet et permettre à toute l’équipe de rester à jour. Chaque nouvelle fonctionnalité est développée sur une branche dédiée, puis testée afin de vérifier sa stabilité avant d’être fusionnée dans la branche principale (main).
Nous utilisons également GitHub pour héberger notre dépôt et faciliter le suivi des modifications ainsi que la collaboration entre les membres de l’équipe.

### D. Organisation du groupe

Nous avons choisi Discord comme plateforme centrale pour organiser le travail et faciliter la communication entre les membres de l'équipe.

Nous avons essayé de suivre au maximum les principes de la méthodologie Agile, notamment Scrum, en mettant en place :
- Sprint Planning : définition des objectifs et répartition des tâches au début de chaque sprint.
- Daily Scrum : échanges réguliers pour faire le point sur l'avancement, les difficultés rencontrées et les prochaines étapes.
- Sprint Review : présentation du travail réalisé à la fin de chaque sprint.
- Sprint Retrospective : bilan de chaque sprint afin d'identifier les points positifs, les problèmes rencontrés et les améliorations possibles.
- Product Backlog : centralisation des fonctionnalités et des tâches à réaliser.
- Répartition des tâches : attribution des responsabilités entre les membres de l'équipe.

---

## 8) 🏗️ Architecture Schémas
### A. Schémas

Quels sont vos schémas de fonctionnement, vos schémas réseaux, électronique, DB, UML, etc...

**Schéma entité-association :** 
Ce schéma représente les différents éléments de notre serre, comme les plantes, les capteurs, les arrosages et les mesures, ainsi que les liens entre eux.

<img width="820" height="659" alt="image" src="https://github.com/user-attachments/assets/0fa8c114-3437-4a1b-ae79-43c85eedde5c" />

**Schéma entité-relationnel :**
Ce schéma montre comment les informations de la serre sont organisées dans la base de données, avec les différentes tables, leurs attributs et les relations entre elles.

<img width="1132" height="618" alt="image" src="https://github.com/user-attachments/assets/869bb07b-8de2-4675-b539-463cf9ce6de1" />

**Schéma électronique :**
<img width="2027" height="751" alt="image" src="https://github.com/user-attachments/assets/51b5beec-2511-46b0-bb6c-187d839fcf51" />

### B. Structure de l'application
Notre application est basée sur une serre connectée autour d’un Raspberry Pi. Celui-ci constitue le cœur du système : il récupère les mesures des capteurs, transmet les données au backend, héberge l’application web et communique avec les actionneurs.

#### Équipements utilisés
La serre contient plusieurs composants : 
- des capteurs **DHT11** pour mesurer la température et l’humidité ;
- une **pompe** permettant d’arroser automatiquement ou manuellement les plantes ;
- des **servo moteurs** permettant d’ouvrir ou de fermer la fenêtre afin d’aérer la serre ;
- une **Barre LED 24v** automatisable selon les horaires programmés ;
- un **Raspberry Pi** assurant le contrôle des composants et l’hébergement des différents services.

#### Fonctionnement général
Tous les composants sont reliés au Raspberry Pi. Les capteurs transmettent régulièrement leurs mesures, puis celles-ci sont traitées et enregistrées par le système. Elles peuvent ensuite être consultées depuis l’interface web.

La partie électronique utilise principalement le langage **Python** afin d’interagir avec les GPIO du Raspberry Pi. Elle reçoit également les commandes provenant du réseau grâce au protocole **MQTT**, qui permet la communication entre les différents composants.

#### Architecture du site web
Le site web est composé de trois principales parties : 
- le **frontend**, développé avec React et TypeScript, permet d’afficher les mesures et d’envoyer les commandes ;
- le **backend**, développé avec Express et TypeScript, traite les demandes, communique avec MQTT et gère les automatismes ;
- la **base de données**, utilisée pour enregistrer certaines données telles que les mesures, l’historique et les informations concernant les plantes.

Le frontend communique avec le backend à travers une API HTTP. Le backend communique lui-même avec les composants physiques grâce au broker MQTT. Les données sont stockées dans une base **PostgreSQL**.

#### Automatisation
Le fonctionnement automatique est assuré par plusieurs services présents sur le backend : 
- la température et l’humidité peuvent déclencher l’ouverture ou la fermeture de la fenêtre ;
- la pompe peut être activée selon les réglages d’arrosage configurés ;
- l’éclairage peut être contrôlé selon des horaires définis ;
- certaines actions sont également réalisées à partir d’intervalles temporels configurables.

Ces automatismes peuvent être désactivés ou modifiés depuis l’interface web. Les utilisateurs peuvent aussi envoyer des commandes manuelles pour la fenêtre, la pompe ou l’éclairage.

#### Interface utilisateur
L’application web permet notamment : 
- de consulter les températures ;
- de consulter les taux d’humidité ;
- de contrôler manuellement la fenêtre ;
- de contrôler la pompe ;
- de gérer l’éclairage ;
- d’ajouter ou de supprimer des plantes ;
- de consulter l’historique des mesures et des commandes ;
- de modifier les paramètres des différents automatismes ;
- de consulter les notifications liées aux actions réalisées.

En fonctionnement normal, les composants agissent automatiquement selon les seuils et horaires configurés. L’interface permet donc principalement de surveiller le système et d’intervenir manuellement en cas de besoin.

# A COMPLETER
### C. Base de données

La base de données a déjà été expliqué dans [wiki_gaylor](https://github.com/Eliott-web/projet-integration/wiki/wiki-Gaylor)

### D. API

Présenter votre API (s'il y en a), avec lien vers la documentation

### E. Fonctionnement

Expliquer tout fonctionnement intéressant au sein de votre projet …

### F. Configurations

Quels sont vos configurations ? (Fichiers de config à mettre dans le git, attention aux données sensibles.)

### G. Documents

Tout document utile pour bien comprendre le projet.

---

## 9) 🧪 Testing
Nous avons réalisé les tests à partir du Sprint 5, juste avant la phase d’hébergement du projet. Nous n’avions malheureusement pas prévu suffisamment de tests dès le début du développement, alors qu’il est recommandé de les intégrer progressivement dans chaque sprint.

### A. Test unitaires + code covergage
Les tests unitaires permettent de vérifier isolément le fonctionnement de certaines fonctions du serveur.

Nous avons principalement utilisé Jest avec ts-jest. Ces tests permettent notamment de vérifier :

- la validation des réglages d’automatisation de la fenêtre ;
- les limites des seuils de température et d’humidité ;
- les décisions d’ouverture ou de fermeture de la fenêtre ;
- le comportement dans une plage normale.

et le test coverage lui permet de verifier le pourcentage de code verifier.
```
❯ npm run test:unit

> test:unit
> jest --runInBand --coverage

 PASS  tests/unit/windowAutomation.test.ts
  windowAutomation
    ✓ valide des réglages horaires corrects (2 ms)
    ✓ rejette des horaires invalides (1 ms)
    ✓ ouvre au-dessus du seuil de température
    ✓ ferme en-dessous du seuil de température (1 ms)
    ✓ ouvre au-dessus du seuil d'humidité
    ✓ ne décide pas dans la plage normale (1 ms)

-|---------|----------|---------|---------|-------------------
 | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s 
-|---------|----------|---------|---------|-------------------
 |   12.15 |    11.86 |     3.5 |   12.96 |                   
  |       0 |        0 |       0 |       0 |                   
   |       0 |        0 |       0 |       0 | 2-395             
  |       0 |        0 |       0 |       0 |                   
   |       0 |        0 |       0 |       0 | 1-61              
  |   18.06 |    16.94 |    4.54 |   19.85 |                   
   |   33.33 |        0 |       0 |      35 | 24-30,34-39,43-70 
   |       0 |        0 |       0 |       0 | 1-106             
   |   20.56 |    13.79 |       0 |    21.8 | ...94,298,302-305 
   |       0 |        0 |       0 |       0 | 1-203             
   |   32.14 |        0 |       0 |   32.14 | ...5,29-62,67-101 
   |   39.02 |    49.36 |   36.36 |   43.83 | ...95-198,202-203 
   |      28 |        0 |       0 |   33.33 | ...29,33-36,40-42 
-|---------|----------|---------|---------|-------------------
Test Suites: 1 passed, 1 total
Tests:       6 passed, 6 total
Snapshots:   0 total
Time:        2.138 s
Ran all test suites.
```
<img width="1919" height="479" alt="image" src="https://github.com/user-attachments/assets/8a8dfcc6-8b74-4da9-9ca4-7bf7b84a6451" />

### B. Tests d'intégration
B. Tests d’intégration
Les tests d’intégration permettent de vérifier la communication entre plusieurs composants du projet.

Nous avons utilisé Jest et Supertest pour tester les routes HTTP du backend, notamment :

- la réponse de la route principale ;
- la récupération de l’état de la fenêtre ;
- le refus des commandes de fenêtre invalides ;
- les réponses au format JSON.

```
npm run test:integration

> test:integration
> jest --runInBand --config jest.integration.config.js

 PASS  tests/integration/app.routes.test.ts
  routes HTTP
    ✓ répond sur la route racine (34 ms)
    ✓ refuse une commande de fenêtre invalide (13 ms)
    ✓ retourne la dernière commande de fenêtre (3 ms)

Test Suites: 1 passed, 1 total
Tests:       3 passed, 3 total
Snapshots:   0 total
Time:        1.775 s, estimated 2 s
Ran all test suites.
```
Ces tests permettent de vérifier que le serveur Express reçoit correctement les requêtes, valide les données et renvoie une réponse adaptée.

### C. Tests End 2 End
Nous avons utilisé Playwright pour tester l’interface de contrôle de la fenêtre. Le scénario réalise notamment les actions suivantes :

1. ouvrir l’application ;
2. accéder à la page /fenetre ;
3. vérifier l’affichage du titre ;
4. cliquer sur le bouton « Ouvrir » ;
5. vérifier que l’état affiché indique que la fenêtre est ouverte.
Les données du backend sont simulées pendant ce test afin de ne pas dépendre du broker MQTT ou du matériel.
```
npm run test:e2e

> test:e2e
> playwright test


Running 1 test using 1 worker

  ✓  1 tests/e2e/fenetre.spec.ts:3:1 › affiche la page fenêtre et envoie une commande (478ms)

  1 passed (1.0s)
```

### D. Tests physiques
Les tests physiques sont nécessaires pour vérifier le fonctionnement réel des composants électroniques : moteurs, servomoteurs, capteurs, pompe et alimentation.

Nous avons également préparé des tests avec pytest afin de vérifier la logique du moteur sur la couche logicielle. Ces tests utilisent des simulations de GPIO et des objets factices afin de vérifier :

- la conversion d’un angle en pourcentage ;
- l’initialisation de deux moteurs ;
- la séquence de démarrage et d’arrêt.
```
npm run test:physical

> test:physical
> python3 -m pytest -q elec/tests

...                                          [100%]
3 passed in 0.01s
```

### E. Bilan
Nous avons réalisé des tests unitaires, des tests d’intégration, des tests End 2 End et préparé des tests pour la partie électronique.

Cette approche nous a permis de vérifier plusieurs aspects importants :

- la validité des réglages d’automatisation ;
- les décisions prises selon les températures et les humidités ;
- les réponses des routes du serveur ;
- l’interaction avec la page de contrôle de la fenêtre ;
- la logique de conversion utilisée par les moteurs.

Les tests unitaires permettent de détecter rapidement une erreur dans une fonction précise. Les tests d’intégration vérifient les interactions internes du backend. Les tests End 2 End permettent de valider le parcours utilisateur réel. Enfin, les tests physiques permettent de vérifier que les composants électroniques réagissent correctement.

Nous sommes conscients que la campagne de tests aurait dû commencer plus tôt dans le développement. Le projet a toutefois permis de comprendre l’importance des tests et de mettre en place une base pouvant être complétée dans les prochains sprints.

**Résultats obtenus :**
- Tests unitaires Jest : 6 tests réussis
- Tests d’intégration HTTP : 3 tests réussis
- Tests Python de la couche moteur : 3 tests réussis
- Test Playwright : 1 test réussi
- Build du client et du serveur : réussi

---

## 10) 🔐 Sécurité

### A. Périmètre à sécuriser

Le système comporte plusieurs surfaces d'attaque qu'il faut protéger de bout en bout :

* **Matériel & OS (Raspberry Pi et PC backend) :** accès physique, comptes utilisateurs par défaut, ports réseau ouverts, pare-feu, mises à jour système.
* **Protocole et transport (MQTT et Internet) :** interception du trafic (sniffing), usurpation d'identité (spoofing), modification des messages en transit (Man-in-the-Middle), déni de service (DoS).
* **Logiciel & Code (script capteur, broker MQTT, backend PC) :** identifiants en dur dans le code, absence de validation des données entrantes, dépendances vulnérables, gestion des erreurs et des logs.
* **Base de données (DB) :** accès non autorisé, injection, exposition réseau directe, absence de sauvegarde ou de chiffrement.
* **Autres éléments :** clés API, mots de passe, certificats, variables d'environnement (`.env`), journalisation et surveillance.

---

## 2. Analyse des risques et contre-mesures

| Élément / Flux | Risque principal | Impact | Contre-mesures à mettre en place |
| :--- | :--- | :--- | :--- |
| **Flux MQTT (Capteur → Broker → Backend)** | Interception ou injection de fausses mesures capteur | Élevé | Activer l'authentification (nom d'utilisateur / mot de passe), restreindre les *topics* (ACL)|
| **Backend PC** | Compromission du poste ou exécution de code malveillant | Élevé | Activer le pare-feu local, exécuter le service avec un compte non-administrateur, valider le format et les plages de valeurs des données reçues (ex. température cohérente). |
| **Base de données (DB)** | Fuite ou altération des données stockées | Critique | Appliquer le principe du moindre privilège (utilisateur dédié uniquement à l'insertion/lecture nécessaire), désactiver l'accès public si possible, activer le chiffrement et les sauvegardes. |
| **Code source & secrets** | Fuite de mots de passe ou clés dans le dépôt Git | Élevé | Stocker les secrets dans des variables d'environnement ou un gestionnaire de secrets, ajouter `.env` et les clés privées dans `.gitignore`, scanner le dépôt. |
| **Systèmes (Raspberry Pi & PC)** | Exploitation de failles connues ou accès SSH par force brute | Moyen à Élevé | Mettre à jour les paquets régulièrement, désactiver l'authentification SSH par mot de passe au profit des clés SSH, limiter les tentatives de connexion. |

---
Diagramme de flux :

```mermaid
flowchart LR
    subgraph Local [Réseau Local]
        C[Capteur / Raspberry Pi] -->|Publication MQTT| B[Broker MQTT]
        B -->|Abonnement MQTT| PC[Backend PC]
    end

    subgraph Externe [Cloud / Distante]
        I((Internet)) -->|Stockage| DB[(Base de données)]
    end

    PC -->|Requête HTTPS / SQL| I
```
---

## 11) ☁️ Hébergement ‐ Déploiement
# A REALISER
Expliqer l'hébergement de votre application. (Comment est-ce hébergé, quelles configuration, comment le mettre en place, ...)

Expliqer le déploiement de votre application.

---

## 12) ⚙️ Devops ‐ CI CD ‐ Outils
# A REALISER (piste : sonarqube)
Montrer que vous avez utiliser des PR.

Montrer que vous aves un pipeline, qui teste automatiquement.

Quelles automatisations avez-vous mis en place ? Au niveau déploiement, test, etc… ?

Quels outils utiles avez-vous utilisés pour gérer votre projet ? Comment ?

> (En lien avec le cours de gestion de projet.)

---

## 13) 🇪🇺 GDPR

Notre application utilise une architecture hybride, avec un hébergement local sur Raspberry Pi et une base de données PostgreSQL hébergée sur Supabase. Afin de respecter les exigences du RGPD, nous veillons à privilégier un hébergement européen, à sécuriser l'accès aux données grâce à des mécanismes d'authentification et de contrôle des accès, et à limiter les informations stockées au strict nécessaire.

Conformément à l'article 28 du RGPD, nous intervenons en tant que sous-traitant pour le compte du propriétaire de la serre, qui agit en tant que responsable du traitement. Supabase agit quant à lui en tant que sous-traitant ultérieur pour l'hébergement et le traitement des données (base de données PostgreSQL, authentification et stockage).&#x20;


---

## 14) RSE
Suite à la présentation sur l'accessibilité durant le cours de déontologie et RSE, nous avons essayé de rendre notre site le plus accessible possible à l'aide de différentes règles vues en cours : 

Les cible principales les personnes qui ne possède pas de jardin mais qui voudrait avoir la possibilité de s'occuper de plantes utiles et pour les personne qui ne sont pas toujours présent pour s'occuper le leur plante et aimerait un moyen de s'en occuper à distance.
 
Dans le cadre de notre projet, nous avons voulu mettre en avant l'ODD 12 (Consommation et production responsable) puisque la serre connectée permet de produire chez sois des aromates et pousse de légumineuse.

Notre projet s'inscrit dans l'économie circulaire:

- éco-conception: production locale d'aromate, conception sobre du site web (peu d'image et arrêt automatique des élément consommateur d'énergie) et utilisation de plastique non pétro-sourcé (PLA).

- extraction des ressources: suivit de la consommation d'eau.

- recyclage: réutilisation de matériaux: réservoir fait avec bouteille, tuyau de récupération, certain composant électronique sont de seconde main.

Nous avons modifié notre site web afin d'améliorer l'accessibilité de ce dernier sur la navigation de le dashboard du projet.

- La langue de la page stipulée en fr pour que le narrateur prenne le bon accent
- Chaque élément de couleur est doublée d’un texte (“CONNECTÉ”, “NON CONNECTÉ”, “Capteur actif”) ; icônes décoratives en aria-hidden
- Chaque champ des pages Contrôle et Plantes a un label ou un aria-label
- “Aller au contenu principal” est le premier élément atteint par Tab ; le test Playwright fenetre.spec.ts le vérifie
- Focus visible: Contour plein de 2 à 3 px sur les 14 premiers éléments tabulés du tableau de bord
- Messages d’état et d’erreur annoncés: Au moins vingt zones role="alert", role="status" ou aria-live
- Titres et repères: Un h1 par page, header, nav nommée, main, footer

---

## 15) A mettre en avant
# A COMPLETER
Les aspects du projet à bien mettre en valeur, parce que vous avez beaucoup travaillé dessus, parce que c'était complexe ou original, parce que vous en êtes fiers.

---

## 16) 📦 Manuel d'installation
# A COMPLETER
Comment faire pour installer votre projet. **(Pas un manuel d'utilisation !)**

---

## 17) 📚 Ressources
# A COMPLETER
Dès que vous utilisez une ressource, l'indiquer ici.

Qu'il s'agisse d'un site web, d'un livre, d'une vidéo, …

Mettez également vos références au plus proche de l'information dans les pages wiki.

Ne pas oublier d'indiquer tout ce qui a été obtenu via une IA générative (type GPT, Copilot, …)

**Indiquer tout ce qui a été généré par IA dans le projet ou sa documentation.**

---

## 18) 👥 Résumés personnels

> (Ce point sera réalisé via un questionnaire en ligne.)

Chaque étudiant expliquera le rôle qu'il a eu dans l'équipe, et résumera en quoi il a été utile,

ce qu'il a fait, combien de temps il a travaillé, ce qu'il a appris, ce qu'il a apprécié ou au contraire pas aimé.

**Ne pas oublier d'être concret.**

---

## 19) 🎬 US personnelles — vidéos

Indique quelle est la "US perso" (celle réalisée entièrement seul) de chaque étudiant, avec un lien vers le backlog.

Liens vers Teams des Vidéos personnelles de présentation des US perso (à remettre à mi-projet, peut être enregistrée simplement avec Teams), avec :

1. une démo de la US qui fonctionne dans le projet
2. la US bien décrite dans le backlog
3. les tâches de la US dans le gestionnaire de tâches
4. les commits liés à la US dans le gestionnaire de code
5. Une explication technique détaillée du fonctionnement de la US

   selon les cas : schémas techniques, fonctionnement et code frontend et backend, api utilisée, utilisation base de données, logique réseau, configuration, etc…

6. ce qui a été mis en place pour tester

### Les US individuelles sont des US :

- spécifiques à votre projet (pas générique comme une page de login par exemple)
- "intéressantes", c'est-à-dire qui fait intervenir des compétences pertinentes
- pas trop courtes. (Même si en tant qu'US ce ne doit pas être trop gros.)
- décrites et implémentées par un seul étudiant, pour permettre de valider ses compétences (ce n'est pas scrum)
- relativement prioritaires, pour qu'elle soit réalisée tôt dans le projet
- pour lesquelles l'analyse et le testing seront particulièrement vérifiés
- pour lesquelles vous réaliserez une vidéo individuelle simple de présentation complète (max 10 min)

> (Si votre US est trop petite, possibilité de de combiner 2 US pour avoir un résultat intéressant.)

> (Si votre projet comporte plutôt des tâches techniques intéressantes, possible de partir là-dessus, à valider.)

---

## 20) 📸 Vidéo et screenshots du projet

Lien vers Teams de la Vidéo commune de 2 à 3 min qui présente clairement le projet, son intérêt et les points forts.

Et des Screenshots et/ou photos qui représentent bien l'application. **(min 5, max 15)**