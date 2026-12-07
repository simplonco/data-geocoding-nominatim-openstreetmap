---
title: "GeoCoding - Nominatim OpenStreetMap - Solution"
description: "Géocode des adresses partout dans le monde avec Nominatim, l'API d'OpenStreetMap, et affiche-les sur une carte avec Folium."
show_toc: true
parent: "GeoCoding - Nominatim OpenStreetMap"
---

Voici une solution pour chaque mission du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-geocoding-nominatim-openstreetmap/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton code produit le même résultat, il est tout aussi valable !

## Mission 1: create your API query

> It's up to you to modify the string to create the right request URL: complete the call to `replace` to get a link in the right format.

```python
link_main = 'https://nominatim.openstreetmap.org/?q='
address = '54 Via Pietro Mascagni, Catania, Italy'
link_end = '&format=json&limit=1'

link = link_main + address.replace(" ", "+")

print(link + link_end)
# https://nominatim.openstreetmap.org/?q=54+Via+Pietro+Mascagni,+Catania,+Italy&format=json&limit=1
```

Dans une URL, le caractère `+` remplace l'espace, comme dans les exemples du notebook : `?q=54+Via+Pietro+Mascagni`.

## Mission 2: a geocoding function

> Create a function `API_address` that turns a postal address into a request URL for the Nominatim API, then makes the request and returns the coordinates of the first address found, as a list `[latitude, longitude]`.

```python
import requests

headers = {
    'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:91.0) Gecko/20100101 Firefox/91.0',
    'Referer': 'https://www.example.com'
}

def API_address(postal_address):
    link_main = 'https://nominatim.openstreetmap.org/?q='
    link_end = '&format=json&limit=1'
    link = link_main + postal_address.replace(" ", "+") + link_end
    r = requests.get(link, headers=headers).json()
    return [float(r[0]['lat']), float(r[0]['lon'])]

address = '54 Via Pietro Mascagni, Catania, Italy'
print(API_address(address))
```

Nominatim renvoie directement une liste d'adresses : la meilleure se trouve à l'indice 0. Les champs `lat` et `lon` sont des chaînes de caractères, on les convertit donc en nombres avec `float()`.

Il faut bien transmettre les `headers` du notebook à `requests.get` : sans eux, Nominatim refuse la requête.
{:.alert-warning}

## Mission 3: the restaurants map

> Create a new column "coordinates", which will store the coordinates corresponding to each address.

```python
import pandas as pd

restaurants = pd.DataFrame([["Gelateria Zio Pietro dal 1964", "Via Porta di Ferro, 47, 95131 Catania CT"],
                            ["A Casa d'Amici","Via Fischetti, 14, 95131 Catania CT"],
                            ["La Bitta", "Via Acquicella Porto, 95121 Catania CT"],
                            ["Steak House", "Via Porta di Ferro, 8, 95100 Catania CT"]
                            ],
                           columns = ["name", "address"])

restaurants["coordinates"] = restaurants["address"].apply(API_address)
print(restaurants)
```

La méthode `apply` appelle la fonction `API_address` sur chaque adresse de la colonne : il y a donc une requête à l'API par restaurant.

> Display a map with the 4 restaurant markers, with a legible zoom level. You can center the map on the first restaurant. And display the name of the restaurant in the tooltip popup.

```python
import folium

center = restaurants["coordinates"][0]
m = folium.Map(location=center, zoom_start=14)

for name, coordinates in zip(restaurants["name"], restaurants["coordinates"]):
    folium.Marker(
        location=coordinates,
        popup=name
        ).add_to(m)
m
```

Avec un zoom de 14, les 4 marqueurs sont visibles sur la carte : La Bitta se trouve à un peu plus d'un kilomètre des trois autres restaurants.

Cette fois, il n'y a rien à inverser : la fonction renvoie déjà les coordonnées dans l'ordre attendu par Folium (latitude, longitude). L'argument `popup=name` affiche le nom du restaurant quand on clique sur son marqueur.
