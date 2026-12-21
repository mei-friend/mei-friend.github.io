---
title: Settings
description: Separate detailed settings panels for mei-friend, the encoding editor, and the notation engraver Verovio
permalink: /docs/basic/settings/
layout: page
---
# Settings panel

In this panel you have three tabs: mei-friend, editor and Verovio. There is a search bar available at the top right of the panel to search the current tab. With the `default` button at the bottom, the current tab is reset to default settings (see Fig.1).

<figure class="halfwidth">
    <div class="figure-title">Fig.&thinsp;1: Settings panel.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/settings/settings_panel.PNG" 
            alt="Settings panel" />
    <figcaption class="figure-caption">The settings panel.</figcaption>
</figure>

{% include alert.html type="info" title="Settings Information" content="All of the options in this panel are also briefly described in the tooltips that appear if hovered over one of the options." %}

## mei-friend settings

### General

- **Verovio version:** With the selected verion the MEI will be rendered. Default is latest but it is also possible to select the one in development. You might want to select an older version if there is a relevant bug so you can't display your file correctly with the latest version.

{% include alert.html type="danger" title="Refresh" content="Switching to Verovio versions older than 3.11.0 might require a page refresh due to memory issues." %}

- **Speed mode:** Toggle Speed Mode. In Speed mode, only the current page is sent to Verovio to reduce rendering time with large files. See also [Working with large files: Speed mode]({{ site.baseurl }}/docs/advanced/largefiles.md). This option can also be toggled the notation control bar.

- **Style of generated xml:ids:** This option defines the format of the xml:ids that mei-friend creates, for example when you insert an element or use the [`Ids` tab]({{ site.baseurl }}/docs/basic/meitoolbox/#ids) of the MEI toolbox, where you can also change this option. This is mostly just preference...

- **Insert application statement:** Inserts default meta data into the first three lines of an MEI file if it is [reformatted via Verovio]({{ site.baseurl }}/docs/basic/meitoolbox/#reformat) at any point. If you made any changes to the schema used, it is recommended to turn this off so you do not have to change it back every time you rerender.

- **Language:** Select your preferred language.

- **Show splash screen on load:** Switches the mei-friend splash screen, when the application is loaded,  on or off.

### Drag select

Here you can select the type of elements that will be selectable by mouse drag select. Espescially useful for placement elements and slurs that are difficult to select otherwise. Using this option mei-friend will always highlight the element closest to the cursor in the editor panel.

### Notation control bar

Allows you to show/hide certain control items in the notation control bar in order to save space on your device screen. 

- **Show flip to page controls:** Show controls for flip-to-page behavior that is whether notation flips to the page of the current element in the editor panel.
- **Show notation update controls:** Show controls for notation updating behavior after changes in the editor panel. 
- **Show notation font selector:** Select the notation font used in the notation panel. The font for text is chosen separately, see [Fonts](#fonts).
- **Show navigation arrows:** These arrows allow to navigate in the notation panel from note to note horizontally or vertically (alternatively use the four arrow keys).
- **Show speed mode checkbox:** Show the speed mode checkbox in the notation panel. For more information about the speed mode see [Working with large files: Speed mode]({{ site.baseurl }}/docs/advanced/largefiles.md).

<figure class="halfwidth">
    <div class="figure-title">Fig.&thinsp;2: Controls in the notation panel.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/settings/show_controls.PNG" 
            alt="Controls in the notation panel" />
    <figcaption class="figure-caption">(1) Update controls (2) Notation font selector (3) Navigation arrows (4) Speed mode controls.</figcaption>
</figure>

### MIDI playback

- **Show playback shortcut:** This will cause a shortcut bubble to appear in the bottom-left corner of the mei-friend interface. By clicking on the shortcut bubble, the MIDI playback control bar will open and immediately start playing the playback.
- **Show MIDI playback control bar:** Shows the MIDI playback control bar at the bottom of the mei-friend interface.
- **Scroll-follow MIDI playback:** This lets the panel scroll-follow to display the currently-sounding score element, which will be highlighted in the notation if enabled in the settings.
- **Page-follow MIDI playback:** The page displayed in the notation will flip itself in time to the music while the MIDI player ist playing.
- **Highlight currently-sounding notes:** Visually highlighting currently-sounding notes in the notation panel during MIDI playback.
- **Playback expansion:** Select an expansion element to be used for MIDI playback.

More information [here]({{ site.baseurl }}/docs/basic/midiplayback).

### Annotations

- **Show annotations** (in the notation) 
- **Show annotation panel:** Same effect as the annotations icon in the top right next to the settings icon.
- **Maximum number of annotations:** This limits the number of annotations displayed and is useful to prevent mei-friend from slowing down.

### MEI toolbox

- **Show MEI toolbox:** Same effect as the toolbox icon at the top right.
- **MEI toolbox position:** Select the position of the toolbox relative to the editor (default: bottom).

The settings for transposing and for renumbering measures are now in the [`Transpose`]({{ site.baseurl }}/docs/basic/meitoolbox/#transpose) and [`Renumber`]({{ site.baseurl }}/docs/basic/meitoolbox/#renumber) tabs of the [MEI toolbox]({{ site.baseurl }}/docs/basic/meitoolbox).

### Facsimile panel

- **Show facsimile panel:** Show the score images of the source edition provided in the facsimile element.
- **Facsimile panel position:** Select facsimile panel position relative to notation.
- **Facsimile image zoom (%):** Select zoom level o facsimile image (in percent).
- **Show full page:** Show facsimile image on full page.
- **Show facsimile zone boxes:** Show the facsimile zone bounding boxes.
- **Edit facsimile zones:** Edit the facsimile zones. This will link the bounding boxes to the facsimile zones.
- **Show facsimile titles:** Show facsimile tiles above the source images.

More information [here]({{ site.baseurl }}/docs/advanced/facsimile).

### Handle editorial content

- **Show editorial markup elements:** Highlight all elements contained by editorial markup elements (default: on).
- **Show markup in PDF:** Show markup in PDF export (default:on).
- **Content alternative encodings:** Choose default content of alternative encodings. Newly created alternative encodings copie by default the original reading, but can also be created empty.
- **Select highlight color for:**
	- `<supplied>`
	- `<unclear>`
	- `<sic>`
	- `<corr>`
	- `<orig>`
	- `<reg>`
	- `<add>`
	- `<del>`

More information [here]({{ site.baseurl }}/docs/advanced/markup).

### Use GitHub Actions

This option allows you to hide or show available GitHub Actions when navigating within the repository in the GitHub menu.

## Editor settings

### Editor appearance

- **Font size:** Font size in the editor panel.
- **Theme:** Different color schemes to choose from to change the editors appearance.
- **Notation matches theme:** Choose wether the notation should change its appearance according to the theme change.
- **Indentation size:** Change the amount of spaces used for indentation (amount of spaces per tab). (??)
- **Line wrapping:** Wether or not lines are wrapped at the end of the panel.
- **Line numbers:** Show line numbers.
- **First line number:** Choose the starting line number.
- **Code folding:** Enable ability to fold code at every xml-element that is spans over more than one line.

### Editor behavior

- **Auto validation:** Enable automatic validation to validate encoding against schema after each edit. This feature works like a spell checker for MEI. More information [here]({{ site.baseurl }}/docs/basic/validation).
- **Schema validation:** Validate the encoding against its schema (default: on).
- **Schema validator:** Select the library used for the schema validation, salve (default) or libxml2.
- **Schematron validation:** Also check the additional rules contained in the schema. On by default for the schemas of MEI 4.0.1, 5.0, and 5.1. This may take a while for large encodings.
- **Auto close brackets:** Automatically close brackets.
- **Auto close tags:** Automatically close tags of elements if written by hand.
- **Match tags:** Highlight elements tags around the cursor in the editor.
- **Highlight trailing spaces:** Highlight unnecessary trailing spaces at end of lines.
- **Key map:** Select the key map for different key bindings.

## Verovio settings

These are all settings that are provided by the Verovio toolkit for engraving the notation. Click [here](https://book.verovio.org/toolkit-reference/toolkit-options.html) for information about them.

### Fonts

Two fonts shape the look of the notation, and both are set in the Verovio settings (type `font` into the filter field at the top of the panel to find them quickly):

- **Notation font:** the font for the music symbols (Leipzig, Bravura, Gootville, Leland, or Petaluma). It can also be chosen with the notation font selector in the notation control bar (see [Notation control bar](#notation-control-bar)).
- **Text font:** the font for all text in the notation, such as titles and other header and footer text, lyrics, tempo indications, and directives. You can choose between Tinos (the default, similar to Times), Edwin, Arimo (similar to Arial), Libertinus Serif, and Petaluma Script. All of them are published under the SIL Open Font License.

The selected text font is also used in the files you export: it is embedded in the SVG and PDF files that mei-friend generates (see [Preview and save PDF]({{ site.baseurl }}/docs/basic/import-export#preview-and-save-pdf)). In the PDF preview, a text font selector appears next to the notation font selector in the notation control bar.

{% include alert.html type="info" title="Why is there no text font setting?" content="The choice of text fonts requires Verovio 6.5.0 or later. With older Verovio versions (see <b>Verovio version</b> in the mei-friend settings), text is always shown in a Times-like font, and the text font setting and selector are not available." %}
