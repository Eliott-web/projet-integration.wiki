
# Fiche personnelle – Eliott Sauvenière

## 1. US personnelles

Dans le cadre de notre projet d'intégration portant sur la réalisation d'une serre connectée, j'ai choisi de travailler sur la récupération et l'affichage de la température à l'intérieur de la serre.

Pour cela, j'ai choisi de combiner deux User Stories complémentaires :

- Gérer la récupération de la température [#16](https://github.com/Eliott-web/projet-integration/issues/16)
- Gérer l'affichage de la température [#21](https://github.com/Eliott-web/projet-integration/issues/21)

Ces deux US sont directement liées, car il est nécessaire de récupérer correctement les données du capteur avant de pouvoir les afficher sur l'interface web destinée à l'utilisateur.

L'objectif final est de permettre à l'utilisateur de consulter facilement la température de sa serre sans devoir effectuer une mesure manuellement.

### 1.1. Les différents domaines abordés

La réalisation de ces deux US nécessite de mobiliser des compétences dans plusieurs domaines :

- **Électronique :** compréhension du fonctionnement du capteur DHT11, consultation de sa documentation technique et réalisation des branchements sur le Raspberry Pi.
- **Programmation Python :** développement d'un programme permettant de récupérer les données du capteur et de vérifier leur validité.
- **Systèmes embarqués :** utilisation du Raspberry Pi et de ses ports GPIO.
- **Réseaux et communication :** utilisation du protocole MQTT pour transmettre les données récupérées.
- **Développement web :** intégration et affichage de la température sur l'interface utilisateur.
- **Testing et débogage :** identification des problèmes matériels et logiciels rencontrés pendant le développement.

Ces US m'ont donc permis de travailler sur plusieurs aspects techniques du projet et de mieux comprendre les interactions entre la partie matérielle et la partie logicielle.

---

## 2. Analyse

### 2.1. Besoins

**US #16 – Récupération de la température**

En tant que développeur, je voudrais pouvoir récupérer automatiquement la température de la serre afin de pouvoir exploiter cette donnée dans les différentes fonctionnalités de notre application.

**US #21 – Affichage de la température**

En tant qu'utilisateur, je veux pouvoir consulter la température de ma serre depuis l'interface web afin de connaître les conditions dans lesquelles mes plantes se développent.

### 2.2. Analyse fonctionnelle

La température est une donnée importante dans le fonctionnement d'une serre connectée. Elle permet à l'utilisateur de surveiller les conditions environnementales de ses plantes.

Pour répondre à ce besoin, le système doit être capable de récupérer régulièrement la température mesurée par le capteur DHT11, de transmettre cette information et de la rendre accessible sur l'interface web.

L'utilisateur ne doit pas avoir besoin d'interagir directement avec le Raspberry Pi pour consulter cette donnée.

### 2.3. Analyse technique

Pour réaliser ces deux US, j'ai utilisé ou étudié les éléments suivants :

| Élément | Utilité |
|---|---|
| Raspberry Pi | Exécuter le programme Python et communiquer avec le capteur |
| DHT11 | Mesurer la température à l'intérieur de la serre |
| GPIO | Permettre la communication entre le capteur et le Raspberry Pi |
| Python | Récupérer et traiter les données du capteur |
| MQTT | Transmettre les données vers les autres composants du projet |
| Frontend | Afficher la température à l'utilisateur |

Le fonctionnement souhaité peut être représenté de la manière suivante :

```mermaid
flowchart TD
    A[Capteur DHT11] --> B[Raspberry Pi]
    B --> C[Programme Python]
    C --> D[Broker MQTT]
    D --> E[Interface web]
    E --> F[Utilisateur]
```

### 2.4. Critères d'acceptation

Pour considérer mes deux US comme terminées, les critères suivants doivent être respectés :

- Le capteur DHT11 doit être correctement connecté au Raspberry Pi.
- Le programme Python doit pouvoir récupérer une température.
- La température doit être récupérée régulièrement.
- Les données invalides ne doivent pas être utilisées.
- La température doit pouvoir être transmise via MQTT.
- La température doit être affichée sur l'interface web.
- La valeur affichée doit être exprimée en degrés Celsius.
- L'ensemble du système doit fonctionner de manière suffisamment stable pour être utilisé dans la serre.

---

## 3. Timing et organisation

Initialement, mes US personnelles devaient être réalisées assez tôt dans le projet, car la récupération de la température constitue une fonctionnalité importante de notre serre connectée.

Cependant, à cause de problèmes d'organisation au sein de notre groupe, j'ai commencé à travailler sur mes US personnelles vers la fin du sprint 2 et le début du sprint 3.

Ce retard a réduit le temps dont je disposais pour réaliser les différentes étapes de développement, effectuer les tests et résoudre les problèmes techniques rencontrés.

J'ai donc organisé mon travail en plusieurs étapes :

1. Recherche et compréhension du fonctionnement du capteur DHT11.
2. Branchement du capteur sur le Raspberry Pi.
3. Développement d'un premier programme Python.
4. Recherche d'une solution alternative aux problèmes de compatibilité.
5. Récupération régulière de la température.
6. Apprentissage et intégration du protocole MQTT.
7. Travail sur l'affichage de la température dans l'interface web.
8. Tests et tentatives de résolution des problèmes.

---

## 4. Étapes réalisées

### 4.1. Recherche et documentation du capteur DHT11

Pour commencer, j'ai recherché la datasheet du capteur `DHT11` afin de comprendre son fonctionnement et de déterminer les branchements nécessaires.

Le DHT11 est un capteur numérique permettant de mesurer deux grandeurs environnementales :

- La température.
- L'humidité de l'air.

Dans le cadre de mes US personnelles, je me suis principalement concentré sur la récupération de la température.

La consultation de la documentation technique m'a permis de mieux comprendre le rôle des différentes broches du capteur et de préparer son raccordement au Raspberry Pi.

<img width="333" height="600" alt="image" src="https://github.com/user-attachments/assets/3f120da6-96e1-4fe7-9da9-ed6f9b00284c" />

Pour récupérer les données du capteur, j'ai choisi d'utiliser le GPIO 4 du Raspberry Pi.

Une fois cette étape réalisée, j'ai commencé à développer un premier programme Python permettant de récupérer une mesure de température.

### 4.2. [Premier code :](https://github.com/Eliott-web/projet-integration/commit/814c3ff9b54570ff7191e15c630cdc67fd4f8a6b)

Pour cette première version, mon objectif était simplement de vérifier si le Raspberry Pi était capable de communiquer avec le capteur et de récupérer une température.

J'ai choisi d'utiliser la bibliothèque `adafruit_dht`, qui permet de communiquer avec différents capteurs de la famille DHT.

```python
import time
import board
import adafruit_dht

# J'ai initialisé mon capteur à la pin GPIO4
capteur = adafruit_dht.DHT11(board.D4, use_pulseio=False)

# Je récupère la température et je l'affiche
temperature = capteur.temperature
print(temperature)
```

#### Explication du code

- L'importation de `board` permet d'accéder aux broches du Raspberry Pi.
- La bibliothèque `adafruit_dht` permet d'initialiser le capteur DHT11.
- Le capteur est configuré pour communiquer via le GPIO 4.
- La propriété `capteur.temperature` permet de récupérer la température.
- La fonction `print()` permet d'afficher la valeur récupérée dans le terminal.

Cette première version devait me permettre de valider le fonctionnement du capteur avant de développer des fonctionnalités plus complexes.

#### Résultat obtenu

Lors de mes premiers essais, je me suis rendu compte que la bibliothèque `adafruit_dht` ne fonctionnait pas correctement avec la configuration de notre Raspberry Pi.

Je n'ai donc pas pu exploiter cette première solution et j'ai dû rechercher une autre bibliothèque permettant de communiquer avec le capteur.

### 4.3. [Deuxième code :](https://github.com/Eliott-web/projet-integration/commit/ae2825270516631586c36629e04bde53fc5914a3)

Pour la deuxième version de mon programme, j'ai décidé de changer de bibliothèque et d'utiliser `RPi.GPIO` ainsi que la bibliothèque `dht11`.

Cette nouvelle approche m'a permis d'obtenir mes premières mesures de température.

J'ai également amélioré le fonctionnement du programme afin de récupérer les données en boucle plutôt que de récupérer une seule mesure.

```python
import RPi.GPIO as GPIO
import dht11
import time

# Je désactive les messages d'erreur
GPIO.setwarnings(False)
GPIO.setmode(GPIO.BCM)

capteur = dht11.DHT11(pin=4)


try:
    while True:
        resultat = capteur.read()

        if resultat.is_valid():
            print(f"Température : {resultat.temperature:.1f} °C")

        time.sleep(2)

except KeyboardInterrupt:
    print("\nProgramme arrêté.")

finally:
    GPIO.cleanup()
```

#### Explication du code

Dans cette deuxième version, plusieurs améliorations ont été apportées :

- `GPIO.setwarnings(False)` permet de désactiver les avertissements générés par la bibliothèque GPIO.
- `GPIO.setmode(GPIO.BCM)` permet d'utiliser la numérotation BCM des broches du Raspberry Pi.
- Le capteur est initialisé sur le GPIO 4.
- Une boucle `while True` permet de récupérer régulièrement la température.
- La méthode `resultat.is_valid()` permet de vérifier que la mesure récupérée est valide avant de l'afficher.
- La fonction `time.sleep(2)` permet d'attendre deux secondes entre chaque tentative de lecture.
- Le bloc `except KeyboardInterrupt` permet d'arrêter proprement le programme.
- La fonction `GPIO.cleanup()` permet de libérer les ressources GPIO lorsque le programme se termine.

#### Résultat obtenu

Contrairement à la première version, cette solution m'a permis de récupérer mes premières températures et de les afficher régulièrement dans le terminal du Raspberry Pi.

Cette étape était importante, car elle m'a permis de valider une première partie de mon US concernant la récupération des données du capteur.

### 4.4. Apprentissage et intégration du protocole MQTT

Une fois les premières températures récupérées, l'étape suivante consistait à transmettre ces données afin qu'elles puissent être exploitées par le reste de notre application.

Pour cela, notre projet utilise le protocole MQTT.

MQTT est un protocole de communication particulièrement adapté aux objets connectés. Il repose sur un système de publication et d'abonnement à des topics.

Dans le cadre de mon US personnelle, le fonctionnement souhaité était le suivant :

1. Le capteur DHT11 mesure la température.
2. Le Raspberry Pi récupère la mesure grâce au programme Python.
3. Le programme publie la température sur un topic MQTT.
4. Les composants abonnés à ce topic peuvent recevoir la donnée.
5. L'interface web peut exploiter cette information pour afficher la température.

Cette étape m'a demandé du temps supplémentaire, car je n'étais pas encore suffisamment à l'aise avec le fonctionnement de MQTT.

J'ai donc effectué différentes recherches afin de comprendre le rôle du broker, des topics, des publications et des abonnements.

### 4.5. Affichage de la température sur l'interface web

La dernière partie de mes US personnelles concernait l'affichage de la température sur l'interface web de notre serre connectée.

L'objectif était de permettre à l'utilisateur de consulter facilement la température sans devoir accéder au terminal du Raspberry Pi.

L'affichage devait être simple et compréhensible, notamment grâce à :

- Une valeur numérique représentant la température.
- L'affichage de l'unité en degrés Celsius.
- Une présentation adaptée à l'interface de notre application.
- Une actualisation régulière des données récupérées.

J'ai travaillé sur cette partie ainsi que sur l'intégration de MQTT dans le programme Python.

Cependant, à cause des problèmes matériels rencontrés par la suite, je n'ai pas pu valider complètement la communication entre le capteur, le Raspberry Pi et l'interface web.

---

## 5. Tests et validation

Au cours du développement, j'ai effectué plusieurs essais afin de vérifier progressivement le fonctionnement de mes US personnelles.

L'objectif était de valider chaque partie du système avant de passer à l'étape suivante.

| Test | Résultat attendu | Résultat obtenu |
|---|---|---|
| Utilisation de la bibliothèque `adafruit_dht` | Récupération d'une température | Échec |
| Utilisation de `RPi.GPIO` et `dht11` | Récupération d'une température | Réussi |
| Récupération des températures en boucle | Obtention régulière de mesures | Réussi |
| Vérification des données récupérées | Filtrage des mesures invalides | Vérification intégrée au code |
| Transmission des données via MQTT | Réception de la température | Non validé complètement |
| Affichage de la température sur le frontend | Consultation de la température | Non validé complètement |
| Fonctionnement global du système | Communication complète entre les composants | Non validé |

Ces tests m'ont permis de constater que la récupération de la température avait fonctionné lors de mes premiers essais avec la deuxième version du programme.

Cependant, je n'ai pas pu terminer l'ensemble des tests à cause des problèmes rencontrés avec le matériel.

---

## 6. Problèmes rencontrés

### 6.1. Compatibilité des bibliothèques Python

Le premier problème rencontré concernait la bibliothèque `adafruit_dht`.

Celle-ci ne fonctionnait pas correctement avec la configuration de notre Raspberry Pi, ce qui m'empêchait de récupérer les données du capteur.

Pour résoudre ce problème, j'ai effectué des recherches et testé une autre solution basée sur les bibliothèques `RPi.GPIO` et `dht11`.

Ce changement m'a permis de poursuivre mon développement et de récupérer mes premières mesures.

### 6.2. Compréhension du protocole MQTT

Le deuxième problème concernait l'utilisation du protocole MQTT.

Je n'étais pas suffisamment à l'aise avec son fonctionnement au début de mes US personnelles.

J'ai donc dû prendre du temps pour comprendre :

- Le rôle du broker MQTT.
- Le fonctionnement des topics.
- La publication de messages.
- L'abonnement à des topics.
- La transmission des données entre les différents composants du projet.

Cette difficulté m'a néanmoins permis de développer mes connaissances dans le domaine des objets connectés et de la communication entre applications.

### 6.3. Problèmes matériels

Le dernier problème rencontré concernait le Raspberry Pi et le capteur DHT11.

Alors que j'avais précédemment réussi à récupérer des températures, je n'ai plus réussi à faire fonctionner correctement l'ensemble du matériel par la suite.

Malgré mes recherches et mes tentatives de résolution, je n'ai pas réussi à rétablir complètement le fonctionnement du système dans le temps disponible.

Ce problème m'a empêché de finaliser mes US personnelles et de valider l'ensemble de la communication entre le capteur et l'interface web.

### 6.4. Problèmes d'organisation

Le démarrage tardif de mes US personnelles a également eu un impact sur leur réalisation.

Si j'avais commencé plus tôt, j'aurais disposé de davantage de temps pour anticiper les problèmes matériels, effectuer les tests et rechercher des solutions alternatives.

Cette expérience m'a permis de comprendre l'importance de commencer rapidement les fonctionnalités qui dépendent de composants matériels.

---

## 7. Temps consacré

J'ai consacré environ cinq heures de travail à la réalisation de mes US personnelles.

| Tâches réalisées | Temps consacré |
|---|---:|
| Recherche, développement Python et fonctionnement du Raspberry Pi | 2 heures |
| Développement web, apprentissage de MQTT et finalisation du programme Python | 3 heures |
| **Total** | **5 heures** |

Ce temps comprend également les recherches effectuées pour résoudre les problèmes techniques rencontrés.

---

## 8. Bilan personnel

### 8.1. Compétences développées

La réalisation de ces deux US personnelles m'a permis de développer plusieurs compétences :

- Lire et comprendre une documentation technique.
- Comprendre le fonctionnement d'un capteur environnemental.
- Utiliser les ports GPIO d'un Raspberry Pi.
- Développer un programme Python pour un système embarqué.
- Vérifier la validité des données récupérées.
- Rechercher des alternatives à une bibliothèque incompatible.
- Comprendre le fonctionnement du protocole MQTT.
- Comprendre les interactions entre le matériel et une application web.
- Identifier et tenter de résoudre des problèmes techniques.

### 8.2. Améliorations possibles

Si je devais poursuivre ou recommencer mes US personnelles, plusieurs améliorations pourraient être apportées :

- Commencer le développement plus tôt dans le projet.
- Vérifier la compatibilité des bibliothèques avant de commencer l'implémentation.
- Tester régulièrement le matériel pendant les différents sprints.
- Mettre en place des tests indépendants pour chaque composant.
- Améliorer la gestion des erreurs lors de la récupération des températures.
- Prévoir un message sur l'interface web lorsque le capteur ne transmet plus de données.
- Tester la communication MQTT indépendamment du capteur en utilisant des données simulées.
- Valider complètement la communication entre le Raspberry Pi et le frontend.

### 8.3. Conclusion personnelle

Même si je n'ai pas réussi à finaliser complètement mes deux US personnelles, celles-ci m'ont permis de découvrir et d'approfondir plusieurs domaines techniques.

J'ai notamment réussi à récupérer les premières températures du capteur DHT11 et à développer un programme permettant de récupérer régulièrement des mesures.

Les difficultés rencontrées m'ont également permis de mieux comprendre l'importance des tests, de la compatibilité matérielle et logicielle ainsi que de l'organisation du travail dans un projet de groupe.

Cette expérience reste donc enrichissante, car elle m'a permis d'appliquer plusieurs compétences acquises durant ma formation tout en découvrant de nouvelles technologies.

---

## 9. Vidéo de présentation

La vidéo suivante présente mon travail personnel réalisé dans le cadre du projet d'intégration.

[Vidéo US perso](https://ephec.sharepoint.com/sites/2026T3042Projetdintgration-G4-Serre/_layouts/15/stream.aspx?id=%2Fsites%2F2026T3042Projetdintgration%2DG4%2DSerre%2FDocuments%20partages%2FUS%5Fperso%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2Ed3a9bb56%2D5a03%2D4ae4%2Da99b%2Da678a082c3ef)

---

## 10. Utilisation des sources et de l'intelligence artificielle

Dans le cadre de la réalisation de mes US personnelles, j'ai utilisé différentes ressources afin de comprendre les technologies nécessaires et de résoudre les problèmes rencontrés.

J'ai notamment consulté :

- La documentation technique du capteur DHT11.
- Les ressources concernant les bibliothèques Python utilisées.
- Des ressources expliquant le fonctionnement du protocole MQTT.

J'ai également utilisé l'intelligence artificielle comme outil d'assistance pour :

- Comprendre certaines parties techniques de mes US personnelles.
- Obtenir des explications sur les bibliothèques Python.
- Mieux comprendre le fonctionnement de MQTT.
- Rechercher des solutions aux erreurs rencontrées.
- Identifier des pistes d'amélioration de mon programme.

Les solutions proposées ont ensuite été confrontées à mes essais pratiques sur le matériel.

Malgré cette assistance, certains problèmes techniques n'ont pas pu être résolus dans le temps disponible.

---

## 11. Rappel des consignes

* **intéressantes**, c'est-à-dire qui fait intervenir des compétences pertinentes  
* pas trop courtes. (Même si en tant qu'US ce ne doit pas être trop gros.)  
* décrites et implémentées par un seul étudiant, pour permettre de valider ses compétences (ce n'est pas scrum)  
* relativement prioritaires, pour qu'elle soit réalisée tôt dans le projet  
* pour lesquelles l'analyse et le testing seront particulièrement vérifiés  
* pour lesquelles vous réaliserez une vidéo individuelle simple de présentation complète (max 10 min)  

(Si votre US est trop petite, possibilité de de combiner 2 US pour avoir un résultat intéressant.)  

(Si votre projet comporte plutôt des tâches techniques intéressantes, possible de partir là-dessus, à valider.)  

---
