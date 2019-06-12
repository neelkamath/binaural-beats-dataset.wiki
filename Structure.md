The `Optional` column in the following tables denotes whether the key will always be present in the JSON.

There are five directories in the `src` directory: `alpha`, `beta`, `delta`, `gamma`, and `theta`. Each of the directories in the `src` directory have the following structure.

|Key|Optional|Data type|Explanation|Example|
|---|---|---|---|---|
|`minFrequency`|No|`number`|Wave's starting frequency in Hz|`8`|
|`maxFrequency`|No|`number`|Wave's ending frequency in Hz|`12`|
|`explanation`|No|`string`|Explanation of the wave's effects|`"Alpha brain waves are considered relaxed brainwave activity."`|
|`types`|No|`array` of `string`s|These are the subdirectory names corresponding to the type of binaural beat. At least one, and at-most three, of the `string`s specified in the example `array`.|`["isochronic", "pure", "solfeggio"]`|
|`benefits`|No|`array` of `string`s|Benefits of the brain wave|`["Relaxed body and mind", "Higher levels of creativity"]`|

Each of the subdirectories specified in `types` (e.g., `src/alpha/isochronic`) contains a directory `tracks` containing binaural beats, and a file `data.json` having one of the following structures (based on which directory it is in).
- `isochronic` Directory

  |Key|Optional|Data type|Explanation|Example|
  |---|---|---|---|---|
  |`ranges`|No|`array` of `object`s|Metadata for each binaural beat|`{"frequency": 10, "effect": "More intense meditation"}`|

  `ranges` has the following structure.

  |Key|Optional|Data type|Explanation|Example|
  |---|---|---|---|---|
  |`frequency`|No|`number`|Frequency in Hz|`10`|
  |`effect`|Yes|`string`|Effect|`"More intense meditation"`|
  |`name`|No|`string`|Name of track in `tracks` directory|`"10.mp3"`|
- `pure` Directory

  |Key|Optional|Data type|Explanation|Example|
  |---|---|---|---|---|
  |`ranges`|No|`array` of `object`s|Metadata for each binaural beat|`{"minFrequency": 12, "maxFrequency": 14}`|

  `ranges` has the following structure.

  |Key|Optional|Data type|Explanation|Example|
  |---|---|---|---|---|
  |`minFrequency`|No|`number`|Starting frequency in Hz for this subrange|`12`|
  |`maxFrequency`|No|`number`|Ending frequency in Hz for this subrange|`14`|
  |`baseFrequency`|Yes|`number`|Base frequency in Hz|`200`|
  |`effects`|Yes|`array` of `string`s|Effects|`["Centering, mental stability."]`|
  |`name`|No|Name of track in `tracks` directory|`"12_200.mp3"`|

- `solfeggio` Directory

  |Key|Optional|Data type|Explanation|Example|
  |---|---|---|---|---|
  |`ranges`|No|`array` of `object`s|Metadata for each binaural beat|`{"binauralBeatFrequency": 12, "solfeggioFrequency": 396, "effect": "Designed to ease you into a state of mental awareness"}`|

  `ranges` has the following structure.

  |Key|Optional|Data type|Explanation|Example|
  |---|---|---|---|---|
  |`binauralBeatFrequency`|No|`number`|Frequency in Hz of the binaural beat|`12`|
  |`solfeggioFrequency`|No|`number`|Frequency in Hz of the solfeggio|`396`|
  |`effect`|Yes|`string`|Effect|`"Designed to ease you into a state of mental awareness"`|
  |`name`|No|`string`|Name of track in `tracks` directory|`"12_396.mp3"`|