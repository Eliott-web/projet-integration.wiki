## US Perso :
J'ai choisi de faire la gestion de la pompe, ce qui regroupe 2 US très similaires :
- Gérer l'allumage de la pompe [#26](https://github.com/Eliott-web/projet-integration/issues/26)
- Gérer le changement de sens de la pompe [#27](https://github.com/Eliott-web/projet-integration/issues/27)
- Utilisation Manuelle de la pompe [#43](https://github.com/Eliott-web/projet-integration/issues/43)

La pompe est l'élément central de la serre (à l'exception des plantes bien entendu). Elle sert à arroser l'ensemble des plantes par le biais d'un bac, avec un type d'arrosage similaire à celui des pouponnières à plantes de l'UCL.
 
Cet arrosage est dit « en marée » : il s'effectue en remplissant, puis en vidant un bac d'arrosage dans lequel reposent les pots des plantes, percés à leur base. L'eau remonte alors par capillarité dans les pots. Cette technique a l'avantage de ne pas noyer les plantes en submergeant brusquement les racines, et d'éviter de mouiller la partie supérieure des plantes.

J'ai visité les serres de l'UCL avec William Stevant, et l'une de leurs pouponnières avait un système de bac et d'arrosage en marée similaire.
 
Pour notre projet, la pompe fonctionnera dans un sens pour remplir le bac, puis **à l'envers** pour enlever le trop-plein d'eau après un certain temps (2 à 3 h).

### Les différents domaines des US :
Ces US nécessitent de l'électronique pour l'utilisation du moteur (pont en H, alimentation séparée).
Elles nécessitent aussi de la programmation Python sur le Raspberry Pi pour piloter les broches GPIO.

## Analyse :
Annotation de l'US : *actionner la pompe via un microcontrôleur.*
 
En tant qu'utilisateur, j'ai besoin de pouvoir allumer la pompe pour remplir le bac d'arrosage.
En tant qu'utilisateur, j'ai besoin que la pompe puisse tourner dans l'autre sens pour vider le bac après un certain temps (2 à 3 h).

### Choix du matériel
- **Moteur** : pompe à moteur DC 12 V.
- **Driver** : module **PmodHB5** (pont en H). Il se commande avec 2 signaux logiques :
  - **DIR** : sens de rotation
  - **EN** : marche / arrêt (accepte aussi un signal PWM pour régler la vitesse)
  - Les sorties SA / SB (retour d'encodeur) ne sont pas utilisées ici.
- **Commande** : Raspberry Pi Zero W. Ses GPIO sont en 3,3 V, comme le PmodHB5, donc aucune adaptation de niveau n'est nécessaire (les GPIO du Pi ne supportent pas le 5 V).
- **Alimentation** : le moteur (12 V) est alimenté par une alimentation séparée, avec une masse commune avec le Pi. Le Pi n'alimente jamais le moteur. Le courant de démarrage de la pompe doit rester sous la limite du module (2 A).

### Câblage
 
| Raspberry Pi Zero W | PmodHB5 |
|---|---|
| Pin 11 (GPIO17) | Pin 1 (DIR) |
| Pin 12 (GPIO18) | Pin 2 (EN) |
| Pin 9 (GND) | Pin 5 (GND) |
| Pin 1 (3,3 V) | Pin 6 (VCC) |
 
- Alimentation 12 V sur le bornier d'alimentation moteur du Pmod, masse reliée à celle du Pi.
- Pompe sur le bornier moteur.
- Pour les tests, un bouton poussoir est branché entre GPIO27 (pin 13) et GND (pin 14), avec la résistance de pull-up interne.
# circuit activation de pompe:
<img width="975" height="615" alt="image" src="https://github.com/user-attachments/assets/9aef44c4-b768-44de-a4c5-a4624aef2bb4" />


# Temps:
Total: 7h

J'ai d'abord essayé de faire changer de sens le moteur avec les transistors les test (non concluent) m'ont pris environt 2h
Je me suis rappelé de mon projet au hackathon qui utilisant un pont en H, j'ai récupéré celui de mon projet et ait modifié mon code et schéma de circuit ce qui ma prit environ 2h.
J'ai troubleshoot mon circuit et mon code pendant 3h avant de d'arriver à la conclusion que le controleur de circuit était cassé.
Au final je me suis rabattu sur une solution manuelle avec un switch car le pcb controlleur de moteur est cassé.