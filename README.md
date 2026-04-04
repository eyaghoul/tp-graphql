# TP5 : Système de gestion de tâches avec GraphQL

## Description

Ce projet est une API GraphQL permettant de gérer des tâches (Task Management System).
Il a été réalisé dans le cadre du module SOA et Microservices.

## Technologies utilisées

- Node.js
- Express
- GraphQL
- Apollo Server

## Q-10 requêtes GraphQL

 **Récupérer toutes les tâches** : 
 ![Récupérer toutes les tâches](./img/gettasksquery.png)
resultat : 
![Apollo response ](./img/gettasks.png)


  **Ajouter une nouvelle tâche** :
![Add task](./img/addtask.png)  
resultat : 
![response ](./img/addtaskresult.png)

  **Marquer une tâche comme terminée** :

  ![mutation complete Task ](./img/completetask.png)

  ![response complete task](./img/completetaskresult.png)

## Q-11 Ajout d' une variable duration au schéma de données
- ajouter un variable duration 
![variable duration](./img/duration.png)
- modification de la mutation addTask 
![mutation addTask](./img/description2.png)


- Modification de resolver taskResolver.js
![addtadk in taskResolver.js](./img/addtaskresolver.png)
## Q-12 Ajout d'une mutation changeDescription : 

 ![mutation changeDescription](./img/changedescription.png)

![changeDescription result](./img/changedescriptionresult.png)

## Ajout d'une mutation deleteTask :
 ![mutation deleteTask](./img/deletetask.png)
 ![deleteTask result](./img/deletetaskresult.png)