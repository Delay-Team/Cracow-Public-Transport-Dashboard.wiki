# Data Crawler

## Getting data

### Introduction 
TTSS doesn't return actual and planned time when you call tripInfo endpoint
`http://www.ttss.krakow.pl/internetservice/services/tripInfo/tripPassages`, so the only way to get delay information is to call TTSS for all stops, then call every stop for stop data (so you get planned and actual time).

### Getting delay data 
Referring to: [TTSS documentation](https://github.com/Delay-Team/Cracow-Public-Transport-Dashboard/wiki/TTSS-documentation)
