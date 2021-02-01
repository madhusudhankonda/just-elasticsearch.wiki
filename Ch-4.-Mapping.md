### Geo Point Data Type

PUT restaurants
{
  "mappings": {
    "properties": {
      "name":{
        "type": "text"
      },
      "address":{
        "type": "geo_point"
      }
    }
  }
}

PUT restaurants/_doc/1
{
  "name":"Elasticky Fingers",
  "address":{
    "lat":51.5,
    "lon":0.12
  }
}

PUT restaurants/_doc/2
{
  "name":"Elasticky Fingers2",
  "address":[51.5,-0.12]
}

PUT restaurants/_doc/3
{
  "name":"Elasticky Fingers2",
  "address":"51.5,-0.12"
}

GET restaurants/_search
{
  "query": {
    "bool": {
      "filter": [
        {"geo_bounding_box": {
          "address": {
            "top_left": {
              "lat": 55.73,
              "lon": -0.15
            },
            "bottom_right": {
              "lat": 40.717,
              "lon": -0.09
            }
          }
        }}
      ]
    }
  }
}

