After the scouting session, we calculate the totals and averages for each of the game element stats. Then we prepare the data inside of a `Match` object to be uploaded to the [WB-Database](https://github.com/johnpanos/wb-database).

## Scouting-End Calculations

After the match ends, we calculate game element totals and average in the initialization state of `breakdown_page.dart`

## Match Object

The `Match` object is based on two separate objects which are combined together right before upload. One is the main part of the `Match` Object (seen below), and the other being the `MatchData` object

### Main Object

```dart
{
  // General Info
  "regionalKey": "2019cadm",
  "matchNumber": 12,
  "teamKey": 3256,
  "alliance": "Blue",
  // Average Stats
  "averageHatch": 0,
  "averageCargo": 0,
  "hatchCount": 0,
  "cargoCount": 0
  // Placeholder for MatchData Object
  "matchData": {}
}
```

### MatchData Object

### Final Object

```Dart
{
  "regionalKey": "2019cadm",
  "matchNumber": 12,
  "teamKey": 3256,
  "alliance": "Blue",
  "matchData": {
    "hatch": [
      {
        "pickup": "Human Player Station",
        "dropOff": "Rocket Lvl 2",
        "pickupTime": 2.538,
        "cycleTime": 8.272
      },
      {
        "pickup": "Human Player Station",
        "dropOff": "Rocket Lvl 2",
        "pickupTime": 18.827,
        "cycleTime": 16.892
      },
      {
        "pickup": "Human Player Station",
        "dropOff": "Rocket Lvl 2",
        "pickupTime": 66.001,
        "cycleTime": 8.863
      },
      {
        "pickup": "Human Player Station",
        "dropOff": "Rocket Lvl 2",
        "pickupTime": 120.125,
        "cycleTime": 7.078
      }
    ],
    "cargo": [
      {
        "pickup": "Ground",
        "dropOff": "Dropped",
        "pickupTime": 38.806,
        "cycleTime": 9.884
      },
      {
        "pickup": "Human Player Station",
        "dropOff": "Rocket Lvl 3",
        "pickupTime": 111.112,
        "cycleTime": 6.302
      }
    ],
    "disconnect": [
      {
        "startTime": 84.443,
        "duration": 9.56
      }
    ],
    "foul": [
      {
        "time": 98.251,
        "reason": "Kashyap was being bad"
      }
    ],
    "climb": [
      {
        "time": 131.569,
        "cycleTime": 5.696,
        "habLevel": 0,
        "canSupport": false,
        "dropped": true
      },
      {
        "time": 139.024,
        "cycleTime": 5.129,
        "habLevel": 0,
        "canSupport": true,
        "dropped": false
      }
    ],
    "auto": {
      "habLevel": 2,
      "time": 1.7,
      "crossed": true
    }
  },
  "averageHatch": 0,
  "averageCargo": 0,
  "hatchCount": 0,
  "cargoCount": 0
}
```