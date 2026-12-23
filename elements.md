# Music HTML


## Structural elements

| Element             | Attribute      | Description                           |
| :------------------ | :------------- | :------------------------------------ |
| `<music-bar>`       | `beat`         | Beat of bar inside of `<music-html>` document. |
|                     | `divisions`    | Metric divisions.                     |
|                     | `duration`     | Duration in beats.                    |
| `<music-staff>`     |                |                                       |


## Symbol elements

| Element             | Attribute      | Description                           |
| :------------------ | :------------- | :------------------------------------ |
| `<music-rest>`      | `beat`         | Beat of rest inside a `<music-bar>`.  |
|                     | `duration`     | Duration of rest in beats.            |
|                     | `pitch`        | **Optional** Pitch name, places rest vertically on a given pitch inside a `<music-stave>`. |
|                     | `voice`        | **Optional** Places rest vertically centred on a staff voice inside a `<music-stave>`. |
| `<music-barrepeat>` | `count`        | Number of repeated bars: `1`, `2`, or `4`. |
|                     | `voice`        | **Optional** Places repeat symbol vertically centred on a staff voice. |
| `<music-acci>`      | `beat`         | Beat of accidental inside a `<music-bar>`. Omitted for key-signature accidentals. |
|                     | `pitch`        | Pitch name, eg. `F♯4`, places the accidental vertically inside a `<music-stave>` and selects its glyph. Octave number is omitted for key signature accidentals. |
|                     | `voice`        | **Optional** Voice name for multi-voice staves. |
| `<music-beam>`      | `beat`         | Beat of beam start inside a `<music-bar>`. |
|                     | `duration`     | Duration of beam span in beats.       |
|                     | `pitch`        | Pitch name anchoring the beam vertically inside a `<music-stave>`. (Final position also depends on `stem`.) |
|                     | `divisor`      | **Optional** Subdivision level for sub-beams (e.g. `16`, `32`). |
|                     | `stem`         | **Optional** `"up"` or `"down"`. Where omitted stem direction is set automatically. |
|                     | `voice`        | **Optional** Voice name for multi-voice staves. |
| `<music-clef>`      | `type`         | Clef type `"treble"`, `"treble-up"`, `"treble-down"`, `"alto"`, `"tenor"`, `"bass"`, `"drum"`, or `"percussion"`. |
| `<music-key>`       | `key`          | TBD.                                  |
| `<music-time>`      | `signature`    | Time signature, eg. `"4/4"`, `"12/8"`, `"common"`, `"C"` or `"cut"`. |
| `<music-accent>`    | `type`         | Articulation type `"accent"`, `"marcato"`, `"staccato"`, `"staccatissimo"`, `"wedge"`, or `"tenuto"`. Defaults to `"accent"`. |
|                     | `beat`         | Beat of accent inside a `<music-bar>`. Omit when nested inside a note element. |
|                     | `pitch`        | **Optional** Pitch name placing the accent vertically inside a `<music-stave>`. |
|                     | `stem`         | **Optional** `"up"` or `"down"`. Where omitted stem direction is set automatically. |
|                     | `voice`        | **Optional** Voice name for multi-voice staves. |
| `<music-tie>`       | `beat`         | Beat of tie start inside a `<music-bar>`. |
|                     | `duration`     | Duration of tie span in beats.        |
|                     | `pitch`        | Pitch name placing the tie vertically inside a `<music-stave>`. |
|                     | `stem`         | **Optional** `"up"` (curves downward) or `"down"` (curves upward). |
|                     | `voice`        | **Optional** Voice name for multi-voice staves. |


*Pitch names accept both unicode musical symbols `♭`, `♯`, `𝄫`, `𝄪`, `♮` and
homoglyphs `b`, `#`, `bb` `##`.


<!-- POSSIBLE NOTE GROUP
<music-note beat="1" duration="1" stem="up">
    <music-ledge></music-ledge>
    <music-acci pitch="F♯4"></music-acci>
    <music-head pitch="F♯4"></music-head>
    <music-head pitch="A5"></music-head>
    <music-accent></music-accent>
</music-note>
-->
