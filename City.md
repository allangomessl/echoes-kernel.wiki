### Model
```c#
{
  "id": Guid,
  "name": string | 5..50
  "stateId": Guid
}
["stateId", "name"] | unique
```
___
###### POST `/city/`
```json
{
  "name": "Fortaleza",
  "stateId": "3b244eab-f9f9-42ee-b79b-a08b2118cdde"
}
```
```json
result: 201
{
  "id": "1b2e4eab-f9f9-42ee-b79b-a08b2118c7fb",
  "name": "Fortaleza",
  "stateId": "3b244eab-f9f9-42ee-b79b-a08b2118cdde"
}
```
___
###### PUT `/city/1b2e4eab-f9f9-42ee-b79b-a08b2118c7fb`
```json
{
  "name": "FORTALEZA"
}
PS: Não é necessário passar todos os valores do modelo
```
```json
result: 200
{
  "id": "1b2e4eab-f9f9-42ee-b79b-a08b2118c7fb",
  "name": "Fortaleza",
  "stateId": "3b244eab-f9f9-42ee-b79b-a08b2118cdde"
}
```
___
###### DELETE `/city/1b2e4eab-f9f9-42ee-b79b-a08b2118c7fb`
```json
result: 204
```