# Calling TTSS

## Call for all stops data
GET
`http://www.ttss.krakow.pl/internetservice/geoserviceDispatcher/services/stopinfo/stops?left=-648000000&bottom=-324000000&right=648000000&top=324000000`

returns array of stop objects:


```json
{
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
    },

```

## Get stop data
POST
Params: `stop`
`http://www.ttss.krakow.pl/internetservice/services/passageInfo/stopPassages/stop?stop=77`
Returns arrays of route objects with planned and actual time:
```json
{
  "actual": [
    {
      "actualRelativeTime": 4,
      "direction": "Borek Fałęcki",
      "mixedTime": "17:38",
      "passageid": "-1188950301164155945",
      "patternText": "8",
      "plannedTime": "17:38",
      "routeId": "8059228650286875431",
      "status": "PLANNED",
      "tripId": "8059232507167686415"
    },
    {
      "actualRelativeTime": 64,
      "actualTime": "17:39",
      "direction": "Bronowice Małe",
      "mixedTime": "1 %UNIT_MIN%",
      "passageid": "-1188950301164155541",
      "patternText": "4",
      "plannedTime": "17:39",
      "routeId": "8059228650286875430",
      "status": "PREDICTED",
      "tripId": "8059232507168526092",
      "vehicleId": "-1188950296859003180"
    },
``` 

