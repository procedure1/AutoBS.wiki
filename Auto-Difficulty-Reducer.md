## Auto Difficulty Reducer

Automated version of the DiffReducer mod by Kylemc. Thanks again, Kyle! This new version is automated to reduce difficulty on all maps above the note per second threshold that a user sets. Set it and forget it! It is also designed to attempt to keep a map's rhythmic structure as much as possible. It's not perfect! This reduces difficulty by removing notes. Complex swing patterns are still difficult even with reduced note quantity. Sorry to the genius mappers out there! But at least this gives more toddlers like me a chance to play your awesome maps... Disables score submission if map is altered.

<p align="center"><img src="https://raw.githubusercontent.com/procedure1/AutoBS/bs-1.42/images/Beat-Saber-AutoBS-Mod-Auto-Difficulty-Reducer.gif" alt="AutoBS Auto Difficulty Reducer"></p>

| Option                       | Description |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Enable For All Maps** | Default: **FALSE**. When TRUE, this will reduce high note per second moments for any map no matter how low the average NPS is. When FALSE, will not affect maps when their average NPS is lower than your preferred NPS. |
| **Preferred Final NPS** | Default: **4 nps**. Evaluates the notes per second moment to moment during a map and will remove notes to achieve the preferred NPS during those periods. Does not affect areas of maps when NPS is lower than the preferred NPS. Disables score submission if any notes are removed. 0 is OFF. |