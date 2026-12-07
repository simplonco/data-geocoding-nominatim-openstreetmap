---
title: "GeoCoding - Nominatim OpenStreetMap"
description: "Géocode des adresses partout dans le monde avec Nominatim, l'API d'OpenStreetMap, et affiche-les sur une carte avec Folium."
show_toc: true
---

## Introduction

Tu connais déjà le géocodage. Aujourd'hui, tu vas utiliser cette technique sur une autre API, afin de pouvoir trouver des coordonnées partout dans le monde.

## Objectifs

- Géocoder des coordonnées géographiques partout dans le monde

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "GeoCoding - adresse.data.gouv.fr"](https://simplonco.github.io/data-geocoding-adresse-data-gouv-fr/)

## Nominatim

Nominatim est l'API proposée par OpenStreetMap. Elle est très similaire à celle que tu connais déjà, tu ne seras donc pas perdu dans cette ressource.

Nominatim fournit 2 champs séparés : `lat` pour la latitude et `lon` pour la longitude. Il n'y a donc rien à inverser cette fois entre les systèmes latins et anglo-saxons.
{:.alert-info}

## Ressources

- [Géocodage (Wikipédia)](https://fr.wikipedia.org/wiki/G%C3%A9ocodage)
- [Documentation de l'API Nominatim](https://nominatim.org/release-docs/develop/api/Search/)
- [Documentation de l'API de Google Maps (inscription nécessaire)](https://developers.google.com/maps/documentation/geocoding/intro)

## Challenge

Dans cette ressource, tu vas devoir effectuer toutes les missions [présentes dans le notebook suivant](https://colab.research.google.com/github/simplonco/data-geocoding-nominatim-openstreetmap/blob/main/challenge.ipynb).

Tu trouveras aussi tous les exercices du notebook ci-dessous. Les consignes du notebook sont en anglais.

### Discover the Nominatim API

The Nominatim API is a REST API (provided by OpenStreetMap) that returns geographic coordinates (latitude and longitude) from a postal address. If several postal addresses (due to inaccuracy or non-existent street number) corresponding to the request are found, the API returns several coordinates, each time with an `importance` score. The coordinates are given in descending order of importance, so you can select only the first address.

Execute the code below:

```python
import requests
link = "https://nominatim.openstreetmap.org/?q=54+Via+Pietro+Mascagni,Catania,Italy&format=json"
headers = {
    'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:91.0) Gecko/20100101 Firefox/91.0',
    'Referer': 'https://www.example.com'
}
r = requests.get(link, headers=headers).json()
r
```

Here we select only the first address (index 0):

```python
print("First address :", r[0])
print("First address longitude :",r[0]['lon'])
print("First address latitude :",r[0]['lat'])
```

For ease of use, you can add a limit on the number of items returned:

```python
link = "https://nominatim.openstreetmap.org/?q=54+Via+Pietro+Mascagni,Catania,Italy&format=json"
r = requests.get(link, headers=headers).json()
print("WITHOUT limit, how many coordinates does this address return?",len(r))

link = "https://nominatim.openstreetmap.org/?q=54+Via+Pietro+Mascagni,Catania,Italy&format=json&limit=1"
r = requests.get(link, headers=headers).json()
print("WITH limit, how many coordinates does this address return?",len(r))
```

### Mission 1: create your API query

The query consists of a fixed part, followed by the address to be searched for. A URL cannot contain a `" "` space character, and special characters or accents should be avoided if possible.

It's up to you to modify the string to create the right request URL: complete the call to `replace` to get a link in the right format.

```python
link_main = 'https://nominatim.openstreetmap.org/?q='
address = '54 Via Pietro Mascagni, Catania, Italy'
link_end = '&format=json&limit=1'

link = link_main + address.replace(# It's your turn here. Your goal is to get a link in the right format

print(link + link_end)
```

### Mission 2: a geocoding function

Create a function `API_address` that turns a postal address into a request URL for the Nominatim API, then makes the request and returns the coordinates of the first address found, as a list `[latitude, longitude]`.

```python
def API_address(postal_address):
```

Then test it:

```python
API_address(address)
```

### Display a map with Folium

Latitude and longitude can be used in visualization tools, whether they are BI tools (PowerBI, Tableau) or Python DataViz libraries such as Plotly or Folium. Here we will display a map with Folium.

The syntax of Folium is very simple: you start by creating a map centered on a point. You can change the default zoom level with the argument `zoom_start`.

```python
import folium

# We define a location as a list with 2 values : latitude and longitude.
point = [float(r[0]['lat']), float(r[0]['lon'])]

# We center the map on the location
m = folium.Map(location=point,zoom_start=7)

# We display the map
m
```

Then you can add landmarks and put a clickable comment:

```python
m = folium.Map(location=point, )
folium.Marker(
    location=point,
    popup='a good restaurant'
    ).add_to(m)
m
```

### Mission 3: the restaurants map

Here is a DataFrame with restaurants in Catania, Sicily, and their respective addresses.

```python
import pandas as pd
restaurants = pd.DataFrame([["Gelateria Zio Pietro dal 1964", "Via Porta di Ferro, 47, 95131 Catania CT"],
                            ["A Casa d'Amici","Via Fischetti, 14, 95131 Catania CT"],
                            ["La Bitta", "Via Acquicella Porto, 95121 Catania CT"],
                            ["Steak House", "Via Porta di Ferro, 8, 95100 Catania CT"]
                            ],
                           columns = ["name", "address"])

restaurants
```

Here is your mission:

- Create a new column "coordinates", which will store the coordinates corresponding to each address (you can use the function you created previously).
- Display a map with the 4 restaurant markers. Be careful, the restaurants are very close: remember to set the default zoom level so that it is clearly legible. You can center the map on the first restaurant. And display the name of the restaurant in the tooltip popup.

### Remarks on the Nominatim API

There are many resources for geocoding. Most of them are available by registration, and some require a fee.

The Nominatim API is free and without registration. The disadvantage is that it is relatively slow. If you need to use it in the future, remember to store the results so you don't have to run it several times.
{:.alert-info}

For your knowledge, there is also:

- the **reverse** address API, which allows you to find the nearest postal address using geographic coordinates
- the API from a **CSV file**, if you have a lot of addresses to geocode
- the **GeoJSON** API, which allows you to obtain a geoJSON format of locations to make choropleth maps

All the [documentation is available here](https://nominatim.org/release-docs/develop/api/Search/).

### Critères de réussite

- Les missions sont effectuées
- La carte avec les 4 restaurants est bien affichée, à un niveau de zoom cohérent, et les infobulles indiquent les noms des restaurants

---

[Voir la solution](solution){:.alert-info}
