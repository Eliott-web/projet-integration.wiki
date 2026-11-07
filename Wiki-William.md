# Fiche perso William Stevant
## US Perso : 
J'ai choisi de faire la gestion des fenêtres, ce qui regroupe 2 US très similaires : 
- Gerer l'ouverture des fenêtres [#18](http://github.com/Eliott-web/projet-integration/issues/18)
- Gerer la fermeture des fenêtres [#25](https://github.com/Eliott-web/projet-integration/issues/25)

L'aération de la serre est une chose très importante pour le projet. Durant le planning poker, nous y avons donc mis une importance de 110, mais après la réunion avec le client [du 21/10](https://github.com/Eliott-web/projet-integration/wiki/Wiki_universel#r%C3%A9union-du-mercredi-2110), il nous a prévenu que réguler le taux d'humidité et la température était essentiel pour la santé des plantes.

### Les différents domaines des US : 
Ces US nécessite de l'électronique pour l'utilisation des moteurs.  
On doit aussi pouvoir utiliser MQTT pour faire le lien entre le backend et le Raspberry.  

***

## Analyse : 
En tant qu'utilisateur, j'ai besoin de pouvoir ouvrir et fermer la fenêtre à distance.  
En tant qu'utilisateur, j'ai besoin que la fenêtre s'ouvre automatiquement quand un seuil d'humidité ou de température est dépassé.  
En tant qu'utilisateur, j'ai besoin que la fenêtre s'ouvre la nuit et se referme le jour si les conditions le permettent.

***

## Timing : 
À cause d'un grand manque d'organisation du groupe, nous avons réellement commencé le travail qu'au 2ème sprint.  
J'ai donc commencé la réalisation de ces US qu'au début du 3ème sprint.

Grâce aux vacances au milieu du sprint, le plus gros du travail réalisé se fut à ce moment-là. J'ai donc pu faire les dernières finalisations à la fin du sprint 3.

***

## Etapes réalisées : 
En premier lieu, je me suis renseigné sur les servomoteurs. Énormément de sources étaient pour du micropython et non du python basique. Une fois trouvée une doc utilisable, j'ai réalisé le branchement de la doc et j'ai commencé à faire des tests pour voir ce que je pouvais faire avec.  
<img width="476" height="317" alt="image" src="https://github.com/user-attachments/assets/bf6263b7-7e02-49cc-853e-297948c197ee" />

Après m'être familiarisé avec le servomoteur, j'ai commencé à rédiger un code pour que le moteur prenne un angle qui sera l'angle pour la fenêtre ouverte et un autre pour quand la fenêtre sera fermée. Le code d'origine fonctionnait de manière manuelle en appelant une fonction dans le code, pour changer l'état il fallait donc appeler d'autres fonctions.

### [V1 du code](https://github.com/Eliott-web/projet-integration/commit/aa503d04249db5fa79fcd8d0b8201df78dd31a82) : 
```python
import RPi.GPIO as GPIO
from time import sleep

servoPIN = 18
GPIO.setmode(GPIO.BCM)
GPIO.setup(servoPIN, GPIO.OUT)

p = GPIO.PWM(servoPIN, 50) 
p.start(12) 

def open():
  p.ChangeDutyCycle(6)
  sleep(1)

def close():
  p.ChangeDutyCycle(12)
  sleep(1)

open()
close()
```

### MQTT : 
Par après, j'ai dû améliorer le code pour pouvoir changer l'état de la fenêtre sans devoir modifier le code. Je me suis donc concentré avec le reste de l'équipe pour trouver une technologie qui pourrait nous permettre facilement de communiquer entre le back-end de notre site et le Raspberry Pi Zéro. Nous en avons conclu que la meilleure des choses à faire était d'utiliser MQTT avec Mosquitto car c'est ce que nous avons appris en cours.

Je me suis donc lancé dans la configuration de Mosquitto sur le Raspberry Pi Zéro en faisant les fichiers de configurations, en créant un topic (`projet/serre/fenêtre`) et un User pour les moteurs des fenêtres, ...
```conf
listener 1883

allow_anonymous false

password_file /etc/mosquitto/passwd
```

### [V2 du code](https://github.com/Eliott-web/projet-integration/commit/a9f88c8c36c984bcaaab997ec8439e077db82237)
Après avoir fini la configuration de Mosquitto, j'ai dû modifier mon code pour pouvoir intégrer MQTT à celui-ci.
```python
...
# MQTT
BROKER = "localhost"
PORT = 1883
USERNAME = "fenetre"
PASSWORD = 
TOPIC = "projet/serre/fenetre"

def on_connect(client, userdata, flags, reason_code, properties):
  print(f"Connecttion avec code {reason_code}")
  client.subscribe(TOPIC)
  print("abonnement au topic reussi")

def on_message(client, userdata, msg):
  commande = msg.payload.decode("utf-8")
  print(commande)
  if commande == "open" :
    open()

  elif commande == "close" :
    close()

  else :
    print("ERREUR pas la bonne commande")

# client mqtt
mqttc = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)
mqttc.username_pw_set(USERNAME, PASSWORD)
mqttc.on_connect = on_connect
mqttc.on_message = on_message

# code
try:
  print("connection au broker")
  mqttc.connect(BROKER, PORT, 60)
  mqttc.loop_forever()
...
```

Après quelques tentatives et ajustements, j'ai réussi à envoyer des requêtes au Raspberry depuis mon ordinateur pour ouvrir la fenêtre.

### [V3 du code](https://github.com/Eliott-web/projet-integration/commit/8b79b50a7c0dc2c96d6e847739d50aed61005565)
Pour simplifier le choix de l'angle à effectuer, j'ai décidé de rajouter une fonction qui convertirait directement le `DutyCycles` en degrés.
```python
def angle_to_percent (angle) :
  if angle > 180 or angle < 0 :
    return False

  start = 2.5
  end = 12.5
  ratio = (end - start)/180 #Calcul ratio from angle to percent

  angle_as_percent = angle * ratio

  return start + angle_as_percent
```

***

## Problèmes rencontrés : 
J'ai été confronté à beaucoup de bugs durant le développement de la V1, ce qui m'a forcé à réaliser énormément de tests avant de commencer réellement le développement du code.  

Par après, quand j'ai dû me lancer dans ma configuration du MQTT, j'ai encore été confronté à beaucoup de problèmes. J'ai été contraint de réapprendre ce que je croyais déjà comprendre de Mosquitto.  

Pour la V2 du programme, j'ai dû y intégrer MQTT. À nouveau, tout n'a pas fonctionné du premier coup. je me suis donc aidé de plusieurs sources mais qui n'utilisaient pas les mêmes méthodes, ce qui m'a valu pas mal d'erreurs et de temps à troubleshooter les problèmes.  

De plus, après l'utilisation de MQTT dans le code, le servomoteur a commencé à avoir des spasmes quand il attendait de recevoir des commandes.  
Malheureusement, je n'ai pas encore trouvé de solutions, mais j'ai des pistes à explorer. Par problème de temps, j'ai préféré laisser ce petit problème pour consacrer plus de temps aux autres US et TT du projet.

***

## Temps : 
L'estimation du temps à l'origine était de 5h pour l'ouverture et la fermeture des fenêtres. Cependant, on n'avait pas pris en compte la mise en place de MQTT.

Pour la réalisation du code, j'en ai eu pour 5h et la mise en place du MQTT m'aura pris 1h30. Pour faire fonctionner le MQTT avec le code python, ça m'aura pris environ 2h.

Donc la réalisation complète de mon US m'aura pris 8h30, donc 3h30 de plus que l'estimation de départ (5 h). 

***

## Vidéo : 
[Voir channel](https://teams.cloud.microsoft/l/channel/19%3A9PFCFFKL31zpuVUBXu8A2JhTgsaLssBIgqBe8loz0gA1%40thread.tacv2/[G4-Serre](https://teams.cloud.microsoft/l/channel/19%3A9PFCFFKL31zpuVUBXu8A2JhTgsaLssBIgqBe8loz0gA1%40thread.tacv2/G4-Serre?groupId=8c46ef1b-6d98-4b65-9616-2cca822029c4&tenantId=21936fc0-be19-4e1b-ad89-4def5c23b4cb&ngc=true)?groupId=8c46ef1b-6d98-4b65-9616-2cca822029c4&tenantId=21936fc0-be19-4e1b-ad89-4def5c23b4cb&ngc=true) privé du groupe 4
* `0:00` : démo de la US 
* `0:27` : le backlog 
* `1:27` : les tâches de la US dans le gestionnaire de tâches 
* `2:05` : les commits liés à la US 
* `2:47` : Une explication technique détaillée du fonctionnement de la US 
* `6:15` : ce qui a été mis en place pour tester

***

## Utilisation des sources et de l'IA : 
Pour mon US perso, j'ai essayé de me renseigner le plus possible sur internet et d'éviter d'utiliser l'IA. Mais pour m'aider dans les tâches de troubleshooting et la configuration de MQTT, je me suis aidé de l'IA tout en cherchant aussi par moi-même des solutions à mes problèmes.

Et concernant la rédaction de mon rapport, je me suis contenté de passer mon texte dans reverso pour m'assurer d'avoir un rapport sans fautes.

### Sources : 
- [datasheet](https://www.alldatasheet.com/datasheet-pdf/view/1131873/ETC2/MG996R.html) d'un moteur proche de celui utilisé (je ne trouvais pas la bonne datasheet)  
- [site](https://raspberry-pi.fr/servomoteur-raspberry-pi/) de raspbery pi pour utiliser les servomoteur  
- [site](https://raspberrypi-tutorials.fr/controle-du-servo-moteur-de-raspberry-pi/) tutoriel pour utiliser les servomoteur sur raspberry  
- [Tutoriel](https://mschoeffler.com/2021/07/17/arduino-tutorial-mg-996r-servo-motor/) pour utiliser des servomoteur sur arduino (*tres peux utilisable car mauvais langage*)  
- [Doc](https://pypi.org/project/paho-mqtt/) de la librerie python pour utiliser MQTT  
- [Doc](https://forums.raspberrypi.com/viewtopic.php?t=331096) pour utilisé Mosquitto MQTT sur raspberry  

***

***

***

## Consigne
* **intéressantes**, c'est-à-dire qui fait intervenir des compétences pertinentes  
* pas trop courtes. (Même si en tant qu'US ce ne doit pas être trop gros.)  
* décrites et implémentées par un seul étudiant, pour permettre de valider ses compétences (ce n'est pas scrum)  
* relativement prioritaires, pour qu'elle soit réalisée tôt dans le projet  
* pour lesquelles l'analyse et le testing seront particulièrement vérifiés  
* pour lesquelles vous réaliserez une vidéo individuelle simple de présentation complète (max 10 min)  
(Si votre US est trop petite, possibilité de de combiner 2 US pour avoir un résultat intéressant.)  
(Si votre projet comporte plutôt des tâches techniques intéressantes, possible de partir là-dessus, à valider.)  

***
