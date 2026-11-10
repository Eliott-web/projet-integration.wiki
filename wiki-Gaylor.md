# [Création du schéma de la base de donnée + implémentation]

> **Statut :** Validé/en cours  
> **Auteur(s) :** Gaylor  
> **Dernière mise à jour :** 09/11/26  

---

## 1. Vue d'Ensemble & Contexte

* **Problème résolu :** Centraliser et structurer l'ensemble des données de la serre connectée (serres, plantes, capteurs de température/humidité, pompes et gestion des stocks d'eau) pour permettre leur persistance et leur suivi.
* **Objectif :** Créer et configurer une base de données PostgreSQL sur Supabase et implémenter les modèles et relations Sequelize côté Node.js.
Supabase / PostgreSQL : stockage des données.

L'architecture repose sur plusieurs éléments complémentaires :
- Supabase / PostgreSQL : stockage des données.
- Sequelize : communication entre le backend et la base de données.
- Migrations : création et évolution de la structure de la base.
- Modèles : représentation des tables dans le code.
- Associations : définition des relations entre les tables.
- MVC et Repository Pattern : organisation du backend et séparation des responsabilités.
---

## 2. Architecture & Modèle de Données

### 2.1 Schéma Entité-Association
<img width="820" height="659" alt="image" src="https://github.com/user-attachments/assets/38c0feef-6468-4f57-afb6-03cd7f4b68a4" />

### 2.2 Schéma Relationnel
<img width="1132" height="618" alt="image" src="https://github.com/user-attachments/assets/a70fdb5e-8d71-4283-b2ef-fad8d09991a2" />

## 3. Détail technique

### 3.1 Connexion à la base de données
Les informations de connexion sont stockées dans le fichier `.env`, situé à la racine du projet :

```env
DB_NAME=nom_de_la_base
DB_USER=utilisateur
DB_PASSWORD=mot_de_passe
DB_HOST=adresse_du_serveur
DB_PORT=5432
```

Ces variables permettent de ne pas inscrire les identifiants directement dans le code source. Le fichier .env doit rester privé et ne jamais être envoyé sur GitHub.

Le fichier ```server/src/config/database.ts``` utilise Sequelize pour établir la connexion avec PostgreSQL. Il applique le principe du Singleton, qui permet de créer une seule instance Sequelize réutilisée dans tout le backend.

Dans server.ts, la méthode suivante vérifie que la connexion fonctionne :
```await sequelize.authenticate();```


Si la connexion réussit, le serveur démarre. Sinon, une erreur est affichée.
### 3.2 Gestion de la base avec les migrations
Les migrations permettent de créer et de modifier la structure de la base de données sans devoir intervenir manuellement dans Supabase.

Chaque migration est un fichier contenant deux fonctions :
Fonction	Rôle
up()	Applique une modification à la base
down()	Annule cette modification

Le projet utilise Sequelize CLI pour gérer ces migrations.

```bash
Commande	Fonction
npm run db:migrate:status	# Consulte l'état des migrations
npm run db:migrate	        # Exécute les migrations en attente
npm run db:migrate:undo	    # Annule la dernière migration
```

Sequelize utilise également une table appelée SequelizeMeta pour enregistrer les migrations déjà exécutées et éviter de les appliquer plusieurs fois.

### 3.3 Architecture MVC et Repository Pattern
Le backend utilise le modèle MVC (Model-View-Controller), complété par le Repository Pattern, afin de séparer les responsabilités.

- Route	: Définit les URL de l'API

- Controller : Reçoit les requêtes HTTP et renvoie les réponses
Service	Contient la logique métier

- Repository : Effectue les opérations sur la base de données

- Model : Représente les tables via Sequelize

Exemple : récupération des capteurs
Repository — capteurRepository.ts
```typescript
import Capteur from '../tables/capteur';

class CapteurRepository {
    async findAll() {
        return await Capteur.findAll();
    }
}

export default new CapteurRepository();
```


Le Repository interroge la base via le modèle Sequelize.

Service — capteurService.ts
```typescript
import capteurRepository from '../repositories/capteurRepository';

class CapteurService {
    async getAllCapteurs() {
        return await capteurRepository.findAll();
    }
}

export default new CapteurService();
```

Le Service appelle le Repository et gère la logique métier.

Controller — capteurController.ts
```typescript
import { Request, Response } from 'express';
import capteurService from '../services/capteurService';

class CapteurController {
    async getAll(_request: Request, response: Response) {
        try {
            const capteurs = await capteurService.getAllCapteurs();
            response.json(capteurs);
        } catch (error) {
            console.error(error);
            response.status(500).json({
                message: 'Erreur lors de la récupération des capteurs'
            });
        }
    }
}

export default new CapteurController();
```

Le Controller récupère les résultats du Service et les renvoie au client au format JSON.

Route — capteurRoutes.ts
```typescript
import { Router } from 'express';
import capteurController from '../controllers/capteurController';

const router = Router();

router.get('/', (request, response) =>
    capteurController.getAll(request, response)
);

export default router;
```


La route associe une URL à une méthode du Controller.
### 3.4 Fonctionnement global d'une requête
Lorsqu'un utilisateur souhaite afficher les capteurs, le frontend envoie une requête HTTP :
GET http://localhost:3000/api/capteurs


Le traitement suit ce chemin :
1. Frontend : demande les capteurs.
2. Route : identifie l'URL demandée.
3. Controller : reçoit la requête HTTP.
4. Service : applique la logique métier.
5. Repository : interroge le modèle Sequelize.
6. PostgreSQL : retourne les données.
7. Frontend : reçoit la réponse JSON et affiche les résultats.
Exemple de réponse :
```
[
    {
        "IdCapteur": 1,
        "Description": "Capteur humidité serre 1"
    },
    {
        "IdCapteur": 2,
        "Description": "Capteur température serre 1"
    }
]
```

### 3.5 Démarrage du serveur et tests
Fichier server.ts
Le fichier server.ts est le point d'entrée du backend. Il permet de :
- Charger les modèles et les associations.
- Initialiser Express.
- Enregistrer les routes.
- Vérifier la connexion à PostgreSQL.
- Démarrer le serveur.
Les migrations restent indépendantes de cette étape : démarrer le serveur ne crée pas les tables.
Tests
Les tests permettent de vérifier le bon fonctionnement des différentes couches :
- Tests unitaires : vérifient une partie isolée du code, souvent avec des mocks.
- Tests d'intégration : vérifient le fonctionnement de plusieurs composants ensemble, éventuellement avec une vraie connexion à PostgreSQL.
Pour lancer les tests depuis la racine du projet :
npm test -- --runInBand

### 3.6 Résumé
Le fonctionnement général repose sur une séparation claire des responsabilités :
- Les migrations gèrent la structure de la base de données.
- Sequelize et les modèles permettent au backend d'accéder aux données.
- Les associations définissent les relations entre les tables.
- Le Repository effectue les requêtes à la base.
- Le Service gère la logique métier.
- Le Controller et les Routes gèrent les échanges HTTP.
- Le serveur Express initialise l'ensemble et expose l'API.
Cette organisation facilite la maintenance, les tests et l'ajout de nouvelles fonctionnalités sans mélanger l'accès aux données, la logique métier et les échanges avec le frontend.



