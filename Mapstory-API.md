# Searching Across All Resources

`curl http://mapstory.org/api/base/search/?limit=10&offset=0&q=ames`

We get back data that looks like:

```json

{
   "meta":{
      "facets":{
         "category":{
            "crisis":6,
            "cultureIdeas":23,
            "geopolitics":69,
            "health":8,
            "humanSettlement":11,
            "natureEnvironment":10,
            "scienceIndustry":13
         },
         "keywords":{
            "africa_1":3,
            "america":38,
            "america_1":77,
            "american":31,
            "american_1":79,
            "apache":6,
            "arizona_1":8,
            "asdf":4,
            "australia":3,
            "baltimore":4,
            "battles_1":5,
            "birth_1":3,
            "border_1":6,
            "bsa":4,
            "bush_1":4,
            "california_1":3,
            "carolina":7,
            "charleston":4,
            "cities_1":3,
            "city_1":4,
            "congress":66,
            "consulate":6,
            "death":5,
            "debate":65,
            "democracy":4,
            "democrat_1":65,
            "democratic_1":4,
            "diplomacy":11,
            "diplomatic":3,
            "diplomatic_1":3,
            "district_1":61,
            "election":69,
            "embassy":8,
            "europe":6,
            "executive":6,
            "federalist":6,
            "florida":3,
            "france":4,
            "freedom_1":4,
            "gerrymandering":60,
            "history":4,
            "house":63,
            "indian":9,
            "internet":3,
            "land":7,
            "leader":4,
            "legislative":61,
            "maryland":4,
            "mexico_1":3,
            "name":4,
            "national":4,
            "native":8,
            "navajo":6,
            "north":20,
            "north_1":5,
            "obama_1":3,
            "order":6,
            "parliament":4,
            "people":61,
            "percent":4,
            "political":6,
            "politics_1":64,
            "popular":4,
            "progressive":4,
            "race":6,
            "representatives":61,
            "republican_1":69,
            "reservation":6,
            "reservations":7,
            "russia":7,
            "senate":4,
            "south":23,
            "states":77,
            "states_1":31,
            "storm":3,
            "syria":3,
            "territory":9,
            "the":3,
            "trans-atlantic":4,
            "united":31,
            "united-states":12,
            "united_1":77,
            "us":19,
            "us_3":3,
            "usa_1":21,
            "vote":67,
            "war_1":7,
            "washington_1":5,
            "west_1":3,
            "whig":7,
            "winter_1":3,
            "woman":5,
            "women":4,
            "world":13,
            "world-war-ii":3,
            "yavapai":3,
            "year":3,
            "york_1":3,
            "yucatan":2,
            "zuni":4
         },
         "owner":{

         },
         "regions":{
            "United States of America":553
         },
         "subtype":{
            "raster":10,
            "vector":228
         },
         "type":{
            "layer":327,
            "map":231,
            "user":59
         }
      },
      "limit":100,
      "next":2,
      "offset":0,
      "previous":1,
      "total_count":617
   },
   "objects":[
      {
         "abstract":"The beginning of prisons can be traced back to the rise of the state as a form of social organization. Corresponding with the advent of the state was the development of written language, which enabled the creation of formalized legal codes as official guidelines for society. The most well known of these early legal codes is the Code of Hammurabi, written in Babylon around 1750 BC. The penalties for violations of the laws in Hammurabi's Code were almost exclusively centered on the concept of lex talionis (\"the law of retaliation\") where people were punished as a form of vengeance, often by the victims themselves. This notion of punishment as vengeance or retaliation can also be found in many other legal codes from early civilizations, including the ancient Sumerian codes, the Indian Manama Dharma Astra, the Hermes Trismegistus of Egypt, and the Mosaic Code.",
         "category":"geopolitics",
         "category__gn_description":"Geopolitics",
         "csw_type":"dataset",
         "csw_wkt_geometry":"POLYGON((-180 -90,-180 90,180 90,180 -90,-180 -90))",
         "date":"2016-03-02T10:40:40",
         "detail_url":"/maps/5841",
         "distribution_description":null,
         "distribution_url":null,
         "featured":false,
         "id":5841,
         "is_published":false,
         "keywords":[

         ],
         "owner__first_name":"Clarence",
         "owner__last_name":"Davis",
         "owner__username":"cd.boundless",
         "popular_count":0,
         "rating":0,
         "regions":[

         ],
         "share_count":0,
         "srid":"EPSG:4326",
         "supplemental_information":"No information provided",
         "thumbnail_url":"http://mapstory.org/uploaded/thumbs/layer-8048a6d8-e095-11e5-98da-22000b93c3eb-thumb.png",
         "title":"Prisons in America",
         "type":"map",
         "uuid":"8048a6d8-e095-11e5-98da-22000b93c3eb"
      }
   ]
}

```

# Getting A Collection Of Maps or Layers

`curl http://mapstory.org/api/layers/?limit=10`

We get back data that looks like:

```json
{
   "meta":{
      "limit":10,
      "next":"/api/layers/?limit=10&offset=10",
      "offset":0,
      "previous":null,
      "total_count":3141
   },
   "objects":[
      {
         "abstract":"No abstract provided",
         "category__gn_description":null,
         "csw_type":"dataset",
         "csw_wkt_geometry":"POLYGON((-117.28971862792969 -37.81388854980469,-117.28971862792969 55.67583465576172,151.2072296142578 55.67583465576172,151.2072296142578 -37.81388854980469,-117.28971862792969 -37.81388854980469))",
         "date":"2016-03-07T14:32:14.316083",
         "detail_url":"/layers/geonode%3Aexternal%20events",
         "distribution_description":null,
         "distribution_url":"",
         "id":5845,
         "owner__username":"Jeanne",
         "popular_count":0,
         "rating":0,
         "share_count":0,
         "srid":"EPSG:4326",
         "supplemental_information":"No information provided",
         "thumbnail_url":"http://mapstory.org/geoserver/wms/reflect?layers=geonode:external events&width=200&height=150&format=image/png8",
         "title":"External Events",
         "uuid":"7ee23e03-1f0d-478d-9635-03522ace4662"
      }
   ]
}
```

`curl http://mapstory.org/api/maps/`

Some things to note:

* If the `limit=` query parameter is not provided, all results will be returned.
* In the meta, you get a previous & next. If available, these are URIs to the previous & next pages.
* You get a list of resources/objects under the objects key.
* Each resources/object has a resource_uri field that points to the detail view for that object.