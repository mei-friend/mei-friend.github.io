---
title: About
permalink: /about/
---

# About

The mei-friend Web application and its documentation have been designed and implemented by:

[Werner Goebl](https://iwk.mdw.ac.at/goebl/){:target="_blank"} ([@wergo](https://github.com/wergo)) & 
[David M. Weigl](https://iwk.mdw.ac.at/david-weigl/){:target="_blank"} ([@musicog](https://github.com/musicog)), 

[Department of Music Acoustics &ndash; Wiener Klangstil (IWK)](https://iwk.mdw.ac.at/){:target="_blank"}, 

[mdw &ndash; University of Music and Performing Arts Vienna](https://www.mdw.ac.at/){:target="_blank"}

<hr/>
<div>
    <ul class="logos">
        <li class="logo">
            <a href="https://iwk.mdw.ac.at" target="_blank">
                <img src="../assets/img/IWK-logo.svg" alt="Department of Music Acoustics &ndash; Wiener Klangstil (IWK) logo"/>
            </a>
        </li>
        <li class="logo">
            <a href="https://www.mdw.ac.at" target="_blank">
                <img src="../assets/img/mdw-logo.svg" alt="mdw &ndash; University of Music and Performing Arts Vienna logo" />
            </a>
        </li>
    </ul>
</div>
<hr/>

## Funding

Development of mei-friend has been funded by several research projects over the years:

[H2020 TROMPA &ndash; Towards Richer Online Music Public-domain Archives 2018&ndash;2021](https://iwk.mdw.ac.at/h2020-trompa/){:target="_blank"}

[FWF Signature Sound Vienna 2021&ndash;2024](https://iwk.mdw.ac.at/signature-sound-vienna/){:target="_blank"}

[Deutsche Forschungsgemeinschaft (DFG, German Research Foundation) under the National Research Data Infrastructure – 441958017](https://nfdi4culture.de/){:target="_blank"}

[Weave / FWF E-LAUTE &ndash; Electronic Linked, Annotated, and Unified Tablature Edition 2023&ndash;2026](https://iwk.mdw.ac.at/e-laute/){:target="_blank"}


<hr/>

<div>
    <ul class="logos">
        <li class="logo">
            <a href="http://ec.europa.eu/programmes/horizon2020/en">
                <img src="../assets/img/Flag_of_Europe.svg" alt="H2020 EU logo" />
            </a>
        </li>
        <li class="logo wide">
            <a href="https://trompamusic.eu" target="_blank">
                <img src="../assets/img/TROMPA-logo.png" alt="H2020 TROMPA &ndash; Towards Richer Online Music Public-domain Archives 2018&ndash;2021 logo" />
            </a>
        </li>
        <li class="logo wide tall">
            <a href="https://iwk.mdw.ac.at/signature-sound-vienna" target="_blank">
                <img src="../assets/img/signature-sound-light.png" alt="Signature Sound Vienna 2021&ndash;2024 logo" />
            </a>
        </li>
        <li class="logo">
            <a href="https://nfdi4culture.de" target="_blank">
                <img src="../assets/img/NFDI4C.svg" alt="NFDI4Culture 2023 logo" />
            </a>
        </li>
        <li class="logo">
            <a href="https://nfdi4culture.de" target="_blank">
                <img src="../assets/img/Weave.svg" alt="Weave Research logo" />
            </a>
        </li>
        <li class="logo wide">
            <a href="https://www.fwf.ac.at" target="_blank">
                <img src="../assets/img/fwf-logo.jpg" alt="Austrian Science Funds logo" />
            </a>
        </li>
    </ul>
</div>
<hr/>


## Acknowledgments

We thank Matthäus Pescoller ([@mapscl](https://github.com/mapscl){:target="_blank"}) for contributing to the documentation, and for his extensive testing of mei-friend in the creation of orchestral score encodings in the purvue of [Signature Sound Vienna](https://github.com/signature-sound-vienna){:target="_blank"}.

We also thank Sophie Stremel ([@sstremel](https://github.com/sstremel){:target="_blank"}) for her contributions to the enrichment chapter, and Julia Jaklin ([@ohwjd](https://github.com/ohwjd){:target="_blank"}) and Henning Burghoff ([@Brathenning](https://github.com/Brathenning){:target="_blank"}) for providing documentation of mei-friend's support for project-specific automation using GitHub Actions.

We thank the MEI community for input to the development of mei-friend. 
In particular, we would like to acknowledge Laurent Pugin ([@lpugin](https://github.com/lpugin){:target="_blank"}), who contributed the code for schema validation, and 
Thomas Weber ([@th-we](https://github.com/th-we){:target="_blank"}), who helped to improve the speed mode module, and Anna Plaksin ([@annplaksin](https://github.com/annplaksin){:target="_blank"}) for implementing extensive functionalities for editorial mark-up, alongside other contributions to mei-friend's development via an [NFDI4Culture 2023](https://nfdi4culture.de/){:target="_blank"} research tooling development grant: [Musicological mark-up with mei-friend](https://nfdi4culture.de/news-events/news/2nd-forum-further-development-of-research-tools-data-services-report.html){:target="_blank"}. We thank Julia Jaklin ([@ohwjd](https://github.com/ohwjd){:target="_blank"}) for contributing support for remote-configured GitHub Actions.

## License

The mei-friend Web application is published under [GNU AGPL 3.0](https://github.com/mei-friend/mei-friend/blob/main/LICENSE){:target="_blank"}. 

The mei-friend documentation is provided under [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/){:target="_blank"}.


## Components

The mei-friend Web application uses [CodeMirror 5](https://codemirror.net/5/){:target="_blank"} as its text editor, and [Verovio](https://www.verovio.org){:target="_blank"} as its music engraving engine. XML-DOM manipulations are performed using [tXml](https://github.com/TobiasNickel/tXml){:target="_blank"} by Tobias Nickel. Icons are taken from GitHub's [Octicons repository](https://github.com/primer/octicons){:target="_blank"}.

[GitHub](https://github.com){:target="_blank"} integration is provided using [isomorphic-git](https://isomorphic-git.org/){:target="_blank"} with its in-browser file system [LightningFS](https://github.com/isomorphic-git/lightning-fs){:target="_blank"}, and the [GitHub REST API](https://docs.github.com/en/rest){:target="_blank"}. The diff view builds on the merge add-on of CodeMirror and on [diff-match-patch](https://github.com/google/diff-match-patch){:target="_blank"}. The workflow descriptions of GitHub Actions are read using [js-yaml](https://github.com/nodeca/js-yaml){:target="_blank"}.

Encodings are validated against their RELAX NG schema using [salve](https://github.com/salve-iterum/salve){:target="_blank"} (salve-annos) with the XML parser [saxes](https://github.com/lddubeau/saxes){:target="_blank"}, or alternatively using [libxml2](https://gitlab.gnome.org/GNOME/libxml2/){:target="_blank"}. The libxml2-based validation and RNG loading code is adapted from the implementation in the [Verovio editor](https://editor.verovio.org){:target="_blank"}, kindly contributed by Laurent Pugin. Schematron validation uses [SaxonJS](https://www.saxonica.com/){:target="_blank"} by Saxonica to run rules that are compiled with [SchXslt2](https://codeberg.org/SchXslt/schxslt2){:target="_blank"} by David Maus, together with [xmldom](https://github.com/xmldom/xmldom){:target="_blank"}.

Lyrics are split into syllables using the TeX hyphenation patterns of the [hyph-utf8](https://www.hyphenation.org/tex){:target="_blank"} package, with exceptions from the Moby Hyphenation List. Lute tablature formats are converted to MEI using [luteconv](https://bitbucket.org/bayleaf/luteconv/){:target="_blank"} by Paul Overell, via the [luteconv-webui wrapper service](https://luteconv.mdw.ac.at){:target="_blank"} developed in collaboration with Stefan Szepe and hosted at mdw. PDF functionalities are provided by [PDFKit](https://github.com/foliojs/pdfkit){:target="_blank"} by Devon Govett, using [SVG-to-PDFKit](https://github.com/alafr/SVG-to-PDFKit){:target="_blank"}. MIDI playback is implemented using [html-midi-player](https://github.com/cifkao/html-midi-player){:target="_blank"}. This is itself powered by [Magenta.js](https://github.com/magenta/magenta-js/tree/master/music/){:target="_blank"}, which also provides the [SGM_Plus sound font](https://storage.googleapis.com/magentadata/js/soundfonts/sgm_plus/soundfont.json){:target="_blank"} used to sonify your encoding.

Annotations and other Linked Data are processed using [jsonld.js](https://github.com/digitalbazaar/jsonld.js){:target="_blank"}. [Solid](https://solidproject.org){:target="_blank"} integration is provided using Inrupt's [solid-client-authn](https://github.com/inrupt/solid-client-authn-js){:target="_blank"} and [fast-json-patch](https://github.com/Starcounter-Jack/JSON-Patch){:target="_blank"}.

The mei-friend documentation website adapts the [Docsy Jekyll template](https://vsoch.github.io/docsy-jekyll/){:target="_blank"}, which is based
on the beautiful [Docsy](https://github.com/google/docsy){:target="_blank"} template for [Hugo](https://gohugo.io/){:target="_blank"}. The mei-friend documentation website is hosted by [GitHub Pages](https://pages.github.com){:target="_blank"}.

## Publications

<a name="GoeblWeigl-JOSS2024"></a>
Goebl, W., & Weigl, D. M. (2024). mei-friend: An Interactive Web-based Editor for Digital Music Encodings. <em>Journal of Open Source Software</em>, 9(97), 6002. doi:[10.21105/joss.06002](https://doi.org/10.21105/joss.06002){:target="_blank"}

<a name="Plaksin-DLfM2023"></a>
Plaksin, A. (2023). Understanding the needs of music editors in a digital world. Adding support for editorial markup to the mei-friend editor. In Proc. International Conference on Digital Libraries for Musicology, Milan, Italy. doi: [10.1145/3625135.3625149](https://doi.org/10.1145/3625135.3625149){:target="_blank"}

<a name="GoeblWeigl-TEIMEC2023"></a>
Goebl, W., & Weigl, D. M. (2023). mei-friend v1.0: Music Encoding in the Browser. <em>Encoding Cultures. Joint MEC and TEI Conference 2023<7em>, Paderborn, Germany. https://teimec2023.uni-paderborn.de/contributions/159.html

<a name="GoeblWeigl-MEC2022">Goebl, W. & Weigl, D. M. (2023). The mei-friend Web Application: Editing MEI in the Browser. <em>Music Encoding Conference 2022</em> [Late-breaking Reports].
doi:[10.17613/dnj6-yy29](https://doi.org/10.17613/dnj6-yy29){:target="_blank"}

<a name="GoeblWeigl-MEC2021"></a>Goebl, W. & Weigl, D. M. (2022). Alleviating the Last Mile of Encoding: The mei-friend Package for the Atom Text Editor.  In S. Münnich & D. Rizo (Eds.), <em>Music Encoding Conference Proceedings 2021</em> (pp. 31&ndash;39). University of Alicante. 
doi:[10.17613/fc1c-mx52](https://doi.org/10.17613/fc1c-mx52){:target="_blank"} **(Best Paper Award MEC'21)**


## Support

If you need help, please don't hesitate to [open an issue](https://www.github.com/{{ site.github_user }}/{{ site.github_repo }}){:target="_blank"}.

