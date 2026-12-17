---
title: Validation
description: Schema validation and code completion in mei-friend
permalink: /docs/basic/validation/
layout: page
---
# XML Schema Validation

The MEI validation and RNG loading code is adapted from the implementation in the [Verovio editor](https://editor.verovio.org){:target="_blank"}, kindly contributed by Laurent Pugin. It makes use of [salve](https://github.com/mangalam-research/salve){:target="_blank"} or, alternatively, [libxml2](https://gitlab.gnome.org/GNOME/libxml2/){:target="_blank"} by the GNOME project. 


## Loading the RNG schema

mei-friend will attempt to follow the target URL given as schema information of the xml-model in the document's prolog. Once successfully loaded, it will display a short version of the schema name next to the file name (see Fig.&thinsp;1 for a click sequence). If the schema is one of the standard schemata provided at [music-encoding.org](https://music-encoding.org/resources/schemas.html), it will use a standard abbreviation consisting of a profile abbreviation ('CMN', 'Mensural', 'Neumes', 'All', or 'Any') and the version number (such as '4.0.1' or 'dev'). A typical schema would be displayed as `CMN 4.0.1` in the header.

While downloading the schema, the schema status will display an orange downwards-pointing arrow. If a download error occurs, the schema status will display a red question tag. In all cases, more detailed information is displayed when hovering with the mouse above the schema status. Whenever the schema target URL is changed in the editor, mei-friend will automatically attempt to load the new schema file and change the schema status display accordingly.

Upon download completion, the schema information is automatically connected with the editor's code completion functionality and used for code validation. 

<figure class="figure">
    <div class="figure-title">Fig.&thinsp;1: mei-friend schema validation.</div>
        <img class="figure-img" src="{{ site.baseurl }}/assets/img/mei-friend-validation.gif" 
            alt="Animated GIF demonstrating the schema loading and validation functionality, as well as code-completion." />
    <figcaption class="figure-caption">Animated GIF showing a loaded standard CMN 4.0.1 MEI schema changed by the user to All 4.0.1. This new schema is loaded and a new validation initiated. Upon manually entering new encoding, this schema serves for as-you-type recommendations (recommending also a neume at entering a note). It then demonstrates switching to manual validation mode and loading an MEI file with several validation errors displayed in the validation report. Clicking on the message will make editor flip to those lines in the encodinig, highlighted by red wavy lines.</figcaption>
</figure>

## Code completion

mei-friend uses CodeMirror's hinting functionality to display schema-informed recommendations while typing new MEI encoding in the editor panel. The editor displays small modals showing recommendation to complete tag, attribute and value information in accordance with the loaded schema. 

## Schema validation

mei-friend checks your encoding in two steps:

- The **schema validation** compares elements, attributes, and values with the RNG schema given in the MEI file's prolog (see above). By default, it uses salve, which names the element and attribute concerned in each message. You can switch to libxml2 in the [editor settings]({{ site.baseurl }}/docs/basic/settings/#editor-behavior).
- The **Schematron validation** checks additional rules contained in the schema, for example that a slur has an end. It starts once you have not typed for two seconds, and takes longer than the schema validation, especially with large encodings. It is on by default for the schemas of MEI 4.0.1, 5.0, and 5.1. For other schemas, you can switch it on in the editor settings.

### Validation status icon

The little **validation status icon** at the upper-left corner of the editor panel (see Fig.&thinsp;1 in [getting-started]({{ site.baseurl }}/docs/basic/getting-started)) shows the status of the validation:

- a green tick: no errors were found
- a red triangle with a number: there are validation messages
- an orange downwards-pointing arrow: the schema is being downloaded
- an orange spinning clock: validation is running; a second clock next to the result means that the Schematron validation is still under way
- a grey question tag: the encoding has not been validated, because automatic validation is off
- a red question tag: the schema file is missing

### Validation report

Click on the validation status icon to show or hide the validation report. It opens in the [`Validate` tab]({{ site.baseurl }}/docs/basic/meitoolbox/#validate) of the MEI toolbox and lists all messages with their line numbers. Click on a message to jump to that line in the editor.

### Automatic and manual validation

When "Auto validation" is checked in the [editor settings]({{ site.baseurl }}/docs/basic/settings/#editor-behavior) or in the `Validate` tab (as it is by default), mei-friend validates after each edit in the editor panel or in the notation panel. If this is too much, you may uncheck the option. You can then start the validation by clicking on the validation status icon, with the `Validate` button in the toolbox, or by selecting `Code -> Validate` in the menu bar (`CTRL - SHIFT - V`, or `CMD - SHIFT - V` under macOS).
