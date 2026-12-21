---
layout: page
title: What's new
description: The most important changes in mei-friend since version 1.4.2
permalink: /whatsnew/
---

# What's new in mei-friend 1.8

A lot has happened since version 1.4.2 of July 2026. You can now type lyrics straight into the score, a new MEI toolbox collects everything that works on an encoding as a whole, validation has become more precise, and the editor has learned to search, replace, and show what you have changed. Here are the highlights.

| Highlight | In short |
| --- | --- |
| [Lyrics](#type-lyrics-into-the-score) | type them below the notes, or edit a whole verse as text |
| [MEI toolbox](#one-toolbox-for-the-whole-encoding) | check, convert, renumber, reformat, transpose, and more |
| [Validation](#validation-you-can-act-on) | one clear message per error, and Schematron rules |
| [Diff view](#see-what-you-have-changed) | your changes since the last commit, side by side |
| [Search and replace](#search-and-replace) | with regular expressions, also within a selection |
| [Linked elements](#follow-the-links) | see where a slur, tie, or annotation points to |
| [Visual offsets](#fine-tune-the-look-of-your-score) | nudge an element to where it looks best |
| [Repeats and transposition](#write-out-repeats-and-transpose) | written out or transposed with one click |
| [Text fonts](#a-font-for-your-text) | five fonts for titles, lyrics, and other text |
| [Large scores](#large-scores-with-several-movements) | speed mode for encodings with several movements |

## Type lyrics into the score

Select a note, press `CTRL - L` (`CMD - L` under macOS), and start typing. `SPACE` takes you to the next note, `-` continues the word, and `_` draws an extender line, just as you may know it from MuseScore. A double-click on a syllable lets you change it, and with `ALT` and the arrow keys you push a syllable, together with all that follow, to the next note or pull it back.

<figure class="figure">
    <img class="figure-img" src="{{ site.baseurl }}/assets/img/lyrics/lyrics-typing.gif" 
        alt="Animation of the words 'Deine Zauber binden wieder,' being typed below the notes, syllable by syllable" />
    <figcaption class="figure-caption">Typing lyrics below the notes.</figcaption>
</figure>

If you would rather work on a whole verse at once, the new `Lyrics` tab of the MEI toolbox shows it as plain text. Write or paste the text there and it is laid under the notes. The `Split into syllables` button sets the hyphens for English, French, German, Italian, and Latin text.

<figure class="figure halfwidth">
    <img class="figure-img" src="{{ site.baseurl }}/assets/img/lyrics/lyrics-tab.png" 
        alt="The Lyrics tab of the MEI toolbox with the text of a verse" />
    <figcaption class="figure-caption">A verse as plain text in the <span class="code">Lyrics</span> tab.</figcaption>
</figure>

{% include alert.html type="info" title="A shortcut has moved" content='<span class="code">CTRL - L</span> / <span class="code">CMD - L</span> now starts lyrics entry. <span class="code">Generate mei-friend URL</span>, which had this shortcut before, is still in the <span class="code">File</span> menu.' %}

[Read more about lyrics]({{ site.baseurl }}/docs/basic/lyrics)

## One toolbox for the whole encoding

The former checker panel has grown into the **MEI toolbox**. Each function that works on an encoding as a whole has its own tab there, with its options beside it and a list of results that take you to the right place in the encoding with a click.

<figure class="fullwidth">
    <img class="figure-img" src="{{ site.baseurl }}/assets/img/meitoolbox/overview.png" 
        alt="mei-friend with the notation on the left, and the editor with the MEI toolbox below it on the right" />
    <figcaption class="figure-caption">The MEI toolbox below the editor, with the <span class="code">Check</span> tab listing three notes whose accidentals do not match the key signature.</figcaption>
</figure>

| Tab | What you can do with it |
| --- | --- |
| Validate | validate the encoding against its schema and its Schematron rules |
| Check | find inconsistent accidentals, measure durations, and links that point nowhere |
| Convert | turn attributes into elements and back, for example `@accid` into `<accid>` |
| Renumber | renumber the measures, also separately for each movement |
| Ids | add, change, or remove `@xml:id` attributes |
| Reformat | tidy the encoding, with the attributes in the order you choose |
| Lyrics | edit the text of a whole verse |
| Transpose | transpose the notation |
| Expand | write out repeats |
| Facsimile | ingest a facsimile from another file, or add the surfaces that are missing |

Open the toolbox with the new icon at the top right, or with `View -> MEI toolbox`, and place it at any side of the editor. The `Manipulate` menu now holds only what applies to the elements you have selected. The keyboard shortcuts of the functions that have moved still work, and open the toolbox at the right tab.

[Read more about the MEI toolbox]({{ site.baseurl }}/docs/basic/meitoolbox)

## Validation you can act on

Validation now reports one message per error and names the element and attribute concerned. It no longer makes Safari pause.

mei-friend also validates against the **Schematron** rules of the MEI schema. These catch what the schema alone cannot, for example a slur without an end. Schematron validation is switched on for MEI 4.0.1, 5.0, and 5.1.

<figure class="figure halfwidth">
    <img class="figure-img" src="{{ site.baseurl }}/assets/img/meitoolbox/validate.png" 
        alt="The Validate tab of the MEI toolbox with the validation options and the validation report" />
    <figcaption class="figure-caption">The validation report, now in the <span class="code">Validate</span> tab of the MEI toolbox.</figcaption>
</figure>

The validation report has moved into the `Validate` tab of the MEI toolbox. A click on the validation status icon takes you there.

[Read more about validation]({{ site.baseurl }}/docs/basic/validation)

## See what you have changed

When you work on a file from GitHub, the new diff view shows your encoding beside the last commit, with every change marked. You can keep editing while it is open, step from change to change, and take back a single change with a click on the arrow next to it. Changes that concern only spaces and tabs are left out, unless you ask for them.

<figure class="fullwidth">
    <img class="figure-img" src="{{ site.baseurl }}/assets/img/whatsnew/diff-view.png" 
        alt="mei-friend with the notation on the left and the diff view on the right: the last commit and the current encoding side by side, with three changes marked in red and green" />
    <figcaption class="figure-caption">The diff view: the last commit on the left, the current encoding on the right, with three changes.</figcaption>
</figure>

Open it with `Code -> Compare with last commit`, with a click on the `*` that marks a changed file in the file status display, or with `Show changes` in the GitHub menu.

## Search and replace

The editor has a new search panel, with options to match case, to match whole words, and to use regular expressions. It counts the results and lets you replace them one by one or all at once. If you select a part of the encoding first, only that part is replaced.

<figure class="figure halfwidth">
    <img class="figure-img" src="{{ site.baseurl }}/assets/img/whatsnew/search-replace.png" 
        alt="The search panel at the top of the editor, with a search field, a replace field, and the number of results" />
    <figcaption class="figure-caption">The search panel with its replace row unfolded.</figcaption>
</figure>

You find it under `Code -> Search`.

## Follow the links

Many MEI elements point to others: a slur to its first and last note, a tie to the two notes it joins, an annotation to all the notes it is about. When you select such an element, mei-friend now marks the elements it points to, in the notation and in the editor. With the arrow buttons, or the up and down arrow keys, you jump between them. Press `ESCAPE` to leave.

<figure class="fullwidth">
    <img class="figure-img" src="{{ site.baseurl }}/assets/img/whatsnew/linked-elements.png" 
        alt="A slur selected in the editor; in the notation, the slur is highlighted and the two notes it connects are framed" />
    <figcaption class="figure-caption">A selected slur, with frames around the notes it starts and ends at.</figcaption>
</figure>

To find links that point nowhere, run `Linked elements` in the [Check tab]({{ site.baseurl }}/docs/basic/meitoolbox/#check) of the MEI toolbox. If you prefer to work without the frames, switch off `Show linked elements` in the settings.

## Fine-tune the look of your score

Sometimes a dynamic sits too close to a slur, or a directive collides with a note. Select the element and nudge it to where it looks best: `ALT` with the left and right arrow keys shifts it horizontally, `ALT` with the up and down arrow keys vertically (`OPTION` under macOS). The same functions are now in the `Manipulate` menu, as `Increase/Decrease horizontal offset` and `Increase/Decrease vertical offset`.

Each step moves the element by a quarter of the distance between two staff lines, and is written to the encoding as a `@ho` or `@vo` attribute. The music itself stays as it is; only where the element is drawn changes. Not every element takes both offsets: a dynamic or a directive can be shifted in both directions, a note only horizontally. The menu items are greyed out when the selection cannot be shifted.

[Read more about shifting elements]({{ site.baseurl }}/docs/basic/manipulating/#shifting-elements-horizontally-and-vertically)

## Write out repeats and transpose

The `Expand` tab writes out the repeats of a piece, in the notation only or in the encoding itself. In the encoding, it can also tidy up what a written-out repeat no longer needs: verses are distributed over the repeats, and repeat signs, endings, and D.C. directives are removed.

<figure class="figure halfwidth">
    <img class="figure-img" src="{{ site.baseurl }}/assets/img/meitoolbox/expand.png" 
        alt="The Expand tab of the MEI toolbox" />
    <figcaption class="figure-caption">The <span class="code">Expand</span> tab.</figcaption>
</figure>

Transposition has moved from the settings into a `Transpose` tab of its own. It can add a line to the page head that names the new and the original key, and a `Reset` button takes the transposition back.

<figure class="fullwidth">
    <img class="figure-img" src="{{ site.baseurl }}/assets/img/meitoolbox/transpose.png" 
        alt="mei-friend with a transposed score on the left and the Transpose tab of the MEI toolbox on the right" />
    <figcaption class="figure-caption">The <span class="code">Transpose</span> tab.</figcaption>
</figure>

Read more about [Expand]({{ site.baseurl }}/docs/basic/meitoolbox/#expand) and [Transpose]({{ site.baseurl }}/docs/basic/meitoolbox/#transpose)

## A font for your text

Titles, lyrics, and all other text can now be set in one of five fonts: Tinos, Edwin, Arimo, Libertinus Serif, and Petaluma Script. Choose one with `Text font` in the Verovio settings. PDF and SVG exports use it as well. This requires Verovio 6.5.0 or later.

<figure class="figure halfwidth">
    <img class="figure-img" src="{{ site.baseurl }}/assets/img/whatsnew/text-font.png" 
        alt="The beginning of a song with title, composer, and lyrics set in a handwritten font" />
    <figcaption class="figure-caption">Title, composer, and lyrics in Petaluma Script.</figcaption>
</figure>

PDF export also works again with the music fonts Gootville and Leland.

[Read more about fonts]({{ site.baseurl }}/docs/basic/settings/#fonts)

## Large scores with several movements

[Speed mode]({{ site.baseurl }}/docs/advanced/largefiles), which keeps large encodings responsive, now also works when an encoding has several movements (`<mdiv>` elements). The section selector in the notation control bar lists the movements, sections, and endings by their label or number, shows where you are, and takes you there.

The accidental, measure duration, and linking checks have become much faster, too, and so has the ingestion of a facsimile.

## Also new

- Each action of the `Insert` and `Manipulate` menus is now a single step for `Undo`.
- The Verovio version can be changed right at the bottom of the window, next to the version number.
- Five keyboard shortcuts that never worked under Windows and Linux now do: those for decrescendo hairpin, tempo, pedal up, upper mordent, and lower turn.
- Volunteers of the [Let's Encode!](https://lets-encode.mdw.ac.at){:target="_blank"} campaigns can open their tasks in mei-friend, and hand them back when they are done.
- Besides these help pages for the current release, there are help pages for the versions in development: [staging]({{ site.url }}staging/), [testing]({{ site.url }}testing/), and [develop]({{ site.url }}develop/).

For the complete list of changes, see the [changelog](https://github.com/mei-friend/mei-friend/blob/main/CHANGELOG.md){:target="_blank"}.
