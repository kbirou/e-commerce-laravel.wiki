## Motifs d'annulation RDV

> Dans ce module, vous pouvez gérer tous les motifs d'annulation d'un rendez-vous

<br>

##### Obtenir la liste des raisons :

| Route  | Method |
|------ |-----|
| /api/v1/motifs-annulation-rdv/datatables | POST |

**Exemple de réponse** :

```json
{
   "id":"9",
   "name":"MotifsAnnulationRdv 8",
   "code":"7d6A6q1NgRqB5BwPwg3P3WdrEcJ08",
}
```

##### Recherche Avancée :
`en cas de recherche, utilisez la meme route précdence avec les paramètres du "body" suviant`

**example** :

```json
{
 "name": "test",
 "code": 2312
}
```

##### Ajouter un motifs d'annulation d'un rendez-vous :

| Route  | Method |
|------ |-----|
| /api/v1/motifs-annulation-rdv | POST |

**Example (body)** :

```json
{
 "name": "test",
 "code": 2312
}
```

##### Modifie un motifs d'annulation d'un rendez-vous :

| Route  | Method |
|------ |-----|
| /api/v1/motifs-annulation-rdv/{id} | PUT |

**Example (body)** :

```json
{
   "id": 54,
 "name": "test",
 "code": 2312
}
```

##### Supprimer un motifs d'annulation d'un rendez-vous :

| Route  | Method |
|------ |-----|
| /api/v1/motifs-annulation-rdv/{id} | DELETE |




