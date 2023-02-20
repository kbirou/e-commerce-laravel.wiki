## Reasons for canceling an appointment

> in this module you can manage all reasons of canceling an appointment

<br>
##### get list of reasons :
| route  | Method |
| ------------- |:-------------:|
| /api/v1/motifs-annulation-rdv/datatables | POST |

##### body example :

```json
{
  "draw": 1,
  "columns[0][data]": "name",
  "columns[0][name]": "name",
  "columns[0][searchable]": true,
  "columns[0][orderable]": true,
  "columns[0][search][regex]": false,
  "columns[1][data]": "code",
  "columns[1][name]": "code",
  "columns[1][searchable]": true,
  "columns[1][orderable]": true,
  "columns[1][search][regex]": false,
  "columns[2][data]": 2,
  "columns[2][searchable]": false,
  "columns[2][orderable]": false,
  "columns[2][search][regex]": false,
  "order[0][column]": 0,
  "order[0][dir]": "desc",
  "start": 0,
  "length": 10,
  "search[regex]": false
}
```

##### Reponse example :

```json
{
   "id":"9",
   "name":"MotifsAnnulationRdv 8","code":"7d6A6q1NgRqB5BwPwg3P3WdrEcJ0MaPn"
}
```


