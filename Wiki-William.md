# Fiche perso William Stevant
## US Perso : 
j'ai choisi de faire la gestion des fenêtres, ce qui regroupe 2 US tes similaires : 
- Gerer l'ouverture des fenêtres #18
- Gerer la fermeture des fenêtres #25

## timing : 
a cause d'un grand manque d'organisation du groupe, nous avons réelement commencer le travail qu'au 2eme sprint.  
j'ai donc commencer la réalisation de ces US qu'au début du 3eme sprint.

## Etapes réalisé : 
En premier lieu, je me suis renseigné sur les servomoteur. énormément de sources était pour du micropython et non du python basique. une fois trouvé une doc utilisable, j'ai réalisé le branchemant de la doc et< j'ai commencé a faire des testes pour voir ce que je pouvais faire avec.  
<img width="476" height="317" alt="image" src="https://github.com/user-attachments/assets/bf6263b7-7e02-49cc-853e-297948c197ee" />

apres m'être familiarisé avec le servo moteur, j'ai commencer a rédigé un code pour que le moteur prenne un angle qui sera l'angle pour la fenetre ouverte et un autre pour quand la fenetre sera fermé. le code d'origine fonctionnais de maniere manuelle en appelant une fonction dans le code, pour changer l'état il fallait donc appeler l'autres fonctions.

### [V1 du code](https://github.com/Eliott-web/projet-integration/commit/aa503d04249db5fa79fcd8d0b8201df78dd31a82) : 
```python
import RPi.GPIO as GPIO
from time import sleep

servoPIN = 18
GPIO.setmode(GPIO.BCM)
GPIO.setup(servoPIN, GPIO.OUT)

p = GPIO.PWM(servoPIN, 50) # GPIO 17 for PWM with 50Hz
p.start(12) # Initialization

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
par apres, j'ai du amélioré le code pour pouvoir changer l'état de la fenêtre sans devoir modifié le code. Je me suis donc conserté avec le reste de l'équipe pour trouvé une technologie qui pourrais nous permettre facilement de communiquer entre le back-end de notre site et le Raspberry Pi Zéro. nous en avons conclus que la meilleur des choses a faire était d'utiliser MQTT avec Mosquitto car c'est ce que nous avons appris en cours.

je me suis donc lancer dans la configuration de Mosquitto sur le raspberry Pi Zéro en faisant les fichiers de configurations, en créant un topic (`projet/serre/fenetre`) et un User pour les moteur des fenêtres, ...
```conf
listener 1883

allow_anonymous false

password_file /etc/mosquitto/passwd
```

### [V2 du code](https://github.com/Eliott-web/projet-integration/commit/a9f88c8c36c984bcaaab997ec8439e077db82237)
apres avoir fini la configuration de Mosquitto, j'ai du modifié mon code pour pouvoir intégrer MQTT a celui-ci.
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

après quelques tentatives et ajustement, j'ai réussi a envoyer des requêtes au Raspberry depuis mon ordinateur pour ouvrir la fenêtre.

### [V3 du code](url)
pour symplifier le choix de l'angle a effectué, j'ai décidé de rajouter une fonction qui convertirais directement le `DutyCycles` en degrées.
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

### Fixage sur la serre.
Maintenant que tout est prêt, il ne me reste plus qu'a imprimer un support pour le moteur qui lui permettrai de se fixer a la serre et donc d'ouvrir les fenêtre sans bougé.

## Problème rencontré : 
j'ai été confronté a beaucoup de bugs durant le développement de la V1 ce qui m'a forcé a réalisé énormément de teste avant de commencer réellement le développement du code.  

par apres, quand j'ai du me lancer dans ma configuration du MQTT, j'ai encore été confronté a beaucoup de problèmes. j'ai été contraint de réapprendre ce que je croyais déjà comprendre de Mosquitto.  

pour la V2 du programme, j'ai du y intégrer MQTT. a nouveau, tout n'a pas fonctionné du premier coup. je me suis donc aidé de plusieurs sources mais qui n'utilisait pas les même méthode, ce qui m'a value pas mal d'erreur et de temps a troubleshooter les problèmes. ***de plus, apres l'utilisation de MQTT dans le code, le servomoteur a commencer a avoir des spasmes quand il attendais de recevoir des commandes.*** 

***et pour finir, j'ai du me lancer dans l'impression 3D, auquel je n'avais jamais touché avant. J'ai donc du consacré un temps considérable a apprendre la modélisation 3D et a prendre en main les outils de modélisation.***

## Utilisation des sources et de l'IA : 
Pour mon US perso, j'ai essayer de me renseigner le plus possible sur internet et d'évité d'utiliser l'IA. Mais pour m'aider dans les taches de troubleshooting et la configuration de MQTT, je me suis aider de l'IA tout en cherchant aussi par moi même des solutions a mes probleme.

[datasheet](https://www.alldatasheet.com/datasheet-pdf/view/1131873/ETC2/MG996R.html) d'un moteur proche de celui utilisé (je ne trouvais pas la bonne datasheet)
[site](https://raspberry-pi.fr/servomoteur-raspberry-pi/) de raspbery pi pour utiliser les servomoteur
[site](https://raspberrypi-tutorials.fr/controle-du-servo-moteur-de-raspberry-pi/) tutoriel pour utiliser les servomoteur sur raspberry
[Tutoriel](https://mschoeffler.com/2021/07/17/arduino-tutorial-mg-996r-servo-motor/) pour utiliser des servomoteur sur arduino (*tres peux utilisable car mauvais langage*)
[Doc](https://pypi.org/project/paho-mqtt/) de la librerie python pour utiliser MQTT
[Doc](https://forums.raspberrypi.com/viewtopic.php?t=331096) pour utilisé Mosquitto MQTT sur raspberry

***

* **intéressantes**, c'est-à-dire qui fait intervenir des compétences pertinentes  
* pas trop courtes. (Même si en tant qu'US ce ne doit pas être trop gros.)  
* décrites et implémentées par un seul étudiant, pour permettre de valider ses compétences (ce n'est pas scrum)  
* relativement prioritaires, pour qu'elle soit réalisée tôt dans le projet  
* pour lesquelles l'analyse et le testing seront particulièrement vérifiés  
* pour lesquelles vous réaliserez une vidéo individuelle simple de présentation complète (max 10 min)  
(Si votre US est trop petite, possibilité de de combiner 2 US pour avoir un résultat intéressant.)  
(Si votre projet comporte plutôt des tâches techniques intéressantes, possible de partir là-dessus, à valider.)  
