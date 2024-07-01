[GeoJSON](https://geojson.org/) is the data structures this application uses as both an input and output.

_Note: in hindsight, this project should have been written in TypeScript, but uses type-less JavaScript instead._

# Trails & Routes

At the highest level, this application takes in a `trail` and outputs a `route`. 

A `trail` is a data structure representing an entire trail. Effectively, its a GPS file made up a series of coordinates. Each coordinate is like a node. Connecting nodes makes line, which is how a `LineString` GeoJSON feature can be visualized. A `Marker` feature is simply a single coordinate pair. A GeoJSON object with a `LineString` feature with its associated `Marker` features (trailheads and campsites) are what compose a valid `trail`.

A `route` is the resulting output made by running a route generation algorithm on the inputting `trail`. Variables include input by the user, such as the number of days the route should take, or the number of miles each day should be traveled between two trailheads. A `route` can can also be represented as a GeoJSON object, the key difference when compared to the trail GeoJSON is that the only trailhead(s) included are the ones where the route begins and ends, a campsite for each planned night of the route, and a series of lines that represent each day of traveling. A `route` can be part of the `trail`, or the entirety. 

# Trail

A `trail` is a data structure representing an entire trail.

## Format

A trail is represented in GeoJSON format as:
1. `FeatureCollection` including:
2. `Trail`, `Trailheads`, and `Campsites` folders
3. `Trail` must include a single `LineString` feature composed of all the coordinates of the trail. _Note: this is easiest to create using CalTopo and exporting as a GeoJSON_
4. `Trailheads` must include two or more `Marker` features to serve as the start and end of the route. The coordinates of each `Marker` must be on trail.
5. `Campsites` must include one or more `Marker` feature for each overnight stay along the route. The coordinates of each `Marker` must be on trail.

## Sample GeoJSON without elevation

Here is an "Example Trail" exported to GeoJSON directly from [CalTopo](https://caltopo.com): 

    {"features": [{

      "geometry": null,

      "id": "179b5ea4-95d9-44f4-ae94-c95d3be6285b",

      "type": "Feature",

      "properties": {

        "creator": "T71VU8",

        "visible": true,

        "title": "Campsites",

        "class": "Folder",

        "updated": 1719687343133,

        "labelVisible": true

      }

    },

    {

      "geometry": null,

      "id": "54336a47-d75b-4268-b626-9315f3e59261",

      "type": "Feature",

      "properties": {

        "creator": "T71VU8",

        "visible": true,

        "title": "Trail",

        "class": "Folder",

        "updated": 1719687343131,

        "labelVisible": true

      }

    },

    {

      "geometry": null,

      "id": "d2b4bbd1-7f79-4c7c-94c8-1c7afe609b1c",

      "type": "Feature",

      "properties": {

        "creator": "T71VU8",

        "visible": true,

        "title": "Trailheads",

        "class": "Folder",

        "updated": 1719687343134,

        "labelVisible": true

      }

    },

    {

      "geometry": {

        "coordinates": [

          -80.0472,

          40.45939,

          0,

          0

        ],

        "type": "Point"

      },

      "id": "1c89f93f-4868-42ca-8dcb-6705ada55723",

      "type": "Feature",

      "properties": {

        "marker-symbol": "point",

        "creator": "T71VU8",

        "marker-color": "FF0000",

        "description": "",

        "title": "Example Trailhead 1",

        "marker-size": "1",

        "class": "Marker",

        "updated": 1719687375869,

        "folderId": "d2b4bbd1-7f79-4c7c-94c8-1c7afe609b1c",

        "marker-rotation": null

      }

    },

    {

      "geometry": {

        "coordinates": [

          -80.02829,

          40.44469,

          0,

          0

        ],

        "type": "Point"

      },

      "id": "e3cac00f-512c-4405-8ec9-7d41d9b972f9",

      "type": "Feature",

      "properties": {

        "marker-symbol": "point",

        "creator": "T71VU8",

        "marker-color": "FF0000",

        "description": "",

        "title": "Example Trailhead 2",

        "marker-size": "1",

        "class": "Marker",

        "updated": 1719687402030,

        "folderId": "d2b4bbd1-7f79-4c7c-94c8-1c7afe609b1c",

        "marker-rotation": null

      }

    },

    {

      "geometry": {

        "coordinates": [

          -80.03877,

          40.45239,

          0,

          0

        ],

        "type": "Point"

      },

      "id": "6cce7628-1b4b-4b5d-8885-c89802038f27",

      "type": "Feature",

      "properties": {

        "marker-symbol": "point",

        "creator": "T71VU8",

        "marker-color": "FF0000",

        "description": "",

        "title": "Example Campsite 1",

        "marker-size": "1",

        "class": "Marker",

        "updated": 1719687426331,

        "folderId": "179b5ea4-95d9-44f4-ae94-c95d3be6285b",

        "marker-rotation": null

      }

    },

    {

      "geometry": {

        "coordinates": [

          [

            -80.04720211029054,

            40.45938893995144

          ],

          [

            -80.04714648102338,

            40.459415777229786

          ],

          [

            -80.04715,

            40.45942

          ],

          [

            -80.04715,

            40.45942

          ],

          [

            -80.04728,

            40.45951

          ],

          [

            -80.04728,

            40.45951

          ],

          [

            -80.04726,

            40.45957

          ],

          [

            -80.04724523173721,

            40.45959123140731

          ],

          [

            -80.04724523173721,

            40.45959123140731

          ],

          [

            -80.04648779794623,

            40.45901446999575

          ],

        ],

        "type": "LineString"

      },

      "id": "6bf55fa5-b0db-4122-9b26-13556a6114db",

      "type": "Feature",

      "properties": {

        "stroke-opacity": 1,

        "creator": "T71VU8",

        "pattern": "solid",

        "description": "",

        "stroke-width": 2,

        "title": "Example Trail",

        "fill": "#FF0000",

        "stroke": "#FF0000",

        "class": "Shape",

        "updated": 1719687382578,

        "folderId": "54336a47-d75b-4268-b626-9315f3e59261"

      }

    }], "type": "FeatureCollection"}

## Sample GeoJSON with elevation

Coordinates (latitude and longitude) are decimal numbers in index [0] and [1] of `coordinates[]` respectively. Elevation is considered an input and must be pre-appended for the elevation chart and elevation details to be loaded. Elevation is passed in as a decimal number in the [2]nd index of `coordinates[]` for _all_ features.

`coordinates: [lat, long, elev]` 

I wrote a script to call the Google Maps Elevation API to retrieve elevation data for a set of GPS coordinates and append the elevation to the original GeoJSON input. The setup process is still a bit of PITA. Elevations are actually stored in a standardized database that you can access via APIs, such as Google's. Most, if not all, mapping tools do not bother exporting elevation data, since mapping on a 2D map does not factor in elevation, this data can simply be retrieved after the lat/long coordinates are exported.

Script to append elevation data to a GeoJSON file:

https://github.com/amccafferty42/geojson-elevation

Here is the output after running the script on the original file

    {"features": [{

      "geometry": null,

      "id": "179b5ea4-95d9-44f4-ae94-c95d3be6285b",

      "type": "Feature",

      "properties": {

        "creator": "T71VU8",

        "visible": true,

        "title": "Campsites",

        "class": "Folder",

        "updated": 1719687343133,

        "labelVisible": true

      }

    },

    {

      "geometry": null,

      "id": "54336a47-d75b-4268-b626-9315f3e59261",

      "type": "Feature",

      "properties": {

        "creator": "T71VU8",

        "visible": true,

        "title": "Trail",

        "class": "Folder",

        "updated": 1719687343131,

        "labelVisible": true

      }

    },

    {

      "geometry": null,

      "id": "d2b4bbd1-7f79-4c7c-94c8-1c7afe609b1c",

      "type": "Feature",

      "properties": {

        "creator": "T71VU8",

        "visible": true,

        "title": "Trailheads",

        "class": "Folder",

        "updated": 1719687343134,

        "labelVisible": true

      }

    },

    {

      "geometry": {

        "coordinates": [

          -80.0472,

          40.45939,

          2100.594970703125,

          0

        ],

        "type": "Point"

      },

      "id": "1c89f93f-4868-42ca-8dcb-6705ada55723",

      "type": "Feature",

      "properties": {

        "marker-symbol": "point",

        "creator": "T71VU8",

        "marker-color": "FF0000",

        "description": "",

        "title": "Example Trailhead 1",

        "marker-size": "1",

        "class": "Marker",

        "updated": 1719687375869,

        "folderId": "d2b4bbd1-7f79-4c7c-94c8-1c7afe609b1c",

        "marker-rotation": null

      }

    },

    {

      "geometry": {

        "coordinates": [

          -80.02829,

          40.44469,

          1898.144409179688,

          0

        ],

        "type": "Point"

      },

      "id": "e3cac00f-512c-4405-8ec9-7d41d9b972f9",

      "type": "Feature",

      "properties": {

        "marker-symbol": "point",

        "creator": "T71VU8",

        "marker-color": "FF0000",

        "description": "",

        "title": "Example Trailhead 2",

        "marker-size": "1",

        "class": "Marker",

        "updated": 1719687402030,

        "folderId": "d2b4bbd1-7f79-4c7c-94c8-1c7afe609b1c",

        "marker-rotation": null

      }

    },

    {

      "geometry": {

        "coordinates": [

          -80.03877,

          40.45239,

          2056.326416015625,

          0

        ],

        "type": "Point"

      },

      "id": "6cce7628-1b4b-4b5d-8885-c89802038f27",

      "type": "Feature",

      "properties": {

        "marker-symbol": "point",

        "creator": "T71VU8",

        "marker-color": "FF0000",

        "description": "",

        "title": "Example Campsite 1",

        "marker-size": "1",

        "class": "Marker",

        "updated": 1719687426331,

        "folderId": "179b5ea4-95d9-44f4-ae94-c95d3be6285b",

        "marker-rotation": null

      }

    },

    {

      "geometry": {

        "coordinates": [

          [

            -80.047202110291,

            40.459388939951,

            231.5773773193359

          ],

          [

            -80.047146481023,

            40.45941577723,

            228.5785980224609

          ],

          [

            -80.04715,

            40.45942,

            228.5611419677734

          ],

          [

            -80.04715,

            40.45942,

            228.5611419677734

          ],

          [

            -80.04728,

            40.45951,

            231.7974090576172

          ],

          [

            -80.04465,

            40.45755,

            224.9603118896484

          ],

          [

            -80.04465,

            40.45755,

            224.9603118896484

          ],

          [

            -80.04465,

            40.45755,

            224.9603118896484

          ],

          [

            -80.04179,

            40.45539,

            224.5872802734375

          ],

          [

            -80.041480155897,

            40.455069913117,

            224.4808807373047

          ],

          [

            -80.041480155897,

            40.455069913117,

            224.4808807373047

          ],

          [

            -80.041108026301,

            40.454685481716,

            224.1915283203125

          ],

          [

            -80.041108026301,

            40.454685481716,

            224.1915283203125

          ],

          [

            -80.03937,

            40.45289,

            228.0605163574219

          ],

          [

            -80.03937,

            40.45289,

            228.0605163574219

          ],

          [

            -80.03808,

            40.45178,

            233.3397674560547

          ],

          [

            -80.03757,

            40.45138,

            233.7153778076172

          ],

          [

            -80.03757,

            40.45138,

            233.7153778076172

          ],

          [

            -80.03687,

            40.45084,

            234.1039428710938

          ],

          [

            -80.03687,

            40.45084,

            234.1039428710938

          ],

          [

            -80.03628,

            40.45038,

            233.1835784912109

          ],

          [

            -80.03628,

            40.45038,

            233.1835784912109

          ],

          [

            -80.03368,

            40.44835,

            225.8460388183594

          ],

          [

            -80.03368,

            40.44835,

          ]

            225.8460388183594

          ],

          [

            -80.03187,

            40.44695,

            222.1837768554688

          ],

          [

            -80.03187,

            40.44695,

            222.1837768554688

          ],

          [

            -80.03169,

            40.44681,

            221.9512023925781

          ],

          [

            -80.03078,

            40.44622,

            221.8663482666016

          ],

          [

            -80.03051,

            40.44599,

            222.2062225341797

          ],

          [

            -80.03051,

            40.44599,

            222.2062225341797

          ],

          [

            -80.03014,

            40.44571,

            221.816162109375

          ],

          [

            -80.02988,

            40.44547,

            221.8613128662109

          ],

          [

            -80.02966,

            40.44531,

            221.4523773193359

          ],

          [

            -80.028471143284,

            40.444528999237,

            222.6386566162109

          ],

          [

            -80.02847,

            40.44453,

            222.6446533203125

          ],

          [

            -80.028288706094,

            40.444691869559,

            221.8269195556641

          ]

        ],

        "type": "LineString"

      },

      "id": "6bf55fa5-b0db-4122-9b26-13556a6114db",

      "type": "Feature",

      "properties": {

        "stroke-opacity": 1,

        "creator": "T71VU8",

        "pattern": "solid",

        "description": "",

        "stroke-width": 2,

        "title": "Example Trail",

        "fill": "#FF0000",

        "stroke": "#FF0000",

        "class": "Shape",

        "updated": 1719687382578,

        "folderId": "54336a47-d75b-4268-b626-9315f3e59261"

      }

    }], "type": "FeatureCollection"}

## Loading the trail

The application provides a list of trails for the user to choose. A trail can be added one-time by clicking `change trail`, then uploading the GeoJSON to the application. Pre-existing trails are stored in an array `trails[]` and are available to select in the drop down list.

# Route

A route is represented in GeoJSON format as:
1. a valid `FeatureCollection`
2. three (3) folders titled `Trail`, `Trailheads`, and `Campsites`
3. `Trail` will include a `LineString` feature composed of every coordinate of the `Full Trail`, as well as, individual `LineString`s for each day of traveling.
4. `Trailheads` will include  one or two `Marker` features as the start and end of the route.
5. `Campsites` will include zero or more `Marker` feature for each overnight stay along the route.