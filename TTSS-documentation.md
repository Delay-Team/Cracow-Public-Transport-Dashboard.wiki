# Calling TTSS

## Call for all stops data
GET
`http://www.ttss.krakow.pl/internetservice/geoserviceDispatcher/services/stopinfo/stops?left=-648000000&bottom=-324000000&right=648000000&top=324000000`

returns array of stop objects:

`{
  "stops": [
    {
      "category": "tram",
      "id": "8059230041856278766",
      "latitude": 180367133,
      "longitude": 72043450,
      "name": "Os.Piastów",
      "shortName": "378"
    },
    {
      "category": "tram",
      "id": "8059230041856278732",
      "latitude": 180234831,
      "longitude": 71825984,
      "name": "Lubicz",
      "shortName": "126"
    },`

