# Honduras — OpenStreetMap places and cities

The named places and the cities of **Honduras** (HN), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 33,778 places in 3 part(s) of this repository
- 6,530 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **20 cities**, **306 towns** and 6,204 smaller settlements, 6,530 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Choluteca | city | 13.3061 | -87.1956 |
| Comayagua | city | 14.4528 | -87.6379 |
| Danlí | city | 14.0325 | -86.5683 |
| Gracias | city | 14.5889 | -88.5806 |
| Juticalpa | city | 14.6672 | -86.2196 |
| La Ceiba | city | 15.7834 | -86.7918 |
| La Esperanza | city | 14.3081 | -88.1768 |
| La Paz | city | 14.3234 | -87.6832 |
| Nacaome | city | 13.5326 | -87.4881 |
| Nueva Ocotepeque | city | 14.4355 | -89.1845 |
| Puerto Lempira | city | 15.2664 | -83.7725 |
| Roatán | city | 16.3167 | -86.5375 |
| San Pedro Sula | city | 15.5009 | -88.0013 |
| San Pedro Sula | city | 15.5053 | -88.0251 |
| Santa Bárbara | city | 14.9217 | -88.2364 |
| Santa Rosa de Copán | city | 14.7676 | -88.7781 |
| Tegucigalpa | city | 14.1058 | -87.2047 |
| Trujillo | city | 15.9180 | -85.9530 |
| Yoro | city | 15.1379 | -87.1249 |
| Yuscarán | city | 13.9444 | -86.8526 |
| Aguanqueterique | town | 13.9529 | -87.6663 |
| Ahuas | town | 15.4759 | -84.3553 |
| Ajuterique | town | 14.3826 | -87.7096 |
| Alauca | town | 13.8534 | -86.6855 |
| Alianza | town | 13.5128 | -87.7244 |
| Alubarén | town | 13.7973 | -87.4703 |
| Amapala | town | 13.2929 | -87.6534 |
| Amarateca | town | 14.2193 | -87.3711 |
| Apacilagua | town | 13.4770 | -87.0755 |
| Arada | town | 14.8451 | -88.3014 |
| Aramecina | town | 13.7417 | -87.7109 |
| Arenal | town | 15.3719 | -86.8272 |
| Arizona | town | 15.6836 | -87.3329 |
| Atima | town | 14.9310 | -88.4905 |
| Azacualpa | town | 15.3441 | -88.5515 |
| Balfate | town | 15.7803 | -86.3774 |
| Barrio Arriba | town | 13.8302 | -87.4706 |
| Barrio Castro Medina | town | 13.8246 | -87.4620 |
| Barrio El Centro | town | 13.8261 | -87.4652 |
| Barrio Las Delicias | town | 13.8273 | -87.4666 |
| Batalla | town | 15.9641 | -84.9513 |
| Belén | town | 14.5069 | -88.4898 |
| Belén Gualcho | town | 14.4795 | -88.7894 |
| Bonito Oriental | town | 15.7476 | -85.7314 |
| Brus Laguna | town | 15.7712 | -84.5395 |
| Cabañas | town | 14.0455 | -88.0172 |
| Cabañas | town | 14.8331 | -89.0940 |
| Camasca | town | 13.9968 | -88.3787 |
| Campamento | town | 14.5515 | -86.6646 |
| Candelaria | town | 14.0905 | -88.5607 |
| Cane | town | 14.2788 | -87.6582 |
| Cantarranas | town | 14.2630 | -87.0275 |
| Caridad | town | 13.8275 | -87.6925 |
| Catacamas | town | 14.8484 | -85.8936 |
| Cedros | town | 14.5956 | -87.1186 |
| Ceguaca | town | 14.8016 | -88.2036 |
| Chinacla | town | 14.1694 | -88.0015 |
| Chinda | town | 15.1248 | -88.1999 |
| Choloma | town | 15.6127 | -87.9507 |
| Cololaca | town | 14.3062 | -88.8805 |

The other 266 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
