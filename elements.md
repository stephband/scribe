# Music HTML

## Elements

## Symbol elements

| Element        | Attribute    | Description                                     |
| :------------- | :----------- | :---------------------------------------------- |
| `<music-rest>` | `beat`       | Beat of rest inside a `<music-bar>`.            |
|                | `duration`   | Duration of rest in beats.                      |
|                | `pitch`      | **Optional** Places rest vertically centred on a given pitch. |
|                | `voice`      | **Optional** Places rest vertically centred on a staff voice. |
| `<music-barrepeat>` | `count` | Number of repeated bars: `1`, `2`, or `4`.      |
|                | `voice`      | **Optional** Places repeat symbol vertically centred on a staff voice. |
| `<music-acci>` | `beat`       | Beat of accidental inside a `<music-bar>`. Omitted for key-signature accidentals. |
|                | `pitch`      | Pitch name, eg. `F♯4`, places the accidental vertically inside a `<music-stave>` and selects its glyph. Octave number is omitted for key signature accidentals. |
|                | `voice`      | **Optional** Voice name for multi-voice staves. |
| `<music-beam>` | `beat`       | Beat of beam start inside a `<music-bar>`.      |
|                | `duration`   | Duration of beam in beats.                      |
|                | `pitch`      | Pitch name anchoring the beam vertically inside a `<music-stave>`. Actual position also depends on `stem` direction. |
|                | `divisor`    | **Optional** Subdivision level for sub-beams (e.g. `16`, `32`). |
|                | `stem`       | **Optional** `"up"` or `"down"`. Where omitted stem defaults to `"down"`. |
|                | `voice`      | **Optional** Voice name for multi-voice staves. |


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
