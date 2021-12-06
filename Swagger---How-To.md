You can do manual testing via Swagger, which will help you understand how to implement up against the the REST API.
![](https://github.com/danmarksmiljoeportal/natur/blob/main/pic1.png)

Swagger is relatively easy to use.

Choose a method and click “Try it out”:

![](https://github.com/danmarksmiljoeportal/natur/blob/main/pic2.png)

For the above method, insert valid search properties, e.g.:

![](https://github.com/danmarksmiljoeportal/natur/blob/main/pic3.png)

Click Execute and check the response:

![](https://github.com/danmarksmiljoeportal/natur/blob/main/pic4.png)

Let us look at 5 different methods and how you could potentially use swagger to test them.

## Scenario 1: Testing POST /species/search

#### Example A: Search for the species by `shape` - selected polygon (the max area of the polygon is 50km2)
- Input
```
{"speciesListTypeIds":[],"searchText":"","shape":"POLYGON((447768.2594940372 6233588.617404216,447768.2594940372 6233412.20558781,448127.16613466217 6233412.20558781,448127.16613466217 6233588.617404216,447768.2594940372 6233588.617404216))","shapeSrId":25832}
```
- Output
```
{"total":8,"data":[{"id":3413,"name":"Liden andemad","latinName":"Lemna minor"},{"id":6512,"name":"Bredbladet dunhammer","latinName":"Typha latifolia"},{"id":1611,"name":"Gifttyde","latinName":"Cicuta virosa"},{"id":5749,"name":"Bittersød natskygge","latinName":"Solanum dulcamara"},{"id":4299,"name":"Tagrør","latinName":"Phragmites australis"},{"id":4634,"name":"Glinsende vandaks","latinName":"Potamogeton lucens"},{"id":4638,"name":"Svømmende vandaks","latinName":"Potamogeton natans"},{"id":3987,"name":"Gul åkande","latinName":"Nuphar lutea"}]}
```

#### Example B: Search for the species by `searchText` with Lattin name and  `shape` - Selected polygon (the max area of the polygon is 50km2)
- Input
```
{"speciesListTypeIds":[],"searchText":"Solanum dulcamara","shape":"POLYGON((447727.6361718752 6233569.6453002915,447727.6361718752 6233393.9938232405,448127.604482422 6233393.9938232405,448127.604482422 6233569.6453002915,447727.6361718752 6233569.6453002915))","shapeSrId":25832}
```
- Output
```
{"total":1,"data":[{"id":5749,"name":"Bittersød natskygge","latinName":"Solanum dulcamara"}]}
```

#### Example C: Search for the species by `speciesListTypeIds` with `542 - Fredede arter` and  `shape` - Selected polygon (the max area of the polygon is 50km2)
- Input
```
{"speciesListTypeIds":[542],"searchText":"","shape":"POLYGON((498735.5669958692 6240459.802312614,498735.5669958692 6235593.267937614,505548.7044958692 6235593.267937614,505548.7044958692 6240459.802312614,498735.5669958692 6240459.802312614))","shapeSrId":25832}
```
- Output
```
{"total":4,"data":[{"id":12014,"name":"Skrubtudse","latinName":"Bufo bufo"},{"id":12019,"name":"Butsnudet frø","latinName":"Rana temporaria"},{"id":13533,"name":"Natravn","latinName":"Caprimulgus europaeus"},{"id":13104,"name":"Sangsvane","latinName":"Cygnus cygnus"}]}
```

## Example 2: Test POST /activity/search

#### Example A: Search for the activities by `searchText` with the match exactly
- Input
```
{"includeShape":true,"includeTotal":true,"searchText":"\"Eng nord for Bjørnemosegård\"","shape":"","shapeSrId":25832,"locationName":"","activityId":0,"journalNumber":"","fromDate":"","toDate":"2021-12-06T16:59:59.000Z","programIds":[],"purposeIds":null,"authorityIds":[],"year":null,"mainAreaIds":null,"natureTypeIds":null,"biologicalStatusIndexes":[],"speciesIndexes":[],"structuralIndexes":[],"speciesListTypeIds":null,"speciesIds":[],"skip":0,"take":500}
```

- Output
```
{"total":1,"data":[{"id":917982,"activityTypeId":510,"activityTypeName":"§3 Besigtigelser  (Alle naturtyper, 2010-)","authorityId":479,"authorityName":"Svendborg Kommune","startDateTime":"2021-11-26T00:00:00","locationName":"Eng nord for Bjørnemosegård","journalNr":null,"shape":"POLYGON ((605869.76947639673 6102783.3171001943, 605947.604307357 6102690.5550413793, 606150.72122924612 6102817.96959343, 606000.38272013131 6102802.5092502944, 605893.75966402143 6102787.5820224388, 605869.76947639673 6102783.3171001943))"}]}
```

#### Example B: Search for .....

#### Example C: Search for .....



