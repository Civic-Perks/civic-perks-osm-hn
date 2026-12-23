# Honduras — OpenStreetMap places and cities

The named places and the cities of **Honduras** (HN), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 33,794 places in 3 part(s) of this repository
- 6,533 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 422 transport stops and 1 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **20 cities**, **306 towns** and 6,207 smaller settlements, 6,533 rows in all:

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
| Colomoncagua | town | 13.9620 | -88.2758 |
| Comayagüela | town | 14.0982 | -87.2072 |
| Combali | town | 13.5239 | -87.1245 |
| Concepción | town | 14.0332 | -88.3386 |
| Concepción | town | 14.5053 | -89.2115 |
| Concepción | town | 14.8332 | -88.8410 |
| Concepción de María | town | 13.2318 | -86.9870 |
| Concepción de Oriente | town | 13.7916 | -87.7128 |
| Concepción del Norte | town | 15.1740 | -88.1404 |
| Concepción del Sur | town | 14.8036 | -88.1604 |
| Concordia | town | 14.6339 | -86.6807 |
| Copán Ruinas | town | 14.8386 | -89.1560 |
| Corquín | town | 14.5637 | -88.8731 |
| Coxen Hole | town | 16.3211 | -86.5383 |
| Cucuyagua | town | 14.6488 | -88.8751 |
| Curarén | town | 13.8492 | -87.5328 |
| Dolores | town | 14.2421 | -88.3769 |
| Dolores | town | 14.8752 | -88.8153 |
| Dolores Merendón | town | 14.5343 | -89.1253 |
| Dulce Nombre | town | 14.8475 | -88.8334 |
| Dulce Nombre de Culmí | town | 15.0841 | -85.5584 |
| Duyure | town | 13.6341 | -86.8110 |
| El Corpus | town | 13.2881 | -87.0343 |
| El Empalme | town | 14.0555 | -86.3898 |
| El Macuelizo | town | 14.1398 | -87.3825 |
| El Negrito | town | 15.3116 | -87.6970 |
| El Níspero | town | 14.7759 | -88.3367 |
| El Paraíso | town | 13.8624 | -86.5523 |
| El Paraíso | town | 15.0253 | -88.9831 |
| El Porvenir | town | 14.7562 | -87.1901 |
| El Porvenir | town | 15.7557 | -86.8955 |
| El Progreso | town | 15.4009 | -87.8120 |
| El Rosario | town | 14.5772 | -87.7261 |
| El Rosario | town | 14.9049 | -86.7021 |
| El Triunfo | town | 13.1214 | -86.9932 |
| Erandique | town | 14.2360 | -88.4649 |
| Esparta | town | 15.7442 | -87.1761 |
| Esquipulas del Norte | town | 15.3198 | -86.5564 |
| Esquías | town | 14.7445 | -87.3704 |
| Florida | town | 15.0260 | -88.8361 |
| Goascorán | town | 13.6124 | -87.7530 |
| Guaimaca | town | 14.5489 | -86.8277 |
| Guajiquiro | town | 14.1209 | -87.8303 |
| Gualaco | town | 15.0257 | -86.0695 |
| Gualala | town | 15.0289 | -88.2337 |
| Gualcince | town | 14.1238 | -88.5428 |
| Guanaja | town | 16.4421 | -85.8870 |
| Guarita | town | 14.1833 | -88.8223 |
| Guarizama | town | 14.9142 | -86.3062 |
| Guasculile | town | 14.1541 | -87.2441 |
| Guata | town | 15.0823 | -86.4174 |
| Guayape | town | 14.7873 | -86.8596 |
| Güinope | town | 13.8810 | -86.9358 |
| Humuya | town | 14.2549 | -87.6685 |
| Ilama | town | 15.0678 | -88.2220 |
| Intibucá | town | 14.3121 | -88.1781 |
| Iriona | town | 15.9691 | -85.0933 |
| Jacaleapa | town | 14.0174 | -86.6687 |
| Jano | town | 15.0310 | -86.5088 |
| Jesús de Otoro | town | 14.4844 | -87.9822 |
| Jocón | town | 15.2912 | -86.9149 |
| Jutiapa | town | 15.7440 | -86.5137 |
| La Campa | town | 14.4757 | -88.5958 |
| La Ciénega | town | 14.1801 | -87.2211 |
| La Encarnación | town | 14.6674 | -89.0876 |
| La Entrada | town | 15.0648 | -88.7461 |
| La Esperanza | town | 14.8056 | -87.1241 |
| La Fraternidad | town | 14.5421 | -89.0768 |
| La Iguala | town | 14.6181 | -88.4691 |
| La Jigua | town | 15.0427 | -88.7974 |
| La Labor | town | 14.4855 | -89.0017 |
| La Libertad | town | 13.7134 | -87.4981 |
| La Libertad | town | 14.7581 | -87.6087 |
| La Lima | town | 15.4403 | -87.9278 |
| La Masica | town | 15.6357 | -87.1016 |
| La Trinidad | town | 14.7104 | -87.6724 |
| La Unión | town | 14.6594 | -88.8959 |
| La Unión | town | 14.8145 | -88.4074 |
| La Unión | town | 15.0210 | -86.7103 |
| La Venta | town | 13.7586 | -87.3129 |
| La Virtud | town | 14.0614 | -88.6952 |
| Lamaní | town | 14.1954 | -87.6204 |
| Langue | town | 13.6218 | -87.6537 |
| Las Flores | town | 14.2151 | -87.2340 |
| Las Flores | town | 14.2723 | -86.6653 |
| Las Flores | town | 14.7069 | -88.6257 |
| Las Lajas | town | 14.8954 | -87.5822 |
| Las Vegas | town | 14.8747 | -88.0735 |
| Lauterique | town | 13.8536 | -87.6606 |
| Lejamaní | town | 14.3675 | -87.7066 |
| Lepaera | town | 14.7792 | -88.5903 |
| Lepaterique | town | 14.0642 | -87.4699 |
| Limón | town | 15.8628 | -85.5019 |
| Liure | town | 13.5329 | -87.0884 |
| Lucerna | town | 14.5587 | -88.9360 |
| Macuelizo | town | 15.3136 | -88.5405 |
| Magdalena | town | 13.9330 | -88.3757 |
| Mangulile | town | 15.0373 | -86.8186 |
| Manto | town | 14.9201 | -86.3753 |
| Mapulaca | town | 14.0300 | -88.6161 |
| Maraita | town | 13.8844 | -87.0413 |
| Marale | town | 14.8934 | -87.1717 |
| Marcala | town | 14.1547 | -88.0347 |
| Marcovia | town | 13.2864 | -87.3140 |
| Masaguara | town | 14.3706 | -87.9901 |
| Mercedes | town | 14.3134 | -88.9872 |
| Mercedes de Oriente | town | 13.9104 | -87.7758 |
| Mezapa | town | 15.6043 | -87.6612 |
| Meámbar | town | 14.7875 | -87.7673 |
| Morazán | town | 15.3246 | -87.5989 |
| Morocelí | town | 14.1259 | -86.8665 |
| Morolica | town | 13.6002 | -86.9328 |
| Namasigüe | town | 13.2045 | -87.1385 |
| Naranjito | town | 14.9532 | -88.6820 |
| Nueva Arcadia | town | 15.0331 | -88.7562 |
| Nueva Armenia | town | 13.7589 | -87.1636 |
| Nueva Palestina | town | 14.3424 | -85.8935 |
| Nuevo Celilac | town | 14.9831 | -88.3298 |
| Oak Ridge | town | 16.3890 | -86.3591 |
| Ojojona | town | 13.9339 | -87.2959 |
| Ojos de Agua | town | 14.7636 | -87.6503 |
| Olanchito | town | 15.4836 | -86.5725 |
| Omoa | town | 15.7759 | -88.0375 |
| Opatoro | town | 14.0883 | -87.8939 |
| Orica | town | 14.7158 | -86.9427 |
| Orocuina | town | 13.4834 | -87.1049 |
| Oropolí | town | 13.8216 | -86.8216 |
| Pespire | town | 13.5916 | -87.3635 |
| Petoa | town | 15.2672 | -88.2888 |
| Pimienta | town | 15.2772 | -87.9735 |
| Piraera | town | 14.0652 | -88.4736 |
| Pocitos | town | 14.6937 | -87.4444 |
| Potrerillos | town | 14.0047 | -86.7668 |
| Potrerillos | town | 15.2310 | -87.9643 |
| Protección | town | 15.0274 | -88.6475 |
| Puerto Cortés | town | 15.8515 | -87.9427 |
| Punuare | town | 14.7529 | -85.9872 |
| Quimistán | town | 15.3468 | -88.4033 |
| Raya | town | 15.0677 | -83.2970 |
| Reitoca | town | 13.8271 | -87.4649 |
| Río Grande | town | 14.4490 | -88.2103 |
| Sabanagrande | town | 13.8096 | -87.2596 |
| Sabá | town | 15.5189 | -86.2318 |
| Salamá | town | 14.8279 | -86.5732 |
| San Agustín | town | 14.8197 | -88.9359 |
| San Andrés | town | 14.2218 | -88.5508 |
| San Antonio | town | 13.9608 | -88.4735 |
| San Antonio | town | 15.0207 | -88.8730 |
| San Antonio de Cortés | town | 15.1164 | -88.0411 |
| San Antonio de Flores | town | 13.6668 | -87.3624 |
| San Antonio de Flores | town | 13.7218 | -86.8822 |
| San Antonio de Oriente | town | 14.0450 | -87.0254 |
| San Antonio del Norte | town | 13.8849 | -87.7019 |
| San Buenaventura | town | 13.8971 | -87.2000 |
| San Esteban | town | 15.2132 | -85.7718 |
| San Fernando | town | 14.3079 | -89.0243 |
| San Fernando | town | 14.6826 | -89.1101 |
| San Francisco | town | 14.1148 | -88.3711 |
| San Francisco | town | 15.6715 | -87.0394 |
| San Francisco de Becerra | town | 14.6452 | -86.1068 |
| San Francisco de Coray | town | 13.6623 | -87.5342 |
| San Francisco de la Paz | town | 14.8773 | -86.1812 |
| San Francisco de Ojuera | town | 14.7485 | -88.1924 |
| San Francisco de Opalaca | town | 14.5699 | -88.3075 |
| San Francisco de Yojoa | town | 15.0144 | -87.9703 |
| San Francisco del Valle | town | 14.4356 | -88.9551 |
| San Ignacio | town | 14.6574 | -87.0367 |
| San Isidro | town | 13.6398 | -87.2916 |
| San Isidro | town | 14.5649 | -88.1119 |
| San Isidro | town | 14.9212 | -87.8905 |
| San Jerónimo | town | 14.6268 | -87.6075 |
| San Jerónimo | town | 14.9744 | -88.8699 |
| San Jorge | town | 14.6471 | -89.1342 |
| San José | town | 13.6961 | -87.4217 |
| San José | town | 14.2472 | -87.9582 |
| San José | town | 14.9025 | -88.7199 |
| San José de Colinas | town | 15.0409 | -88.3024 |
| San José de Comayagua | town | 14.7303 | -88.0346 |
| San José del Potrero | town | 14.8390 | -87.2842 |
| San Juan | town | 13.9588 | -87.6949 |
| San Juan | town | 14.4019 | -88.4230 |
| San Juan de Opoa | town | 14.7795 | -88.6971 |
| San Juan Guarita | town | 14.1854 | -88.8264 |
| San Lorenzo | town | 13.4213 | -87.4487 |
| San Lucas | town | 13.7402 | -86.9554 |
| San Luis | town | 14.7476 | -87.4071 |
| San Luis | town | 15.1269 | -88.4408 |
| San Manuel | town | 15.3318 | -87.9194 |
| San Manuel Colohete | town | 14.4453 | -88.6752 |
| San Marcos | town | 14.4094 | -88.9545 |
| San Marcos | town | 15.2979 | -88.4103 |
| San Marcos de Caiquín | town | 14.4148 | -88.6075 |
| San Marcos de Colón | town | 13.4311 | -86.8080 |
| San Marcos de Sierra | town | 14.1160 | -88.2560 |
| San Matías | town | 13.9764 | -86.6291 |
| San Miguel Guancapla | town | 14.3435 | -88.3664 |
| San Miguelito | town | 13.7417 | -87.4935 |
| San Nicolás | town | 14.9404 | -88.3265 |
| San Nicolás | town | 15.0044 | -88.7509 |
| San Pedro | town | 14.6113 | -88.8625 |
| San Pedro de Tutule | town | 14.2523 | -87.8541 |
| San Pedro Zacapa | town | 14.7559 | -88.1155 |
| San Rafael | town | 14.7273 | -88.4181 |
| San Sebastián | town | 14.2462 | -87.6391 |
| San Sebastián | town | 14.4024 | -88.7308 |
| San Vicente Centenario | town | 14.8914 | -88.2851 |
| Santa Ana | town | 13.9297 | -87.2733 |
| Santa Ana | town | 14.0643 | -87.9534 |
| Santa Ana de Yusguare | town | 13.3014 | -87.1136 |
| Santa Cruz | town | 14.3300 | -88.5222 |
| Santa Cruz de Yojoa | town | 14.9817 | -87.8907 |
| Santa Elena | town | 14.0942 | -88.1096 |
| Santa Fe | town | 14.5105 | -89.2306 |
| Santa Fe | town | 15.8991 | -86.0323 |
| Santa Lucía | town | 13.9207 | -88.3907 |
| Santa Lucía | town | 14.1159 | -87.1131 |
| Santa María | town | 14.2895 | -87.9347 |
| Santa María del Real | town | 14.8264 | -85.9312 |
| Santa Rita | town | 14.7716 | -88.2558 |
| Santa Rita | town | 14.8680 | -89.0941 |
| Santa Rita | town | 15.2001 | -87.8842 |
| Santa Rosa de Aguán | town | 15.9455 | -85.6793 |
| Santiago de Puringla | town | 14.3580 | -87.9046 |
| Santo Tomás | town | 14.1320 | -88.5064 |
| Sensenti | town | 14.4957 | -88.9370 |
| Siguatepeque | town | 14.5978 | -87.8353 |
| Silca | town | 14.8108 | -86.5463 |
| Sinuapa | town | 14.4428 | -89.1841 |
| Soledad | town | 13.5864 | -87.1197 |
| Sonaguera | town | 15.6185 | -86.2712 |
| Sulaco | town | 14.9114 | -87.2622 |
| Talanga | town | 14.4043 | -87.0811 |
| Talgua | town | 14.7083 | -88.7060 |
| Tambla | town | 14.2165 | -88.7847 |
| Tatumbla | town | 14.0150 | -87.1009 |
| Taulabé | town | 14.6934 | -87.9670 |
| Tela | town | 15.7825 | -87.4514 |
| Teupasenti | town | 14.2268 | -86.7171 |
| Texiguat | town | 13.6488 | -87.0223 |
| Tocoa | town | 15.6576 | -86.0050 |
| Tomalá | town | 14.2265 | -88.7854 |
| Trascerros | town | 15.3077 | -88.6640 |
| Trinidad | town | 15.1432 | -88.2357 |
| Trinidad de Copán | town | 14.9448 | -88.7421 |
| Trojes | town | 14.0814 | -85.9987 |
| Urraco Pueblo | town | 15.5990 | -87.7625 |
| Utila | town | 16.1005 | -86.8950 |
| Vado Ancho | town | 13.6120 | -86.9781 |
| Valladolid | town | 14.1546 | -88.7359 |
| Valle de Ángeles | town | 14.1571 | -87.0422 |
| Vallecillo | town | 14.5185 | -87.3987 |
| Veracruz | town | 14.8936 | -88.7831 |
| Victoria | town | 14.9391 | -87.3909 |
| Victoria | town | 14.9393 | -87.3918 |
| Villa de San Antonio | town | 14.3247 | -87.6120 |
| Villa de San Francisco | town | 14.1755 | -86.9541 |
| Villanueva | town | 15.3157 | -87.9932 |
| Virginia | town | 14.0149 | -88.5740 |
| Wampusirpi | town | 15.1649 | -84.6202 |
| Yamaranguila | town | 14.2830 | -88.2417 |
| Yarula | town | 14.1143 | -88.0867 |
| Yauyupe | town | 13.7430 | -87.0606 |
| Yocón | town | 14.9775 | -86.7155 |
| Yojoa | town | 15.0468 | -87.9292 |
| Yorito | town | 15.0657 | -87.2824 |
| Zambrano | town | 14.2738 | -87.4078 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
