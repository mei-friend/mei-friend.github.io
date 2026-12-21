---
title: MEI toolbox
description: Validating, checking, converting, and otherwise processing an entire encoding
permalink: /docs/basic/meitoolbox/
layout: page
---

# MEI toolbox

The MEI toolbox collects the functions that work on an encoding as a whole: validating and checking it, converting between attributes and elements, renumbering measures, handling identifiers, and more. Each function has its own tab. 

Many of these functions used to be found in the `Manipulate` menu or in the settings panel. Functions for single, selected elements are still in the [`Manipulate` menu]({{ site.baseurl }}/docs/basic/manipulating).

<figure class="fullwidth">
    <div class="figure-title">Fig.&thinsp;1: The MEI toolbox.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/meitoolbox/overview.png" 
            alt="mei-friend with the notation on the left, and the editor with the MEI toolbox below it on the right" />
    <figcaption class="figure-caption">The MEI toolbox below the editor. The <span class="code">Check</span> tab lists three notes whose gestural accidentals do not match the key signature.</figcaption>
</figure>

| Tab | What it does |
| --- | --- |
| [Validate](#validate) | validates the encoding against its schema |
| [Check](#check) | finds inconsistent accidentals, measure durations, and links |
| [Convert](#convert) | turns attributes into elements and vice versa |
| [Renumber](#renumber) | renumbers the measures |
| [Ids](#ids) | adds, changes, or removes `@xml:id` attributes |
| [Reformat](#reformat) | writes the encoding anew, with tidy formatting |
| [Lyrics](#lyrics) | edits the text of a whole verse |
| [Transpose](#transpose) | transposes the notation |
| [Expand](#expand) | writes out repeats |
| [Facsimile](#facsimile) | links the encoding to page images |

## Working with the toolbox

Open and close the toolbox with its icon at the top right of the window (see Fig.&thinsp;2) or with `View -> MEI toolbox`. Keyboard shortcuts of the functions below also open it, as does a click on the [validation status icon]({{ site.baseurl }}/docs/basic/validation/#schema-validation). 

<figure class="thirdwidth">
    <div class="figure-title">Fig.&thinsp;2: Toolbox icon.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/meitoolbox/icon.png" 
            alt="Row of panel icons at the top right of the mei-friend window, with the toolbox icon outlined in red" />
    <figcaption class="figure-caption">The toolbox icon, second from the left among the panel icons.</figcaption>
</figure>

By default, the toolbox sits below the editor. Use `View -> MEI toolbox top`, `bottom`, `left`, or `right` to move it, and drag the grey bar between toolbox and editor to resize it. Tabs that do not fit are in the menu to the right of the tabs.

Most tabs have the same structure: options at the top, and a list of results below.

- **Go to a result:** Click on an entry to jump to the element in the editor.
- **Filter results:** Type into the field to show only the entries that contain your text.
- **Test:** Where this button is available, it lists what would change without changing the encoding.
- **Run again:** Repeats the last run. If you have edited the encoding since then, a note says that the results may be outdated.

Changes made by the toolbox can be taken back with `Undo`.

## Validate

This tab shows the validation report: the messages of the schema validation and of the Schematron validation, each with the time and duration of the run. Click on a message to go to its line in the encoding.

The options are the same as in the [editor settings]({{ site.baseurl }}/docs/basic/settings/#editor-behavior). The `Validate` button is only needed, and only active, when `Auto validation` is switched off. See [Validation]({{ site.baseurl }}/docs/basic/validation) for details.

<figure class="twothirdswidth">
    <div class="figure-title">Fig.&thinsp;3: Validation report.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/meitoolbox/validate.png" 
            alt="Validate tab with one message of the schema validation and one of the Schematron validation" />
    <figcaption class="figure-caption">The schema validation reports a pitch name that does not exist in MEI, and the Schematron validation a slur without an end.</figcaption>
</figure>

## Check

Choose what to check and press `Check`. Where mei-friend can correct an issue, the entry has a `Fix` button. `Ignore` sets an entry aside; press it again to bring the entry back. `Fix all` corrects all entries that are not ignored. If you have filtered the list, the button only applies to the entries shown.

### Accidentals (@accid.ges)

In MEI, the written accidental of a note (`@accid`) and the key signature are independent of how the note sounds. The sounding accidental is encoded separately, in `@accid.ges`. It depends on the key signature, on other accidentals in the same measure, and on ties, so it is easily wrong or forgotten. 

This check compares each note with its context and lists missing, wrong, and redundant `@accid.ges`. The keyboard shortcut is `CTRL - SHIFT - C`.

### Measure durations (@metcon)

Finds measures that are shorter or longer than the time signature demands. `Fix` marks such a measure as incomplete (`@metcon="false"`), which is right for an upbeat or a measure divided by a repeat sign, for example. If there is a mistake in the notes, correct the notes instead. Measures already marked in this way are not listed. The attribute matters when you [renumber the measures](#renumber).

### Linked elements (@startid, @endid, @plist, …)

Finds attributes that point to an element that does not exist, for example a slur whose last note has been deleted. Empty attributes are listed, too. Links to web addresses are not checked.

## Convert

Many features can be encoded either as an attribute or as an element in MEI, such as `<note accid="s"/>` and `<note><accid accid="s"/></note>`. This tab converts between the two.

1. Choose the groups of attributes to convert.
2. To convert only part of the encoding, select it in the editor.
3. Press `Test` next to the direction you want, and look through the list.
4. Press `Attributes → elements` or `Elements → attributes`.

<figure class="twothirdswidth">
    <div class="figure-title">Fig.&thinsp;4: Converting attributes into elements.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/meitoolbox/convert.png" 
            alt="Convert tab with all groups of attributes selected and the results of a test run" />
    <figcaption class="figure-caption">A test run: the list shows each attribute and the element it would become.</figcaption>
</figure>

Elements only become attributes where no information is lost. All others stay as they are and are listed with the reason. If elements with an `@xml:id` would disappear, mei-friend asks first, because links to them from outside the encoding would stop working.

## Renumber

Renumbers the `@n` attributes of all measures. Use `Test` to see the new numbers before you press `Renumber` (`CTRL - SHIFT - R`, or `CMD - SHIFT - R` under macOS).

<figure class="twothirdswidth">
    <div class="figure-title">Fig.&thinsp;5: Renumbering measures.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/meitoolbox/renumber.png" 
            alt="Renumber tab with its options and the results of a test run" />
    <figcaption class="figure-caption">A test run on a piece with a first and a second ending. Both endings start at number 4, and letters tell them apart.</figcaption>
</figure>

- **Start number:** The number of the first complete measure. An upbeat (a first measure with `@metcon="false"`) gets the number before it, which is 0 by default.
- **Restart at each mdiv:** Starts again in each movement or other `<mdiv>`.
- **Continue across incomplete measures:** Counts incomplete measures (`@metcon="false"`) like complete ones. Otherwise, measures that together form a complete one share a number.
- **Suffix at incomplete measures:** Adds `-cont` to the number of an incomplete measure that continues the one before.
- **Continue across endings:** Counts on from one ending to the next. Otherwise, each ending starts at the same number.
- **Suffix at endings:** Tells the measures of different endings apart, for example as 4a and 4b. With `ending@n`, the suffix is taken from the `@n` attribute of the `<ending>`.

A measure with `@right="invis"` shares its number with the measure after it. Incipits are not numbered.

## Ids

Elements need an `@xml:id` to be selected and edited in the notation. Choose one of three functions and press `Apply`:

- **Add xml:ids** to all elements that have none (`CTRL - M`, or `CMD - M` under macOS).
- **Change xml:ids:** gives every element a new one.
- **Remove xml:ids**, except those that other elements point to (`CTRL - SHIFT - M`, or `CMD - SHIFT - M` under macOS).

<figure class="twothirdswidth">
    <div class="figure-title">Fig.&thinsp;6: Removing ids.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/meitoolbox/ids.png" 
            alt="Ids tab after removing ids, listing six ids that were kept" />
    <figcaption class="figure-caption">After removing ids: the list shows those that were kept because slurs and ties point to them.</figcaption>
</figure>

If you select part of the encoding in the editor, only that part is processed. Otherwise, the functions apply to the whole encoding, including `<meiHead>`. `Style of generated xml:ids` is the same option as in the [settings]({{ site.baseurl }}/docs/basic/settings/#general).

{% include alert.html type="warning" title="Links from outside" content="References within the encoding are updated when you change ids. Links from elsewhere, such as stand-off annotations, other files, or URLs, are not. They stop working when the id they point to is changed or removed." %}

## Reformat

This tab writes the whole encoding anew. There are two ways to do so:

- **Via XML parser** (`CTRL - SHIFT - X`, or `CMD - SHIFT - X` under macOS) only changes indentation and the order of attributes. The content stays the same. This function is also available as `Code -> Reformat via XML parser`. 
- **Via Verovio** has Verovio write the encoding the way it has understood it. Use this to [transpose the encoding](#transpose), for instance. Please check the result: it may refer to a different schema than your original file.

To indent only part of a file, use [`Code -> Indent selection`]({{ site.baseurl }}/docs/basic/editing/#indent-selection).

<figure class="twothirdswidth">
    <div class="figure-title">Fig.&thinsp;7: Reformatting.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/meitoolbox/reformat.png" 
            alt="Reformat tab with a custom attribute order" />
    <figcaption class="figure-caption">A custom attribute order, with an example element below it.</figcaption>
</figure>

### Attribute order

Choose whether attributes stay in the order in which they are encoded, are sorted alphabetically, or are sorted alphabetically after the `@xml:id`. With `custom…`, you can write your own pattern, such as `xml:id n label *`. The names are separated by spaces, `*` stands for all other attributes in alphabetical order, and `clef.*` for all attributes that begin with "clef.".

mei-friend also uses this order whenever it changes an element for you, not only when you reformat the encoding.

## Lyrics

Shows the lyrics of one verse as plain text, so that you can paste, edit, and hyphenate a complete text. The text is linked with the notation and the encoding: a selected note marks its syllable in the text, and the caret in the text selects its note. This tab is described on its own page, together with typing lyrics in the notation: see [Lyrics]({{ site.baseurl }}/docs/basic/lyrics/#editing-a-whole-verse-the-lyrics-tab).

## Transpose

Transposes the notation with [Verovio's transposition functionality](https://book.verovio.org/advanced-topics/transposition.html){:target="_blank"}. **The encoding itself stays at its original pitch.**

Choose `Transpose to key` or `Transpose by interval` and a `Pitch direction`, then press `Transpose`. `Reset` shows the notation at its original pitch again.

<figure class="fullwidth">
    <div class="figure-title">Fig.&thinsp;8: Transposing the notation.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/meitoolbox/transpose.png" 
            alt="Transpose tab with F major chosen as the new key, and the transposed notation next to it" />
    <figcaption class="figure-caption">A melody in D major, shown in F major.</figcaption>
</figure>

`Add transposition directive` writes the new and the original key into the page header (`<pgHead>`) of the encoding. `Reset` removes it again.

To transpose the encoding as well, first transpose the notation and then use [`Via Verovio`](#reformat) in the `Reformat` tab.

## Expand

Writes out repeats, so that each section appears as often as it is played. The order comes from an [`<expansion>`](https://music-encoding.org/guidelines/v5/elements/expansion.html){:target="_blank"} element in the encoding. Without one, Verovio can generate the order for simple repeats within a single section, but not for first and second endings.

<figure class="twothirdswidth">
    <div class="figure-title">Fig.&thinsp;9: Expanding repeats.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/meitoolbox/expand.png" 
            alt="Expand tab showing the order part 1, ending 1, part 1, ending 2" />
    <figcaption class="figure-caption">The first part is played twice, with a different ending each time.</figcaption>
</figure>

Choose the `Expansion` and check the order shown below it. Then select what to expand:

- **Notation only:** Only the notation changes. `Reset` shows it as encoded again.
- **Notation and encoding:** The encoding is replaced by the expanded one, after you have confirmed. Repeated sections are copied, and their elements get new ids. You can choose to spread the verses of the lyrics over the repeats, to remove repeat barlines, endings, and directives such as "D.C.", and to adjust slurs and ties that lead from one section to the next.

If Verovio has generated the order, `Add expansion to encoding` writes it into your encoding as an `<expansion>` element, without repeating anything.

Expanding the notation requires Verovio 6.0.0 or later and does not work in [speed mode]({{ site.baseurl }}/docs/advanced/largefiles). [MIDI playback]({{ site.baseurl }}/docs/basic/midiplayback) follows the same expansion as the notation.

## Facsimile

Links the encoding to images of its pages:

- **Ingest facsimile…** (`CTRL - I`, or `CMD - I` under macOS) takes the facsimile information from another MEI file.
- **Add missing surfaces** creates a `<surface>` with a placeholder image for each page that has none yet, and links it to the page break (`<pb>`). Existing surfaces stay as they are.

See [Facsimile]({{ site.baseurl }}/docs/advanced/facsimile/#creating-your-own-mei-file-with-facsimile-information) for a step-by-step description.
