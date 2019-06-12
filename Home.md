# Home



# Track Naming

Since the type of binaural beat will already be obvious from its directory structure (e.g., alpha solfeggio tracks are in directories named as such), tracks are named after their frequencies. For example, `8.mp3` denotes a binaural beat of 8 Hz. For tracks having an additional frequency, such a base frequency or solfeggio frequency, it will be appended using an underscore (e.g., `8_180.mp3`).

# Structure

The `src` directory contains a file `data.json` having the following structure.
 
|Key|Optional|Data type|Explanation|Example|
|---|---|---|---|---|
|`waves`|No|`array` of `string`s|Subdirectory names corresponding to brain waves|`["alpha", "delta"]`|
 
Each of the subdirectories specified in `waves` (e.g., `src/alpha`) contains a file `data.json` having the following structure.

|Key|Optional|Data type|Explanation|Example|
|---|---|---|---|---|
|`minFrequency`|No|`number`|Starting frequency in Hz of the wave|`8`|
|`maxFrequency`|No|`number`|Ending frequency in Hz of the wave|`12`|
|`explanation`|No|`string`|An explanation on what the wave is|`"Alpha brain waves are considered relaxed brainwave activity."`|
|`types`|No|`array` of `string`s|Subdirectory names corresponding to the type of binaural beat|`["isochronic", "pure"]`|
|`benefits`|No|`array` of `string`s|Benefits of the brain wave|`["Relaxed body and mind", "Higher levels of creativity"]`|

Each of the subdirectories specified in `types` (e.g., `src/alpha/isochronic`) contains a file `data.json` having the following structure.

|Key|Optional|Data type|Explanation|Example|
|---|---|---|---|---|
|`ranges`|No|`array` of `object`s|Metadata for each binaural beat|`{"frequency": 10, "effect": "More intense meditation"}`|

`ranges` has the following structure.

|Key|Optional|Data type|Explanation|Example|
|---|---|---|---|---|
|`frequency`|No|`number`|Frequency in Hz|`10`|
|`effect`|Yes|