## Table Layout
| Column Name | SQLite Type | Constraints | Description |
|---|---|---|---|	
| id | INTEGER | NOT NULL PRIMARY KEY AUTOINCREMENT | Id of the tile. |
| title | TEXT | NOT NULL | Title of the tile. |
| mpv | TEXT | NOT NULL | MPV command to be run to play media.|
| prempv | TEXT | NOT NULL | Command to be run before playing media. **maybe removed** |
| postmpv | TEXT | NOT NULL | Command to be run after playing media. **maybe removed** |
| loopmpv | TEXT | NOT NULL | Should MPV loop media if playback stops before duration. Should only be `yes` or `no`. **maybe removed** |
| shufflempv | TEXT | NOT NULL | Should MPV shuffle media if playing a directory or something. Should only be `yes` or `no`. **maybe removed**  |
| day |	INTEGER | NOT NULL | Day on which media is to be played. Should only be 0 through 6. |
| time | TEXT | NOT NULL | Time at which media is to be played. Stored in following format `yyyy-mm-dd hh:mm:ss`. The date should always be `1970-01-01`. The minutes should always be `30` or `00` and the seconds should always be `00`. |
| duration | REAL | NOT NULL | Duration for which the media is to be played. Stored as a float. Ones place denotes hour from `0` through `23` and tenths place denotes half-hour and it should only ever be `.0` and `.5` to represent `00` and `30` respectively.|
| color | INTEGER | NOT NULL | Can be set to differentiate between tiles on the frontend. The frontend is responsible for providing the colors. Colors supported by frontend are `1 - 5` |