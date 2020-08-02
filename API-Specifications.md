# Config Controller

## GET

### `/config`
**Description:**
Responds with some of the values from the alexbox configuration file.

| Name | Format | Description |
|---|---|---|
| `ui_name` | String | The name displayed in the top left corner of the UI. |
| `ui_logo` | String | The file name of logo to be displayed in the top left corner of the UI. Logo should be stored in top-level of the static_files so it can be accessed at `/file_name_here.extension` |

**Sample Response:**
```
{
  "ui_name": "AlexBox",
  "ui_logo": "logo.png"
}
```

# Playnow Controller

## POST

### `/playnow`
**Description:**
Runs the provided command immediately without looking at database at all.

| Name | Format | Description |
|---|---|---|
| `command` | String | The command to be run. |

**Sample request:**
```
{
  "command": "echo 'hello'"
}
```

**Sample response:**
```
"Here goes nothing."
```

# Tile Controller

## GET

### `/tile`
**Description:**
Responds with a javascript array of all the tiles. 

| Name | Format | Description |
|---|---|---|
| `id` | Integer | The id of the tile. |
| `title` | String | Title to be displayed. |
| `mpv` | String | Usually an mpv command is stored here but its not validated.|
| `prempv` | String | Stores a command to be run before mpv command. **maybe removed** |
| `postmpv` | String | Stores a command to be run after mpv command. **maybe removed** |
| `loopmpv` | `yes` or `no` | Should mpv command be looped if it ends before duration. **maybe removed** |
| `shufflempv` | `yes` or `no` | Should mpv shuffle playback of a directory or something. **maybe removed** |
| `day` | `0` through `6` | Day on which the show is to be played. |
| `time` | `0` through `23.5` | Start time. Ones and Tenths places denote hour and half-hour respectively. Tenths place holds .0 and .5. |
| `duration` | `0` through `23.5` | Duration of tile. Ones and Tenths places denote hour and half-hour respectively. Tenths place holds .0 and .5. |
| `color` | `1-5` | Color of the tile. Used for grouping. Actual color determined by front-end CSS. | 

**Sample response:**
```
[
  {
    "id": 1,
    "title": "The Russians are Coming, The Russians are Coming",
    "mpv": "Run the russians are coming!!!!!!!!!",
    "prempv": "",
    "postmpv": "",
    "loopmpv": "no",
    "shufflempv": "no",
    "day": 3,
    "time": 12,
    "duration": 3,
    "color": 1
  },
  {
    "id": 2,
    "title": "NASA LIVE",
    "mpv": "NASSSAAA!!!",
    "prempv": "",
    "postmpv": "",
    "loopmpv": "no",
    "shufflempv": "no",
    "day": 6,
    "time": 0,
    "duration": 7,
    "color": 1
  }
]
```

### `/tile/current`
**Description**
Responds with the tile that should currently be playing.

| Name | Format | Description |
|---|---|---|
| `id` | Integer | The id of the tile. |
| `title` | String | Title to be displayed. |
| `mpv` | String | Usually an mpv command is stored here but its not validated.|
| `time` | `0` through `23.5` | Start time. Ones and Tenths places denote hour and half-hour respectively. Tenths place holds .0 and .5. |
| `duration` | `0` through `23.5` | Duration of tile. Ones and Tenths places denote hour and half-hour respectively. Tenths place holds .0 and .5. |
| `systemTime` | `00:00` through `23:59` | Current system time. Useful for determining when something else should be coming on soon. |

**Sample responses:**
1. Null response if nothing is playing.
```
```
2. Sample if something is playing.
```
{
  "id": 4,
  "title": "Streets of Fire",
  "mpv": "I bet you've never heard of this movie!",
  "time": 16,
  "duration": 2,
  "systemTime": "16:20"
}
```

## POST

### `/tile`
**Description:**
Used to add an array of tiles to the alexbox. Posted tiles cannot overlap each other or already existing tiles.

| Name | Format | Description |
|---|---|---|
| `title` | String | Title to be displayed. |
| `mpv` | String | Usually an mpv command is stored here but its not validated.|
| `prempv` | String | Stores a command to be run before mpv command. **maybe removed** |
| `postmpv` | String | Stores a command to be run after mpv command. **maybe removed** |
| `loopmpv` | `yes` or `no` | Should mpv command be looped if it ends before duration. **maybe removed** |
| `shufflempv` | `yes` or `no` | Should mpv shuffle playback of a directory or something. **maybe removed** |
| `day` | `0` through `6` | Day on which the show is to be played. |
| `time` | `0` through `23.5` | Start time. Ones and Tenths places denote hour and half-hour respectively. Tenths place holds .0 and .5. |
| `duration` | `0` through `23.5` | Duration of tile. Ones and Tenths places denote hour and half-hour respectively. Tenths place holds .0 and .5. |
| `color` | `1-5` | Color of the tile. Used for grouping. Actual color determined by front-end CSS. | 

**Sample request:**
```
[
  {
    "title": "The Russians are Coming, The Russians are Coming",
    "mpv": "Run the russians are coming!!!!!!!!!",
    "prempv": "",
    "postmpv": "",
    "loopmpv": "no",
    "shufflempv": "no",
    "day": 3,
    "time": 12,
    "duration": 3,
    "color": 1
  },
  {
    "title": "NASA LIVE",
    "mpv": "NASSSAAA!!!",
    "prempv": "",
    "postmpv": "",
    "loopmpv": "no",
    "shufflempv": "no",
    "day": 6,
    "time": 0,
    "duration": 7,
    "color": 1
  }
]
```

**Sample Response**
```
"Successfully created tiles"
```

## PUT

### `/tile`
**Description:**
Used to update an array of tiles in the alexbox. Updated tiles cannot overlap each other or already existing tiles.

| Name | Format | Description |
|---|---|---|
| `id` | Integer | The id of the tile to be updated. |
| `title` | String | Title to be displayed. |
| `mpv` | String | Usually an mpv command is stored here but its not validated.|
| `prempv` | String | Stores a command to be run before mpv command. **maybe removed** |
| `postmpv` | String | Stores a command to be run after mpv command. **maybe removed** |
| `loopmpv` | `yes` or `no` | Should mpv command be looped if it ends before duration. **maybe removed** |
| `shufflempv` | `yes` or `no` | Should mpv shuffle playback of a directory or something. **maybe removed** |
| `day` | `0` through `6` | Day on which the show is to be played. |
| `time` | `0` through `23.5` | Start time. Ones and Tenths places denote hour and half-hour respectively. Tenths place holds .0 and .5. |
| `duration` | `0` through `23.5` | Duration of tile. Ones and Tenths places denote hour and half-hour respectively. Tenths place holds .0 and .5. |
| `color` | `1-5` | Color of the tile. Used for grouping. Actual color determined by front-end CSS. | 

**Sample request:**
```
[
  {
    "id": "1"
    "title": "NOT The Russians are Coming, The Russians are Coming",
    "mpv": "I guess we don't have to run.",
    "prempv": "",
    "postmpv": "",
    "loopmpv": "no",
    "shufflempv": "no",
    "day": 3,
    "time": 12,
    "duration": 3,
    "color": 1
  },
  {
    "id": "2"
    "title": "I Can Dream About You",
    "mpv": "Play some tunes.",
    "prempv": "",
    "postmpv": "",
    "loopmpv": "no",
    "shufflempv": "no",
    "day": 6,
    "time": 0,
    "duration": 7,
    "color": 1
  }
]
```

**Sample Response**
```
"If I did update something it went well."
```

## DELETE

### `/tile`
**Description:**
Deletes the tile with associated id provided.

| Name | Format | Description |
|---|---|---|
| `id` | Integer | The id of the tile. |

**Sample request:**
```
[
  {
    "id": "1"
  },
  {
    "id": "3"
  }
]
```

**Sample response:**
```
"Deleted something, maybe?"
```