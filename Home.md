# Endpointy
## Kategorie

* Wszystkie kategorie:
`http://127.0.0.1:5000/category [GET]`

* Wszystkie produkty w kategorii o podanym id: 
`http://127.0.0.1:5000/category/products/<id> [GET]`

* Dodaj kategorie:
`http://127.0.0.1:5000/category [POST]`

Przykładowy json:
`{`
	`"name":"Literatura programistyczna"`
`}`

* Modyfikuj kategorie o podanym id:
`http://127.0.0.1:5000/category/update/<id> [POST]`

Przykładowy json:
`{`
	`"name":"Narzedzia do wbijania gwozdzi"`
`}`

* Usuń kategorię o podanym id:
`http://127.0.0.1:5000/category/<id> [DELETE]`

## Endpointy produktów:

* Wszystkie produkty:
`http://127.0.0.1:5000/all [GET]`

* Produkt o podanym id:
`http://127.0.0.1:5000/product/<id> [GET]`

* Dodaj produkt:
`http://127.0.0.1:5000/product [POST]`

Przykładowy json:
`{`
  `"name":"Pasja C#",`
  `"desc":"Najlepszy jezyk.",`
  `"category":"3"`
`}`

* Usunięcie produktu o wybranym id:
`http://127.0.0.1:5000/product/<id> [DELETE]`

* Modyfikacja produktu o wybranmy id:
`http://127.0.0.1:5000/product/update/<id> [POST]`

Przykładowy JSON
`{`
	`"name":"Jerzy Grebosz Kolekcja",`
	`"desc":"C++"`
`}`