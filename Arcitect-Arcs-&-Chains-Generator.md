## Arcitect

`Arcitect` automatically adds arcs and chains to maps that don't have them. Not as good as a human, of course! But better than nothing. Long-duration chains are available, but the slices can become difficult to hit when chains get too long. ***HINT: Set `Arc Rotation Mode` to `No Restrictions` for more challenging arcs.***

<p align="center"><img src="https://raw.githubusercontent.com/procedure1/AutoBS/bs-1.42/images/Beat-Saber-AutoBS-Mod-Auto-Arcs-Chains-Walls-Lights.gif" alt="AutoBS Auto Arcs Chains Walls Lights"></p>

- NOTE: Arcs and Chains added to a map would change the scoring, so I have disabled score submission for maps with generated chains.

## Arcitect – Arcs

Generates Arcs if they do not exist already in a map. This alters scoring, so scoring will be disabled. These are based on notes.

| Option                        | Description                                                                                                                                                                                                                                                                                |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Arc Rotation Mode**         | Default: **Net Zero**. Controls how arcs behave during rotations. **Force Zero** disables rotations during arcs. **Net Zero** allows rotations that sum to net 0° over the arc duration. **No Restrictions** allows full rotations during arcs, which can be more challenging. * ***No Restrictions is more challenging and more fun!***|
| **Arc Swing Mode**  | Default: **Curated 90, 135 & 180**. 'Curated' means some perhaps awkward 90° and 135° swings between head and tail note cut directions have been restricted (some upward tail cut directions have been disallowed). 'All' means any combination of note cut directions are allowed which can produce some awkward swings. **Curated 135 & 180** is the easiest mode. **Curated 90, 135 & 180** is more challenging.                                                |
| **Pref Count per Minute** | Default: **12**. Attempts to create this many arcs per minute. This is an aspiration only and could create many more or less than this number.                                                                                                     |
| **Min Duration**       | Default: **0.9 s**. Shortest allowed arc duration. This value may be relaxed internally if needed to better match your preferred arc count.                                                                                                                                                |
| **Max Duration**       | Default: **2.5 s**. Longest allowed arc duration. Longer arcs than this will not be generated.                                                                                                                                                                                             |

NOTE: The JSON config file has an `AllowArcHeadDotNotes` and `AllowArcTailDotNotes` setting not available in the menus if you want dot notes to produce arcs.

## Arcitect – Chains

Generates Chains if they do not already exist in a map. This alters scoring, so scoring will be disabled. These are based on notes.

| Option                          | Description                                                                                                                                        |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Pref Count per Minute** | Default: **10**. Attempts to create this many chains per minute. This is an aspiration only and could create many more or less than this number. To create more chains, reduce `Chain Time Bumper` and reduce arcs or turn them off.     |
| **Chain Time Bumper**           | Default: **0.2 s**. Minimum allowed time between a chain and surrounding notes. |
| **Enable Long Chains**          | Default: **True**. Enables long chains that behave similarly to arcs in terms of duration and feel.
| **Long Chain Max Duration**     | Default: **0.35 s**. Maximum allowed duration for a chain. Chain slices become awkward to hit on longer chains.        |