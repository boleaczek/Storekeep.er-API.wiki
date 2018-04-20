Welcome to the Storekeep.er-API wiki!

## Product JSON:
`{
    "id": "1",
    "name": "ProductName",
    "desc": "ProductDescription"
}`

## Endpoints:
### GET:
* _/all_ - Returns all products in json
* _/product/<id>_ -Returns product with specified id.

### POST:
* _/product_ - adds product to database
* _/product/update/<id>_ - updates product with specified id

### DELETE:
* _/product/<id>_ - removes product with specified ID from database

## Examples
### Adding new product
Send POST request, containing product JSON:
`{
	"name":"Pasja C#",
	"desc":"Najlepszy jezyk."Q
}`

### Modifying product
Send POST request, containing product JSON, skip fields that you don't want to modify:
`{
    "desc":"Najlepszy jezyk."
}`
