# Serre connectée

---

## 0) Info de base et liens

### Membres du groupe

- **AERTS Justin** | Caribouspatial
- **KINET Rayan**
- **OUEDRAOGO Boinzemwendé Grâce**
- **SAUVENIÈRE Eliott**
- **STEVANT William**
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
Pour le développement de notre projet, nous utilisons plusieurs technologies complémentaires. 

### DEV :
React constitue notre bibliothèque principale pour le développement de l'interface utilisateur, tandis que Sequelize nous permet de gérer les interactions avec la base de données. Nous utilisons également TypeScript pour bénéficier d'un typage plus strict et améliorer la fiabilité du code.
Pour la communication entre le frontend et le backend, nous avons opté pour une API REST. Swagger nous permet de documenter cette API et de faciliter son utilisation. Enfin, nous utilisons Jest pour effectuer nos tests et vérifier le bon fonctionnement de notre code.
Nous avons choisi ces outils car nous sommes déjà tous à l'aise avec ces technologies grâce au cours de dev3.  

### Electronique :
Nous avons utilisé un Raspberry Pi Zéro pour avoir un microcontrôleur qui ne chauffe pas trop et qui ne consomme pas trop.
Pour la communication entre le site web et l'électronique, nous avons choisi d'utiliser MQTT avec mosquitto car c'est relativement simple à mettre en place et que nous avons appris ça en cours.

---

## 7) 🛠️ Méthodologie

### A. Bonnes pratiques
Nous accordons une très grande importance à la communication. Nous échangeons en grande partie sur discord Nous utilisons des branches pour chaque features, et quand elle se retrouve stable et sans bug, nous là mergeons dans le main. Nous effectuerons également des tests unitaires et utiliser un pipeline CI/CD afin d'automatiser le processus.

### B. Organisation du code

Comment votre code est-il organisé ? Quel linter est utilisé ? Quelles références ou paramétrages utilisez-vous pour votre code ?

### C. Git

Nous utilisons Git pour gérer les différentes versions de notre projet et permettre à toute l’équipe de rester à jour. Chaque nouvelle fonctionnalité est développée sur une branche dédiée, puis testée afin de vérifier sa stabilité avant d’être fusionnée dans la branche principale (main).
Nous utilisons également GitHub pour héberger notre dépôt et faciliter le suivi des modifications ainsi que la collaboration entre les membres de l’équipe.

### D. Organisation du groupe

Comment sont prévus à l'avance les échanges dans le groupe, quels sont les rythmes des réunions et des discussions ?

---

## 8) 🏗️ Architecture Schémas

_Expliquer comment votre projet est construit (ajouter des points si utile)._

### A. Schémas

Quels sont vos schémas de fonctionnement, vos schémas réseaux, électronique, DB, UML, etc...

**Schéma entité-association :** 
Ce schéma représente les différents éléments de notre serre, comme les plantes, les capteurs, les arrosages et les mesures, ainsi que les liens entre eux.

<img width="820" height="659" alt="image" src="https://github.com/user-attachments/assets/0fa8c114-3437-4a1b-ae79-43c85eedde5c" />

**Schéma entité-relationnel :**
Ce schéma montre comment les informations de la serre sont organisées dans la base de données, avec les différentes tables, leurs attributs et les relations entre elles.

<img width="1132" height="618" alt="image" src="https://github.com/user-attachments/assets/869bb07b-8de2-4675-b539-463cf9ce6de1" />

**Schéma électronique :**
<img width="2017" height="1324" alt="image" src="https://github.com/user-attachments/assets/87a8cc03-8452-4a8b-9eec-90256c76f96a" />

### B. Structure de l'application

_Expliquer comment votre application est structurée_

Notre application est composée d'une serre connectée à un Raspberry Pi. Des capteurs DHT11 mesurent la température et l'humidité. Une pompe permet d'arroser les plantes et un moteur contrôle l'ouverture de la fenêtre pour aérer la serre.

Tous ces composants sont reliés au Raspberry Pi, qui héberge également notre site web. Celui-ci permet de consulter les données en temps réel et de contrôler manuellement les différents éléments de la serre si nécessaire. En temps normal, tout fonctionne automatiquement grâce à un système de gestion programmé.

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

### A. Test unitaires + code covergage

### B. Tests d'intégration

### C. Tests End 2 End

### D. Tests physiques

### E. Bilan

Qu'avez-vous réalisé comme tests ? Quand ? Comment ? De Quel type ? Que lest votre point de vue ?
Nous n'avons malheureusement pas pris le temps de faire des testes au debut du develeppement comme ce qui est conseiller.  
nous avons donc commencer a réaliser les testes au sprint 5, juste avant de passer a l'hebergement

---

## 10) 🔐 Sécurité

Un document expliquant la mise en place de la sécurité doit être fourni et joint au wiki, repenant :

- Analyse de sécurité, quels sont les risques, les contre-mesures, quels éléments à sécuriser, code, serveur, logicielle, DB, autres…
- Résultats et interprétation des analyses de sécurité avec des outils adéquats.

> **Un diagramme de flux de données est attendu**

---

## 11) ☁️ Hébergement ‐ Déploiement

Expliqer l'hébergement de votre application. (Comment est-ce hébergé, quelles configuration, comment le mettre en place, ...)

Expliqer le déploiement de votre application.

---

## 12) ⚙️ Devops ‐ CI CD ‐ Outils

Montrer que vous avez utiliser des PR.

Montrer que vous aves un pipeline, qui teste automatiquement.

Quelles automatisations avez-vous mis en place ? Au niveau déploiement, test, etc… ?

Quels outils utiles avez-vous utilisés pour gérer votre projet ? Comment ?

> (En lien avec le cours de gestion de projet.)

---

## 13) 🇪🇺 GDPR
nous avons fait le choix de faire un hebergement directement sur le raspberry, donc toutes les données sont directement stoquer chez le client et ne sont envoyer nul part d'autre.  
en garentissent qu'aucune donner n'est recupere, nous ne rencontrons aucun probleme avec le RGPD.

---

## 14) 🌱 RSE


---

## 15) ⭐ A mettre en avant

Les aspects du projet à bien mettre en valeur, parce que vous avez beaucoup travaillé dessus, parce que c'était complexe ou original, parce que vous en êtes fiers.

---

## 16) 📦 Manuel d'installation

Comment faire pour installer votre projet. **(Pas un manuel d'utilisation !)**

---

## 17) 📚 Ressources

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