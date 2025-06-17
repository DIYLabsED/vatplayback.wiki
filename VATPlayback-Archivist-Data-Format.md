## VATPlayback Archivist Data Format 0 (.vparch)

### Format
A .vparch file contains plaintext JSON. Metadata describes everything the playback tool needs to read the recorded network data. Network data contains an array of data frames, each frame containing an array of tracked aircraft.

<br>

### Metadata

**`formatVersion`** *(`int`, required)*
A natural number that unambiguously identifies the format the archive is encoded with. This number starts at 0, and is incremented with each new `.vparch` format.

**`archivistName`** *(`string`, optional)*
A human-readable string the player can display.

**`numFrames`** *(`int`, optional)*
Number of data frames in this archive.


<br>


### Network Data

**`frames`** *(`JSON array`, required)*
An array of network data frames.

### Data Frames

Each frame is a JSON object. Metadata describes the time the frame was taken. An array contains aircraft.

**`timestamp`** *(`int`, required)*
Contains the `update` field from the VATSIM data.

**`aircrafts`** *(`JSON Array`, required)*
An array containing all aircraft being tracked.

<br>

### Aircraft Array

**`callsign`** *(`string`, required)*
Callsign of aircraft.

**`cid`** *(`int`, required)*
Pilot ID.

**`typecode`** *(`string`, required)*
Typecode of aircraft. Taken from `aircraft_short` field.

**`lat`** *(`string`, required)*
Latitude coordinate of aircraft. 

**`lon`** *(`string`, required)*
Longitude coordinate of aircraft.

**`altitude`** *(`string`, required)*
Altitude of aircraft.

**`groundspeed`** *(`int`, required)*
Ground speed of aircraft.

**`heading`** *(`int`, required)*
Heading of aircraft.

**`squawkcode`** *(`string`, required)*
Squawk code (transponder code) of aircraft.

**`departure`** *(`string`, required)*
ICAO code of departure airport.

**`arrival`** *(`string`, required)*
ICAO code of arrival airport.


### Example 

```json
{

  "metadata" : {

    "formatVersion" : "0",
    "archivistName" : "VATPlayback Archvist",
    "numFrames" : 1

  },

  "frames" : [

    {

      "timestamp" : 20250617042844,

      "aircrafts" : [

        {
          "callsign" : "AAL123",
          "cid" : "1234567",
          "typecode" : "A20N",
          "lat" : "28.6025",
          "lon" : "-77.77888",
          "altitude" : "35000",
          "groundspeed" : "450",
          "heading" : "270",
          "squawkcode" : "1234",
          "departure" : "KJFK",
          "arrival" : "KLAX"


        },

        {
          "callsign" : "EWG456",
          "cid" : "7654321",
          "typecode" : "A20N",
          "lat" : "53.62869",
          "lon" : "9.99758",
          "altitude" : "5000",
          "groundspeed" : "200",
          "heading" : "90",
          "squawkcode" : "5678",
          "departure" : "EDDH",
          "arrival" : "EDDM"

        }

      ]

    }

  ]

}
```