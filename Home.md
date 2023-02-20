## Reasons for canceling an appointment

> in this module you can manage all reasons of canceling an appointment

<br>
##### get list of reasons :
| route  | Method |
| ------------- |-------------|
| /api/v1/motifs-annulation-rdv/datatables | POST |

`in case of searche use body parameters`
##### body example :

```json
{
 "name": "test"
 "code": 2312
}
```

##### Reponse example :

```json
{
   "id":"9",
   "name":"MotifsAnnulationRdv 8",
   "code":"7d6A6q1NgRqB5BwPwg3P3WdrEcJ08",
}
```