# Data Crawler

## Getting data

### Introduction 
TTSS doesn't return actual and planned time when you call tripInfo endpoint
`http://www.ttss.krakow.pl/internetservice/services/tripInfo/tripPassages`, so the only way to get delay information is to call TTSS for all stops, then call every stop for stop data (so you get planned and actual time).

### Getting delay data 
Referring to: [TTSS documentation](https://github.com/Delay-Team/Cracow-Public-Transport-Dashboard/wiki/TTSS-documentation)

1. Call all stop data: [all stops data](https://github.com/Delay-Team/Cracow-Public-Transport-Dashboard/wiki/TTSS-documentation#call-for-all-stops-data).

Stop object should look like:
```json
{
      "category": "tram",
      "id": "8059230041856278766",
      "latitude": 180367133,
      "longitude": 72043450,
      "name": "Os.Piastów",
      "shortName": "378"
    }
```
2. Get save 'shorName', we will call another endpoint
3. Call stop data: [Stop Data](https://github.com/Delay-Team/Cracow-Public-Transport-Dashboard/wiki/TTSS-documentation#get-stop-data)

Trip object should look like:
```json
{
      "actualRelativeTime": 904,
      "actualTime": "17:50",
      "direction": "Mistrzejowice",
      "mixedTime": "15 %UNIT_MIN%",
      "passageid": "-1188950301164158454",
      "patternText": "14",
      "plannedTime": "17:53",
      "routeId": "8059228650286874662",
      "status": "PREDICTED",
      "tripId": "8059232507167563532",
      "vehicleId": "-1188950296858997981"
    }

```
4. Get actual and planned time. You can calculate that the delay is 3 minutes.
5. Save data to DB.

### Saving object to Database
We should save the following information:
* Trip Id (if it is possible you this as _id) 
* actual time
* planned time
* type of transport (tram/bus)
* line number
* stop name 
* stop short name
* time saved in Db (if DB engine doesn't support it automatically) 

