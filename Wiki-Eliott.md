# Fiche perso Eliott Sauvenière
## US Perso : 
J'ai choisi de faire la récupération et l'affichage de la température : 
- Gerer la récupération de la température [#16](https://github.com/Eliott-web/projet-integration/issues/16)
- Gerer l'affichage de la température [#21](https://github.com/Eliott-web/projet-integration/issues/21)


### Les différents domaines des US : 
Ces US nécessite de l'électronique pour l'utilisation du capteur DHT11.  
Il y a aussi le lien entre les données récupérées par le raspberry et le frontend.  

***

## Analyse : 
En tant que développeur, je voudrais pouvoir récupérer la température de la serre.
En tant qu'utilisateur, je veux pouvoir voir la température

***

## Timing : 
À cause d'un problème d'organisation de notre groupe, j'ai commencé à faire mon US perso fin du sprint 2, début du sprint 3.


***

## Etapes réalisées : 
Pour commencer, j'ai chercher la datasheet du capteur `DHT11` pour savoir les branchements.   
<img width="333" height="600" alt="image" src="https://github.com/user-attachments/assets/3f120da6-96e1-4fe7-9da9-ed6f9b00284c" />

Par la suite j'ai commencé à vouloir récupérer 1 température

### [Premier code :](https://github.com/Eliott-web/projet-integration/commit/814c3ff9b54570ff7191e15c630cdc67fd4f8a6b) 
Ici, j'ai essayé de récupérer une température. Mais je me suis rendu compte que la libraire adafruit_dht ne fonctionnait pas avec la version du raspberry.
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


### [Deuxième code :](https://github.com/Eliott-web/projet-integration/commit/ae2825270516631586c36629e04bde53fc5914a3)
Pour la deuxième version du code, j'ai changé de libraire et j'ai utilisé RPi.GPIO. Là j'ai pu avoir des résultat et j'ai pu récupérer mes première température en boucle. Dans le code j'ai aussi cacher les messages d'erreur.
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


***

## Problèmes rencontrés : 
J'ai du apprendre le MQTT car j'avais du mal à l'utiliser et puis le 2ème problème rencontré est que le raspberry et le capteur DHT11 ne fonctionnait plus donc je n'ai pas pu finir mon US perso

***

## Temps : 
J'ai bossé 2h sur le code python et le fonctionnement du raspberry ensuit pour la page web et la finalisation du code python avec MQTT j'ai travaillé pendant 3h.

***

## Vidéo : 
[Vidéo US perso](https://ephec.sharepoint.com/sites/2026T3042Projetdintgration-G4-Serre/_layouts/15/stream.aspx?id=%2Fsites%2F2026T3042Projetdintgration%2DG4%2DSerre%2FDocuments%20partages%2FUS%5Fperso%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2Ed3a9bb56%2D5a03%2D4ae4%2Da99b%2Da678a082c3ef)

***

## Utilisation des sources et de l'IA : 
J'ai utilisé l'IA pour me renseigné sur certaine partie de mon US perso et pour essayer de regler des problèmes même si certains n'ont pas pu être débloqué.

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
