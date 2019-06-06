[##](##) Artillery for Load Testing NodeJS APIs


[I](I) want to test and API for example
http://localhost:3000/findenearby?lat=<lat>&lng=<lng>&zoomlevel=<zoomlevel>

We want to load test the above URL It basically makes a geo spatial query in a
mongodb database and return nearby locations based on the latitude and
longitude.

#### Setup

Install artillery

``` npm install artillery -g ```

Create a new yaml file where we will keep our configuration for running the load
tests.

``` yaml

config:
  target: 'http://localhost:8082/api'
  phases:
    - duration: 60
      arrivalRate: 10
  payload:
    path: "./latlng.csv"
    fields:
      - "lat"
      - "lng"
      - "zoomlevel"
scenarios:
  - flow:
    - get:
        url: "/findnearby?lat={{ lat }}&lng={{ lng }}&zoomlevel={{ zoomlevel }}"

```

The Yaml files does the following

Load 10 virtual users every second and hit the URL for geospatial query.
Run the tests for 60 seconds for a total of 600 virtual users.

We read the variables using a csv file mentioned in the *path*.
We pick up *lat*, *lng* and *zoomlevel* and feed it to our API as a variable.

#### Run

```  artillery run get_poi.yml ```

#### Results

```yaml

Summary report @ 16:44:37(+0530) 2019-06-04
  Scenarios launched:  600
  Scenarios completed: 600
  Requests completed:  600
  RPS sent: 9.86
  Request latency:
    min: 2.7
    max: 538
    median: 3.5
    p95: 104.7
    p99: 106.2
  Scenario counts:
    0: 600 (100%)
  Codes:
    200: 600

```

#### Generating report in HTML

``` artillery run -o poi_load get_poi.yml ```

The above command will generate the report in json and write to a file poi_load.
In order to view the html file use command

```  artillery report poi_load ```


If Want to run for 50 Concurrent Users sending say 50000 request. The config
should be

```yaml
yml 
config:
  target: 'http://localhost:8082/api'
  phases:
    - duration: 1
      arrivalCount: 50
  payload:
    path: "./latlng.csv"
    fields:
      - "lat"
      - "lng"
      - "zoomlevel"
scenarios:
  - flow:
      - loop:
          - get:
              url: "/findnearby?lat={{ lat }}&lng={{ lng }}&zoomlevel={{ zoomlevel }}"
        count: 1000
```
