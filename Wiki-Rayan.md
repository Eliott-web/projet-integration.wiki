# Fiche personnelle – Rayan Kinet

## US perso : Récupération et affichage de l'humidité

Pour mon travail personnel dans le cadre du projet d'intégration, j'ai choisi de m'occuper de la récupération et de l'affichage du taux d'humidité de notre serre connectée.

Cette partie regroupe deux fonctionnalités essentielles au bon fonctionnement du projet :

- Récupérer le taux d'humidité à l'aide d'un capteur connecté au Raspberry Pi.
- Afficher les données récupérées sur l'interface web afin que l'utilisateur puisse suivre l'humidité de la serre.

L'humidité est un facteur important pour la santé des plantes. Il est donc nécessaire de pouvoir surveiller régulièrement cette valeur afin de connaître les conditions présentes dans la serre.

### Les différents domaines des US

Ces fonctionnalités font intervenir plusieurs domaines informatiques et techniques :

- **Électronique :** utilisation et branchement d'un capteur DHT11 permettant de mesurer le taux d'humidité.
- **Python :** programmation du Raspberry Pi afin de récupérer les données du capteur.
- **MQTT :** utilisation du protocole MQTT pour transmettre les mesures du Raspberry Pi vers le reste du système.
- **Backend :** récupération et mise à disposition des données pour le frontend.
- **Frontend :** développement d'une interface permettant d'afficher les mesures d'humidité à l'utilisateur.

***

## Analyse

En tant qu'utilisateur, j'ai besoin de pouvoir consulter le taux d'humidité actuel de la serre afin de connaître les conditions dans lesquelles se trouvent les plantes.

En tant qu'utilisateur, j'ai besoin que les mesures d'humidité soient récupérées automatiquement par le système, sans devoir intervenir manuellement.

En tant qu'utilisateur, j'ai besoin de pouvoir consulter les dernières mesures reçues afin de suivre l'évolution de l'humidité dans la serre.

Pour répondre à ces besoins, j'ai travaillé sur deux parties complémentaires : la récupération des données physiques grâce au capteur et leur affichage sur le site web.

***

## Timing

Le développement de cette fonctionnalité s'est déroulé en plusieurs étapes.

J'ai d'abord commencé par travailler sur la récupération des données du capteur DHT11 à l'aide de Python sur le Raspberry Pi.

Ensuite, je me suis occupé de la communication MQTT afin de pouvoir transmettre les mesures récupérées.

Enfin, j'ai développé la page dédiée à l'humidité sur le frontend. Cette page permet d'afficher la dernière mesure reçue, l'état de la connexion ainsi qu'un historique des dernières valeurs.

Le travail a donc nécessité de passer par plusieurs technologies différentes et de faire communiquer les différentes parties du projet entre elles.

***

## Étapes réalisées

### 1. Récupération de l'humidité avec Python

Dans un premier temps, je me suis concentré sur la récupération des données du capteur d'humidité.

Pour cela, j'ai utilisé un capteur DHT11 branché sur le Raspberry Pi. J'ai utilisé Python avec les bibliothèques `adafruit_dht` et `board` afin de pouvoir communiquer avec le capteur.

Le programme commence par initialiser le capteur sur la broche D4 du Raspberry Pi.

Ensuite, une boucle permet de récupérer régulièrement le taux d'humidité. La mesure est effectuée toutes les trois secondes.

J'ai également ajouté une gestion des erreurs `RuntimeError`, car le capteur DHT11 peut parfois rencontrer des erreurs de lecture. Cela permet au programme de continuer à fonctionner plutôt que de s'arrêter à la première erreur.

### 2. Transmission des données avec MQTT

Une fois la récupération des données fonctionnelle, j'ai intégré MQTT afin de transmettre les mesures au reste du système.

Nous utilisons Mosquitto comme broker MQTT sur le Raspberry Pi.

Pour cette fonctionnalité, j'ai utilisé les paramètres suivants :

- Broker : localhost
- Port : 1883
- Utilisateur : fenetre
- Topic : `projet/serre/humidite`

Le programme se connecte au broker à l'aide d'un nom d'utilisateur et d'un mot de passe.

À chaque nouvelle lecture du capteur, la valeur de l'humidité est publiée sur le topic MQTT sous forme de texte, avec une précision d'une décimale.

Par exemple, une mesure de 65,4 % est publiée sous la forme `65.4`.

J'ai également utilisé `loop_start()` afin de permettre au client MQTT de gérer sa communication en arrière-plan pendant que le programme continue de récupérer les mesures du capteur.

Voici une partie importante du code réalisé :

```python
while True:
    try:
        humidite = dht_device.humidity

        if humidite is not None:
            mqttc.publish(TOPIC, f"{humidite:.1f}", qos=1)
            print(f"Humidité publiée : {humidite:.1f} %")

    except RuntimeError:
        pass

    time.sleep(3)
```

Cette partie permet donc de récupérer l'humidité et de publier automatiquement la mesure sur MQTT toutes les trois secondes.

### 3. Développement de la page Humidité

Après avoir travaillé sur la récupération des données, je me suis occupé de leur affichage sur le frontend.

J'ai développé une page React en TypeScript permettant à l'utilisateur de consulter les informations relatives à l'humidité de la serre.

Cette page comporte plusieurs éléments :

- **Mesure actuelle :** affichage du dernier taux d'humidité reçu en pourcentage.
- **Barre de progression :** représentation visuelle du taux d'humidité sur une échelle de 0 à 100 %.
- **État du capteur :** indication de l'état de la communication avec le serveur.
- **Dernière mesure :** affichage de l'heure à laquelle la mesure a été reçue.
- **Historique :** représentation graphique des douze dernières mesures reçues.

Pour récupérer les informations, j'utilise une requête HTTP vers l'API du backend :

```typescript
const response = await fetch(`${apiBaseUrl}/api/humidite`, {
    headers: { Accept: "application/json" },
});
```

Cette requête permet de récupérer les données mises à disposition par le backend.

J'ai également mis en place une actualisation automatique toutes les cinq secondes grâce à `setInterval()`. L'utilisateur peut aussi forcer une actualisation avec le bouton prévu à cet effet.

### 4. Gestion des états de connexion

Je ne voulais pas que la page affiche simplement une valeur sans donner d'informations sur l'état du système.

J'ai donc créé plusieurs états de connexion :

- `loading` : la page tente de contacter le serveur.
- `online` : une mesure a été récupérée correctement.
- `waiting` : le serveur répond, mais aucune mesure n'est encore disponible.
- `offline` : une erreur empêche la récupération des données.

Cela permet à l'utilisateur de savoir si le système fonctionne correctement ou s'il rencontre un problème.

J'ai également ajouté plusieurs vérifications pour éviter d'afficher des données incorrectes. Par exemple, la valeur doit être numérique et comprise entre 0 et 100, et la date de réception doit être valide.

### 5. Historique des mesures

Enfin, j'ai ajouté une partie permettant de visualiser l'évolution récente de l'humidité.

À chaque nouvelle mesure reçue, celle-ci est ajoutée à un tableau contenant les douze dernières valeurs.

Ces valeurs sont ensuite représentées sous forme de barres, avec leur pourcentage et leur heure de réception.

Cela permet de ne pas uniquement connaître l'humidité actuelle, mais également d'avoir une idée de son évolution récente.

***

## Problèmes rencontrés

Durant le développement, j'ai dû faire face à plusieurs difficultés liées à la communication entre les différentes parties du projet.

La première difficulté concernait la récupération des données du capteur DHT11. Celui-ci peut parfois renvoyer des erreurs lors de la lecture, ce qui m'a obligé à prévoir une gestion de ces erreurs afin d'éviter l'arrêt du programme.

Une autre difficulté concernait l'utilisation de MQTT. Il fallait comprendre comment configurer le client, se connecter au broker et publier les données sur le bon topic.

J'ai également dû comprendre comment faire le lien entre les données transmises et leur récupération depuis le backend.

Du côté du frontend, j'ai dû gérer plusieurs situations possibles : absence de mesure, erreur de communication avec le serveur ou réception de données invalides.

Enfin, il fallait faire attention à la différence entre les différentes fréquences d'actualisation : le Raspberry Pi publie une nouvelle mesure toutes les trois secondes, tandis que la page web interroge le backend toutes les cinq secondes.

***

## Temps

Le développement de cette US a nécessité plusieurs étapes de travail.

La première partie concernait la récupération de l'humidité avec Python et le capteur DHT11.

La deuxième partie concernait la configuration et l'intégration de MQTT pour transmettre les mesures.

Enfin, j'ai consacré du temps au développement de la page frontend, à l'affichage des valeurs et à la gestion des différents états de connexion.

Le travail ne se limitait donc pas à récupérer une simple valeur : il fallait également assurer sa transmission, son traitement et son affichage sur l'interface web.

***

## Vidéo

Une vidéo de présentation individuelle permettra de montrer le fonctionnement de mon US.

Les différents éléments à présenter sont :

- La récupération de l'humidité par le capteur DHT11.
- La publication des mesures sur le topic MQTT.
- La récupération des données par le backend.
- L'affichage du taux d'humidité sur le site web.
- L'historique des dernières mesures et les différents états de connexion.

***

## Utilisation des sources et de l'IA

Durant le développement de mon US, je me suis aidé de différentes documentations afin de comprendre le fonctionnement du capteur DHT11, des bibliothèques Python et du protocole MQTT.

J'ai également utilisé de l'aide extérieure pour comprendre certains problèmes rencontrés pendant le développement et trouver des solutions.

L'objectif était de comprendre le fonctionnement des différentes technologies utilisées afin de pouvoir les intégrer correctement dans notre projet.

***

## Sources

- Documentation Adafruit DHT : https://docs.circuitpython.org/projects/dht/en/latest/
- Documentation officielle React : https://react.dev/
- Documentation officielle TypeScript : https://www.typescriptlang.org/docs/
- Documentation MQTT : https://mqtt.org/