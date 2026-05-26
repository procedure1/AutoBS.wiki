## Auto Difficulty Reducer

Automated version of the DiffReducer mod by Kylemc. Thanks again, Kyle! Set it and forget it! The consequence is this alters the original map! Sorry to all the great mappers. But now novices can play most any map! Disables score submission if map is altered.

| Option                       | Description |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Enable For All Maps** | Default: **FALSE**. When TRUE, this will reduce high note per second moments for any map no matter how low the average NPS is. When FALSE, will not affect maps when their average NPS is lower than your preferred NPS. |
| **Preferred Final NPS** | Default: **4 nps**. Evaluates the notes per second moment to moment during a map and will remove notes to achieve the preferred NPS during those periods. Does not affect areas of maps when NPS is lower than the preferred NPS. Disables score submission if any notes are removed. 0 is OFF. |