# Using the Address API

We have a service that can provide informations about an address based on postal code. If you already have an account on [NFe.io](http://nfe.io), you can use the same `API Key` provided for its API. All methods can be found in the [Swagger](http://open.nfe.io/swagger/ui/index.html).

## Get an Address by Postal Code
#### The Request:

```coffeescript
# GET Method
http://open.nfe.io:80/v1/addresses/<postal-code-here>?api_key=<api-key-here>
```


#### The return data (JSON):
``` json
{
  "postalCode": "05761-280",
  "streetSuffix": "Rua",
  "street": "João Baptista de Camargo",
  "district": "Jardim Maria Virginia",
  "city": {
    "code": "3550308",
    "name": "São Paulo"
  },
  "state": {
    "code": "35",
    "abbreviation": "SP",
    "name": "São Paulo"
  }
}
```

#### The Fields Explained

- `postalCode` Is what call as **CEP** (Codigo de Endereçamento Postal). This field has the same concept as **Zip Code** in other countries.

- `streetSufix` A street suffix is the word that follows the name of a street to further describe that street, e.g Street, Avenue.

- `street` The street name.

- `district` The district name.

- `city.code` The city code provided by **IBGE** (Instituto Brasileiro de Geografia e Estatística) i.e Brazilian Institute of Geography and Statistics.

- `city.name` The city name.

- `state.code` The state code provided by **IBGE**.

- `state.abbreviation` Is the abbreviation used to identify a state, e.g SP (São Paulo), MG (Minas Gerais), RJ (Rio de Janeiro).

- `state.name` The complete state name.