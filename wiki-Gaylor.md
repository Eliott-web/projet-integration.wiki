# [Création du schéma de la base de donnée + implémentation]

> **Statut :** Validé/en cours  
> **Auteur(s) :** Gaylor  
> **Dernière mise à jour :** 08/11/26  

---

## 1. Vue d'Ensemble & Contexte

* **Problème résolu :** Centraliser et structurer l'ensemble des données de la serre connectée (serres, plantes, capteurs de température/humidité, pompes et gestion des stocks d'eau) pour permettre leur persistance et leur suivi.
* **Objectif :** Créer et configurer une base de données PostgreSQL sur Supabase et implémenter les modèles et relations Sequelize côté Node.js.
* **Prérequis :**
  * Compte et projet Supabase configurés.
  * Node.js et Express installés.
  * Paquets npm : `sequelize`, `pg`, `pg-hstore` (et `dotenv` pour les variables d'environnement).

---

## 2. Architecture & Modèle de Données

### 2.1 Schéma Entité-Association
<img width="820" height="659" alt="image" src="https://github.com/user-attachments/assets/38c0feef-6468-4f57-afb6-03cd7f4b68a4" />

### 2.1 Schéma Relationnel
<img width="1132" height="618" alt="image" src="https://github.com/user-attachments/assets/a70fdb5e-8d71-4283-b2ef-fad8d09991a2" />
