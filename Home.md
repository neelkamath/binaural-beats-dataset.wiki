- [Dataset structure](https://github.com/neelkamath/binaural-beats-dataset/wiki/Structure)
- [How to name tracks](https://github.com/neelkamath/binaural-beats-dataset/wiki/Tracks)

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