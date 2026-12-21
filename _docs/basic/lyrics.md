---
title: Lyrics
description: Entering, moving, and editing lyrics in mei-friend
permalink: /docs/basic/lyrics/
layout: page
---

# Lyrics

There are two ways to enter lyrics in mei-friend. You can [type them syllable by syllable](#typing-lyrics-in-the-notation) below the notes in the notation panel, or you can [write or paste the text of a whole verse](#editing-a-whole-verse-the-lyrics-tab) into the `Lyrics` tab of the [MEI toolbox]({{ site.baseurl }}/docs/basic/meitoolbox). Both write `<verse>` and `<syl>` elements into the notes of your encoding, so you can switch between them, and the editor panel, at any time.

{% include alert.html type="info" title="Notes need identifiers" content='As with all editing in the notation panel, notes need an <span class="code">@xml:id</span> to receive lyrics. If yours have none, <a href="../meitoolbox/#ids">add them with the MEI toolbox</a> first.' %}

## Typing lyrics in the notation

Select the note or chord at which the lyrics begin and choose `Insert -> Lyrics`, or press `CTRL - L` (`CMD - L` under macOS). A small text box opens below the note. Type the first syllable, then end it with the key that says how the text goes on:

| Key | Effect |
| --- | --- |
| `SPACE` | ends the word and moves to the next note |
| `-` | continues the word on the next note (adds a hyphen) |
| `_` | holds the syllable over the next note (adds an extender line) |
| `ESCAPE` | keeps what you have typed and closes the text box |

<figure class="figure">
    <div class="figure-title">Fig.&thinsp;1: Typing lyrics.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/lyrics/lyrics-typing.gif" 
            alt="Animation of the words 'Deine Zauber binden wieder,' being typed below the notes, syllable by syllable" />
    <figcaption class="figure-caption">Typing &ldquo;Dei-ne Zau-ber bin-den__wie-der,&rdquo;. The second syllable of &ldquo;binden&rdquo; is held over two notes: the first underscore adds the extender line, the second one moves on to the note after it.</figcaption>
</figure>

Everything you type appears in the encoding straight away. Each syllable is one step for `Undo`.

### Changing existing lyrics

To change a syllable, double-click on it, or select it (or its note) and press `RETURN`. A single click on a syllable brings up the text box as well; if you start typing right away, you replace the syllable.

If a staff already has lyrics, you can also click on the empty space below a note, in line with the lyrics, to add a syllable there. The mouse pointer turns into a text cursor where this is possible. On a staff without any lyrics, double-click below the note instead.

While the text box is open, the following keys move it around:

| Key | Effect |
| --- | --- |
| `TAB`, `SHIFT - TAB` | go to the next or previous note |
| `LEFT`, `RIGHT` | go to the previous or next note, from the beginning or end of the text |
| `SHIFT - SPACE` | go to the previous note |
| `BACKSPACE` | go to the previous note, if the text box is empty |
| `UP`, `DOWN` | go to the verse above or below |
| `RETURN` | start a new verse below |

Clicking on another note or syllable moves the text box there.

### Spaces, hyphens, and underscores within a syllable

To write one of these characters into the syllable itself, for example for two words sung on one note, hold `CTRL` (`OPTION` under macOS) while typing it.

### Pasting text

You can paste several syllables at once into the text box. They are spread over the following notes by the rules of the [`Lyrics` tab](#writing-the-text): spaces separate words, hyphens separate syllables, and each further hyphen or underscore holds a syllable over one more note. If there are more syllables than notes, a warning tells you so. For longer texts, the [`Lyrics` tab](#editing-a-whole-verse-the-lyrics-tab) is more convenient.

## Moving syllables: push and pull

If lyrics have ended up on the wrong notes, there is no need to type them again. Click on the first syllable that is out of place. Small tabs to the right and left of the text box let you push it to a later note or pull it to an earlier one, together with all syllables that follow it without a gap.

<figure class="halfwidth">
    <div class="figure-title">Fig.&thinsp;2: Tabs for moving a syllable.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/lyrics/lyrics-box.png" 
            alt="The syllable 'wie' in its text box, with a small blue tab on the left and one on the right" />
    <figcaption class="figure-caption">The left tab pulls &ldquo;wie-der&rdquo; to an earlier note, the right tab pushes it to a later one.</figcaption>
</figure>

- **Click** on a tab to move the syllables by one note, or press `ALT - RIGHT` to push and `ALT - LEFT` to pull (`OPTION` under macOS).
- **Drag** a tab to move them by several notes. The notation shows the result while you drag, and the encoding changes when you release the mouse button. `ESCAPE` cancels.

<figure class="figure">
    <div class="figure-title">Fig.&thinsp;3: Pushing syllables to a later note.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/lyrics/lyrics-push.gif" 
            alt="Animation of the syllables 'wie-der' being dragged one note to the right" />
    <figcaption class="figure-caption">&ldquo;Wieder&rdquo; starts one note too early, on the second note of the slur. Dragging the right tab moves both syllables.</figcaption>
</figure>

Syllables never overwrite each other and never cross a rest. Pushing therefore needs a free note somewhere before the next rest, and pulling needs a free note directly before the syllable. A tab only appears where the move is possible. Other verses stay where they are.

## Editing a whole verse: the Lyrics tab

The `Lyrics` tab of the [MEI toolbox]({{ site.baseurl }}/docs/basic/meitoolbox) shows the text of one verse in one staff as plain text. Use it to paste a complete text, to correct a verse, or to have words divided into syllables. The text is [linked with the notation and the encoding](#text-notation-and-encoding-are-linked): what you select in one of them is shown in the others.

<figure class="twothirdswidth">
    <div class="figure-title">Fig.&thinsp;4: The Lyrics tab.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/lyrics/lyrics-tab.png" 
            alt="Lyrics tab with the text of a verse, marked as having 15 changes not applied, and a list of the new syllables" />
    <figcaption class="figure-caption">A second line has been pasted below the existing lyrics and divided into syllables. It is not in the encoding yet: the list shows what <span class="code">Apply</span> will write.</figcaption>
</figure>

1. Select the note at which the text should begin and click on `Start at selected note`. The text runs from there to the end of the staff. If you select several notes, it is limited to them. The line at the top shows the current staff, layer, verse, and starting point.
2. Choose the `Verse`.
3. Write or paste the text. The list below shows what would change in the encoding. Click on an entry to go to its note.
4. Click on `Apply`, or press `CTRL - RETURN` (`CMD - RETURN` under macOS) in the text field, to write the text into the encoding. This is a single step for `Undo`.

As long as you have not changed the text, it follows the encoding. Once you have, it stays as you wrote it until you click on `Apply`, or on `Reload from encoding` to discard your changes.

{% include alert.html type="warning" title="The text replaces the verse" content="The text field always stands for all the lyrics of its verse, from the starting note onwards. If you delete words from it, the notes left over lose their syllables when you apply the text." %}

### Text, notation, and encoding are linked

Each syllable of the text belongs to a note, and the `Lyrics` tab shows you which, in both directions:

- **From the notes to the text:** Select a note or a syllable of the staff in the notation, or place the cursor on it in the editor panel, and its syllable is marked in the text. A note without a syllable of its own, such as a tied note, a note under a slur, or a grace note, marks the syllable that is sung on it.
- **From the text to the notes:** Click into the text, or move the caret with the arrow keys, and the syllable at the caret is selected in the notation and in the editor panel. If you select part of the text, all its syllables are selected. The notation goes to the note as it does for the cursor of the editor panel, and the caret stays in the text, so you can go on typing.

<figure class="figure">
    <div class="figure-title">Fig.&thinsp;5: A selected note and its syllable.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/lyrics/lyrics-linked.png" 
            alt="Notation, editor panel and Lyrics tab side by side: the note of the syllable 'Zau' is highlighted in the notation, its note element in the editor panel, and 'Zau-' is marked in the text of the Lyrics tab" />
    <figcaption class="figure-caption">The note of &ldquo;Zau-&rdquo; is selected in the notation. The editor panel shows its <span class="code">&lt;note&gt;</span> element, and the <span class="code">Lyrics</span> tab marks the syllable in the text.</figcaption>
</figure>

This also works for text that is not applied yet: a syllable then selects the note it would be written to. You can thus check that a pasted text falls on the right notes before you click on `Apply`.

The `Verse` follows the selection as well. If you select a syllable of another verse of the staff, the tab changes to that verse, unless the text has changes that are not applied. If you choose another `Verse` yourself, the selection goes along, to the syllable of that verse on the same note, or to the note itself if it has none.

### Writing the text

| Character | Meaning |
| --- | --- |
| space, new line | next word |
| `-` within a word | next syllable |
| `_` after a word | an extender line |
| each further `-` or `_` | the syllable before is held over one more note |
| `*` on its own | a note without a syllable |

For example: `Dei-ne Zau-ber bin-den__ wie-der,` holds &ldquo;den&rdquo; over two notes, with an extender line, and `glo--ri-a` holds &ldquo;glo&rdquo; over two notes within the word. Spaces among hyphens and underscores make no difference: `glo - - ri-a` is the same as `glo--ri-a`.

Line breaks are only there for your convenience and are not written into the encoding. Text in curly brackets (`{…}`) stands for a syllable that cannot be shown as plain text, for instance because it contains markup. Leave it unchanged and on its note; otherwise, nothing is applied. 

If there are more syllables than notes, the text is written as far as it fits. The rest is removed from the text field, and a warning tells you so. `Undo` within the text field brings it back.

### Slurs

With `One syllable per slur`, all notes under a slur share one syllable, so you do not need to write further hyphens or underscores for them. This is on by default. If the encoding already has several syllables under one slur, mei-friend switches it off. Only slurs with `@startid` and `@endid` are taken into account.

### Splitting words into syllables

`Split into syllables` adds the hyphens for you in English, French, German, Italian, and Latin texts. mei-friend suggests the language from the `@xml:lang` of the lyrics, or from your last choice. `Detect language` guesses it from the text, which needs a line or two to work well. 

Words that already contain hyphens stay as they are. If you select part of the text, only that part is divided. Splitting changes the text field, not the encoding, so please check the result before you apply it: hyphenation rules do not always match the way a word is sung.

## Limitations

- Syllables that contain further markup, such as `<rend>`, can be moved, but have to be edited in the editor panel.
- The same applies to notes that have several `<syl>` elements in one verse.
- Lyrics encoded as `@syl` attributes of notes become `<verse>` and `<syl>` elements as you change them. To convert all of them at once, use the [`Convert` tab]({{ site.baseurl }}/docs/basic/meitoolbox/#convert) of the MEI toolbox.
