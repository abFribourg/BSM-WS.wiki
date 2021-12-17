**Welcome to the BSM-WS wiki!**

>This wiki is written in french because the dev team is composed of french speakers.

# Routes de l'API

## /users
Structure de la donnée:

```
{
 "name" : String,
 "email": String,
 "password": String
}
```

A noter que le mot de passe `password` est volontairement retiré de la réponse.

| Route | Méthode HTTP | Méthode service | Remarques |
| --- | --- | --- | --- |
| `/users` | POST | create | Crée un utilisateur |
| `/users/id` | GET | find(id) | Trouve un utilisateur |
| `/users/id` | PATCH | update(id) | Met à jour un utilisateur |
| `/users/id` | DELETE | delete(id) | Supprime un utilisateur |


## /projects
Structure de la donnée:
```
{
 "name": String,
 "number": String,
 "description": String
}
```
| Route | Méthode HTTP | Méthode service | Remarques |
| --- | --- | --- | --- |
| `/projects` | POST | create | Crée un projet |
| `/projects/id` | GET | find(id) | Trouve un projet |
| `/projects/id` | PATCH | update(id) | Mise à jour d'un projet |
| `/projects/id` | DELETE | delete(id) | Supprime un projet |

## /documents
Structure de la donnée:

```
{
 "title": String,
 "number": String,
 "description": String,
 "project": String,
 "versions": [{
    "identifiant": String,
    "description": String,
    "date": String,
    "des": String,
    "ing": String
 }]
}
```

| Route | Méthode HTTP | Méthode service | Remarques |
| --- | --- | --- | --- |
| `/documents` | POST | create | Crée un document |
| `/documents/id` | GET | find(id) | Trouve un document |
| `/documents/id` | PATCH | update(id) | Mise à jour d'un document |
| `/documents/id` | DELETE | delete(id) | Supprime un document |

