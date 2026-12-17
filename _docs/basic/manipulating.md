---
title: Manipulating
description: Using mei-friend functionality to manipulate encodings
permalink: /docs/basic/manipulating/
layout: page
---
# Manipulate menu

mei-friend provides several useful functions to manipulate specific elements (under item `Manipulate` in the menu bar or by using the corresponding keyboard shortcuts). Most of the following functions can be used on one or multiple selected elements (such as notes, chords or beams). Functions that process the entire encoding are in the [MEI toolbox]({{ site.baseurl }}/docs/basic/meitoolbox).

### Inverting placement

The placement, curve direction, or stem direction of a selected element may be set (if absent) or inverted using `X` multiple times. This will flip the `@place`, `@curvedir`, or `stem.dir` attribute to the opposite value, depending on the selected element. This also works on selected `beam`, `beamSpan` or `tuplet` elements.

<figure class="figure">
    <div class="figure-title">Fig.&thinsp;1: Moving and deleting elements.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/manipulating/move_delete.gif" 
            alt="Moving and deleting elements" />
    <figcaption class="figure-caption">Notes moved in different ways, deleting a slur and sforzatos.</figcaption>
</figure>

A special case is between placement, such as typically found in piano music: `SHIFT X` will set the `@place` attribute to `between`, while simultaneously adding (or modifying an existing) `@staff` attribute. mei-friend will search for the embracing staff group of the selected element's staff to determine the two staff numbers that the selected element will sit between. If the staff group does not have exactly two staves (as typically in piano music), it will try to infer the two staff numbers and post a warning alert. Pressing `SHIFT X` a second time, will set `@place` to a default `above`. 


### Creating vertical groups

If you want some elements in your score to be aligned vertically, select all of them and use `Add vertical group` or shortcut `V`. This will add an attribute [`@vgrp`](https://music-encoding.org/guidelines/v5/attribute-classes/att.verticalgroup.html) with a group number unused on the current page to your elements. Elements with the same group number will be vertically aligned by Verovio. A typical case would be a hairpin-dynamic connection as seen in Fig. 1 with the crescendo-forte. 

<figure class="halfwidth">
    <div class="figure-title">Fig.&thinsp;2: Example of vertical groups with dynamics.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/manipulating/vgrps.PNG" 
            alt="Example of vertical groups with dynamics" />
    <figcaption class="figure-caption">On the left the crescendo-forte connection with vertical group and on the right without.</figcaption>
</figure>

### Deleting elements

Simply delete an element with the `DELETE` or `BACKSPACE` key. The delete operation not only removes the selected element, it will also tidy up the encoding as required. For example, deleting an `octave` element will remove also all `oct.ges` of the notes under the octave extender line; or removing a beam, will remove the beam tag around the selected notes and readjust the indentation of the encoding.

### Moving notes in pitch and across staves

To modify the pitch of one or several selected notes, use `SHIFT - UP/DOWN` for shifting the pitch by one (chromatic) semi-tone, `ALT - SHIFT - UP/DOWN` (`OPTION - SHIFT - UP/DOWN` under macOS) for shifting the pitch diatonically, or in combination with a modifier key (`CTRL` on PC or `CMD` under macOS) by an octave. 

Selected notes or chords may be moved across staves (such as required in piano scores), using `CTRL - ALT - UP/DOWN` (`CMD - OPTION - UP/DOWN` under macOS). This will modify (or add or remove) the `@staff` attribute for all selected elements to indicate the altered staff number that the selected element should appear in. 

## Functions now in the MEI toolbox

The following functions used to be in the `Manipulate` menu. They have moved to the [MEI toolbox]({{ site.baseurl }}/docs/basic/meitoolbox), which you can open with its icon at the top right or with `View -> MEI toolbox`. Their keyboard shortcuts still work, except for `SHIFT - R`, which now inserts a turn. To test the renumbering, use the `Test` button in the `Renumber` tab.

| Function | Tab of the MEI toolbox |
| --- | --- |
| Check @accid.ges | [Check]({{ site.baseurl }}/docs/basic/meitoolbox/#check) |
| Renumber measures | [Renumber]({{ site.baseurl }}/docs/basic/meitoolbox/#renumber) |
| Add ids to MEI, Remove ids from MEI | [Ids]({{ site.baseurl }}/docs/basic/meitoolbox/#ids) |
| Re-render via Verovio | [Reformat]({{ site.baseurl }}/docs/basic/meitoolbox/#reformat) |
| Add or ingest facsimile | [Facsimile]({{ site.baseurl }}/docs/basic/meitoolbox/#facsimile) |
