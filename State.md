### Model
```c#
{
  "id": Guid,
  "code": string | 2 | unique
  "name": string | 5..30 | unique
}
```
___
###### POST `/state/`
```json
{
  "code": "CE",
  "name": "Ceará"
}
```
```json
result: 201
{
  "id": "1b2e4eab-f9f9-42ee-b79b-a08b2118c7fb",
  "code": "CE",
  "name": "Ceará"
}
```
___
###### PUT `/state/1b2e4eab-f9f9-42ee-b79b-a08b2118c7fb`
```json
{
  "name": "CEARÁ"
}
PS: Não é necessário passar todos os valores do modelo
```
```json
result: 200
{
  "id": "1b2e4eab-f9f9-42ee-b79b-a08b2118c7fb",
  "code": "CE",
  "name": "CEARÁ"
}
```
___
###### DELETE `/state/1b2e4eab-f9f9-42ee-b79b-a08b2118c7fb`
```json
result: 204
```