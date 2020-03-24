## Resource
**car**
> ```javascript
> {
>     "make": {
>         "type": "string"
>     },
>     "model": {
>         "type": "string"
>     },
>     "year": {
>         "type": "string"
>     },
>     "color": {
>         "type": "string"
>     },
>     "miles": {
>         "type": "number"
>     }
> }
> ```
## Endpoints
**`GET /cars`**
>```javascript
>[{
>    make: 'Ford',
>    model: 'Taurus',
>    color: 'Brown',
>    miles: 72342,
>    year: 1988
>}, {
>    make: 'Mitsubishi',
>    model: 'Eclipse',
>    color: 'White',
>    miles: 23322,
>    year: 1995
>}]
>```
**`GET /car/:id`**
>```javascript
>{
>    make: 'Ford',
>    model: 'Taurus',
>    color: 'Brown',
>    miles: 73234,
>    year: 1988
>}
>```
**`DELETE /car/:id`**
> ```javascript
> message: 'The car has been deleted.'
> ```