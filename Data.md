[GeoJSON](https://geojson.org/) is the data structures this application uses as both an input and output.

_Note: in hindsight, this project should have been written in TypeScript, but uses type-less JavaScript instead._

# Trails & Routes

At the highest level, this application takes in a `trail` and outputs a `route`. 

A `trail` is a data structure representing an entire trail. Effectively, its a GPS file made up a series of coordinates. Each coordinate is like a node. Connecting nodes makes line, which is how a `LineString` GeoJSON feature can be visualized. A `Point` feature is simply a single coordinate pair. A GeoJSON object with a `LineString` feature with its associated `Point` features (trailheads and campsites) compose a `trail`.

A `route` is the resulting output made by running a route generation algorithm on the inputting `trail`. Variables include input by the user, such as the number of days the route should take, or the number of miles each day should be traveled between two trailheads. A `route` can can also be represented as a GeoJSON object, the key difference when compared to the trail GeoJSON is that it only includes a start and end trailhead, a campsite for each planned night, and a series of lines (routes) for each day of traveling.

# Trail

A `trail` is a data structure representing an entire trail.

## Format

A `trail` is represented in GeoJSON format as a `FeatureCollection` including:
1. A `Trail` `Folder` feature that contains _one_ `LineString` feature composed of all the coordinates of the trail
2. A `Trailheads` `Folder` feature that contains _two or more_ `Point` features to serve as the start and end of the route
3. A `Campsites` `Folder` feature that contains _one or more_ `Point` feature(s) for each overnight stay along the route

_Notes:_ 

* _the coordinates of each `Point` must be on trail, or the app will not recognize it as valid_
* _creating all of the above features is easiest using [CalTopo](https://caltopo.com) and exporting to GeoJSON format_

## Sample Trail GeoJSON without elevation

Here is an "Example Trail" exported to GeoJSON directly from CalTopo: 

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
            -80.04720,
            40.45938
          ],
          [
            -80.04714,
            40.45941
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

## Sample Trail GeoJSON with elevation

Coordinates (latitude and longitude) are decimal numbers in index [0] and [1] of `coordinates[]` respectively. Elevation is considered an input and must be pre-appended for the elevation chart and elevation details to be loaded. Elevation is passed in as a decimal number in the [2]nd index of `coordinates[]` for _all_ features.

`coordinates: [lat, long, elev]` 

I wrote a script to call the Google Maps Elevation API to retrieve elevation data for a set of GPS coordinates and append the elevation to the original GeoJSON input. The setup process is still a bit of PITA. Elevations are actually stored in a standardized database that you can access via APIs, such as Google's. Most, if not all, mapping tools do not bother exporting elevation data, since mapping on a 2D map does not factor in elevation, this data can simply be retrieved after the lat/long coordinates are exported.

Script to append elevation data to a GeoJSON file:

https://github.com/amccafferty42/geojson-elevation

Here is the same "Example Trail" exported to GeoJSON directly from CalTopo and running the elevation script:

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
            -80.04720,
            40.45938,
            231.57737
          ],
          [
            -80.04714,
            40.45941,
            228.57859
          ],
          [
            -80.04715,
            40.45942,
            228.56114
          ],
          [
            -80.04715,
            40.45942,
            228.56114
          ],
          [
            -80.04728,
            40.45951,
            231.79740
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

A `route` is a data structure representing an itinerary for either a section or the entirety of a trail

## Format

A `route` is represented in GeoJSON format as a `FeatureCollection` including:

1. A `Trail` `Folder` feature that contains _one_ `LineString` feature composed of every coordinate of the `Full Trail`, as well as an individual `LineString` for each day of traveling
2. A `Trailheads` `Folder` feature that contains _two_ `Point` features to serve as the start and end of the route
3. A `Campsites` `Folder` feature that contains _zero or more_ `Point` features for each overnight stay along the route

## Sample Route GeoJSON output

Here is an "Example Trail" exported directly from Trailtuner: 

    {"features": [{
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
      "geometry": {
        "coordinates": [
          -80.0472,
          40.45939,
          2100.594970703125,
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
        "marker-rotation": null,
        "distance": 0,
        "elevation": 231.5773773193359,
        "elevationGain": 0,
        "elevationLoss": 0
      }
    },
    {
      "geometry": {
        "coordinates": [
          -80.0472,
          40.45939,
          2100.594970703125,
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
        "marker-rotation": null,
        "distance": 0,
        "elevation": 231.5773773193359,
        "elevationGain": 0,
        "elevationLoss": 0
      }
    },
    {
      "geometry": {
        "coordinates": [
          -80.02829,
          40.44469,
          1898.144409179688,
          2.346022393003848,
          2.346022393003848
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
        "marker-rotation": null,
        "distance": 2.346022393003848,
        "elevation": 222.6386566162109,
        "elevationGain": 3707.1033477783203,
        "elevationLoss": 3716.0420684814453
      }
    },
    {
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [
            -80.0472,
            40.45939,
            2100.594970,
            0,
            0
          ],
          [
            -80.0472,
            40.45967,
            2101.59497,
            0,
            0
          ]
        ]
      },
      "properties": {
        "stroke-opacity": 1,
        "creator": "T71VU8",
        "pattern": "solid",
        "description": "",
        "stroke-width": 2,
        "title": "Day 1",
        "fill": "#FF0000",
        "stroke": "#FF0000",
        "class": "Shape",
        "updated": 1719687382578,
        "folderId": "54336a47-d75b-4268-b626-9315f3e59261",
        "date": "Mon, 7/1/24",
        "elevationGain": 0,
        "elevationLoss": 0
      },
      "type": "Feature"
    },
    {
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [
            -80.0472,
            40.45939,
            2100.594970703125,
            0,
            0
          ],
          [
            -80.047146481023,
            40.45941577723,
            228.5785980224609,
            0.006328421833432172,
            0.006328421833432172
          ],
          [
            -80.04715,
            40.45942,
            228.5611419677734,
            0.006884677409546043,
            0.006884677409546043
          ],
          [
            -80.04715,
            40.45942,
            228.5611419677734,
            0.006884677409546043,
            0.006884677409546043
          ],
          [
            -80.04728,
            40.45951,
            231.7974090576172,
            0.02210285093748887,
            0.02210285093748887
          ]
        ]
      },
      "properties": {
        "stroke-opacity": 1,
        "creator": "T71VU8",
        "pattern": "solid",
        "description": "",
        "stroke-width": 2,
        "title": "Day 2",
        "fill": "#FF0000",
        "stroke": "#FF0000",
        "class": "Shape",
        "updated": 1719687382578,
        "folderId": "54336a47-d75b-4268-b626-9315f3e59261",
        "date": "Tue, 7/2/24",
        "elevationGain": 0,
        "elevationLoss": 0
      },
      "type": "Feature"
    },
    {
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [
            -80.0472,
            40.45939,
            2100.594970703125,
            0,
            0
          ],
          [
            -80.047146481023,
            40.45941577723,
            228.5785980224609,
            0.006328421833432172
          ],
          [
            -80.04715,
            40.45942,
            228.5611419677734,
            0.006884677409546043
          ],
          [
            -80.04715,
            40.45942,
            228.5611419677734,
            0.006884677409546043
          ],
          [
            -80.04728,
            40.45951,
            231.7974090576172,
            0.02210285093748887
          ]
        ]
      },
      "properties": {
        "stroke-opacity": 1,
        "creator": "T71VU8",
        "pattern": "solid",
        "description": "",
        "stroke-width": 2,
        "title": "Full Route",
        "fill": "#FF0000",
        "stroke": "#FF0000",
        "class": "Shape",
        "updated": 1719687382578,
        "folderId": "54336a47-d75b-4268-b626-9315f3e59261"
      },
      "type": "Feature"
    }], "type": "FeatureCollection"}

The `Trail` folder now contains several `LineString` features, each with a sequential `"title": "Day #"`. Combining each days' `LineString` features would be the same as the `LineString` with `"title": "Full Route"`.

You will also notice some additional coordinates generated in the output of index [3] and [4] of `coordinates[]`. A number representing `distance in kilometers` from an arbitrary starting trailhead (i.e. distance = 0) is stored in index `[3]`. Sometimes, that number needs to be `adjusted distance in kilometers` whenever a loop route wraps around the arbitrary starting trailhead. These numbers are only relevant to the Trailtuner application and are only used in generating the 2D elevation chart.
