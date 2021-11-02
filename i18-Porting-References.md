Useful links for porters and code maintainers of the libraries to other locales.



-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Locale Agnostic References](#locale-agnostic-references)
    - [ALAN Specific Articles](#alan-specific-articles)
    - [Other IF Systems](#other-if-systems)
        - [Inform 6](#inform-6)
- [Spanish References](#spanish-references)
    - [Spanish Libraries](#spanish-libraries)
        - [INFSP 6 Sources](#infsp-6-sources)
    - [Spanish Grammar](#spanish-grammar)
- [Italian References](#italian-references)
    - [Italian Grammar](#italian-grammar)
- [Swedish References](#swedish-references)
    - [Swedish Inform](#swedish-inform)

<!-- /MarkdownTOC -->

-----

# Locale Agnostic References

General articles and references on issues regarding Interactive Fiction and internationalization.


## ALAN Specific Articles

- [Alan Italian] » [Wiki][Alan Ita » Wiki]:
    + [GNA Informese][Alan Ita » GNA]
    + [i18n Problems][Alan Ita » i18n Problems]
    + [Predefined Player Words][Alan Ita » Predefined Player Words]


## Other IF Systems

References from other IF authoring systems and libraries, which can be of great inspiration also for ALAN developers.

### Inform 6

- _[The Inform Designer's Manual]_ (Aka _DM4_) — by Graham Nelson:
    + [§34. Linguistics and the Inform parser][DM4 §34] — info on GNA model, input parsing, etc.

-------------------------------------------------------------------------------

# Spanish References

- [CAAD] — Club de Aventuras AD.
- [WikiCAAD] — la enciclopedia de la aventura conversacional hispana.

## Spanish Libraries

- [WikiCAAD » ADRIFT] — Adventure Development & Runner — Interactive Fiction Toolkit:
    + [Spdrift] — librería para crear aventuras con [ADRIFT] en español, 2008.
    + [ARL Hispano] — una biblioteca de respuestas en español, 2004.
- [WikiCAAD » ALAN]:
    + [pALANte][CAAD » pALANte] — Librería castellana para ALAN, 2010.
- [WikiCAAD » Inform]
    - [InformATE][WikiCAAD » InformATE] — (_Inform Ahora Totalmente en Español_) Spanish library for [Inform] v6.30.
        + [Kit del Programador de InformATE][WikiCAAD » Kit del Programador de InformATE]
    - [INFSP][WikiCAAD » INFSP] — (_Inform in Spanish_) Spanish library for [Inform] v6.31 and [Inform7].
        * [INFSP Downloads] — single files for both INFSP 6 and 7, FTP like folder.
        * [INFSP 6 Downloads]
        * [INFSP 7 Downloads]
- [WikiCAAD » Superglús] — a Spanish programming language for text adventures, 2003:
    + [CAAD » Superglús] — official homepage.
- [WikiCAAD » Creación de Aventuras] — _more IF system_ ... (there are too many to list them all).

### INFSP 6 Sources

We've included the [INFSP 6][WikiCAAD » INFSP] library sources (R901.21) in the Wiki, as they can be a very useful reference for the development of our **Spanish Foundation Library**:

- [`INFSPR.h`][INFSPR.h]
- [`Spanish.h`][Spanish.h]
- [`SpanishG.h`][SpanishG.h]

> **WARNING** — All sources were converted from Latin-1 to UTF-8, for practical purposes, since these files are are only for studying purposes.
> They can no longer be used with Inform, due to their new encoding.


## Spanish Grammar

- **Prepositions:**
    + [Wikipedia » Spanish Prepositions]
    + **DE / DEL:**
        * [How To Use the Spanish Preposition 'De']
- **Feminine nouns with aricle 'EL':**
    + [Spanish words that start with stressed A and HA]
    + [Spanish feminine nouns with masculine articles]
    + [Diccionario panhispánico de dudas » el]
    + [The Enigmatic Morphology of Spanish _azúcar_ and the "New Feminine _el_"]


-------------------------------------------------------------------------------

# Italian References

- [English versus Italian] — by Max Bianchi "torredifuoco", 2007.

## Italian Grammar

- **Pronouns:**
    + [Treccani » PERSONALI, PRONOMI]
    + [Treccani » ALLOCUTIVI, PRONOMI]


-------------------------------------------------------------------------------

# Swedish References

## Swedish Inform

- [Swedish Inform website]

Swedish library for Inform 6/11 (formerly _Tidsformer_) by [Fredrik Ramsberg] 2003–2008, plus extensions, documents, extra tools and examples.

We've included a selection of the library sources in the Wiki, for references purposes:

- [`SweAlpha.h`][SweAlpha.h] — Z-machine alphabet optimized for Swedish.
- [`Swedish.h`][Swedish.h] — Inform language definition file.
- [`SwedishG.h`][SwedishG.h] — grammar table entries for the standard verbs library.
- [`SweRout.h`][SweRout.h] — routines replacements for `Parserm.h`.
- [`SweLicense.txt`][SweLicense.txt] — renamed from `License.txt`

> **WARNING** — All sources were converted from Latin-1 to UTF-8, for practical purposes, since these files are are only for studying purposes.
> They can no longer be used with Inform, due to their new encoding.

<!-----------------------------------------------------------------------------
                               REFERENCE LINKS
------------------------------------------------------------------------------>

<!-- IF systems -->

[ADRIFT]: https://www.adrift.co "ADRIFT website"
[Inform]: https://inform-fiction.org/
[Inform7]: http://inform7.com/

<!-- DM4 -->

[The Inform Designer's Manual]: https://inform-fiction.org/manual/html/index.html
[DM4 §34]: https://inform-fiction.org/manual/html/s34.html


<!-- Spanish References ------------------------------------------------------>

[CAAD]: https://www.caad.es "Club de Aventuras AD (CAAD)"
[WikiCAAD]: https://wiki.caad.es "WikiCAAD — la enciclopedia de la aventura conversacional hispana"

[WikiCAAD » Creación de Aventuras]: https://wiki.caad.es/Categor%C3%ADa:Creaci%C3%B3n_de_Aventuras

[WikiCAAD » ADRIFT]: https://wiki.caad.es/ADRIFT
[ARL Hispano]: https://www.caad.es/?q=node/1074 "biblioteca de respuestas en español por ADRIFT"
[Spdrift]: https://www.caad.es/?q=node/1458

[WikiCAAD » ALAN]: https://wiki.caad.es/Alan
[CAAD » pALANte]: https://www.caad.es/?q=node/1718

[WikiCAAD » Inform]: https://wiki.caad.es/Inform
[WikiCAAD » InformATE]: https://wiki.caad.es/InformATE
[WikiCAAD » Kit del Programador de InformATE]: https://wiki.caad.es/Kit_del_Programador_de_InformATE
[WikiCAAD » INFSP]: https://wiki.caad.es/INFSP
[INFSP Downloads]: https://www.caad.es/informate/infsp/
[INFSP 6 Downloads]: https://wiki.caad.es/Inform6_Downloads
[INFSP 7 Downloads]: https://wiki.caad.es/Inform7_Downloads

[WikiCAAD » Superglús]: https://wiki.caad.es/Supergl%C3%BAs
[CAAD » Superglús]: http://www.caad.es/superglus/doku.php

<!-- INFSP 6 sources -->

[INFSPR.h]: https://raw.githubusercontent.com/wiki/alan-if/alan-i18n/INFSPR.h "View Inform 6 source (in UTF-8)"
[Spanish.h]: https://raw.githubusercontent.com/wiki/alan-if/alan-i18n/Spanish.h "View Inform 6 source (in UTF-8)"
[SpanishG.h]: https://raw.githubusercontent.com/wiki/alan-if/alan-i18n/SpanishG.h "View Inform 6 source (in UTF-8)"

<!-- Spanish Grammar -->

[Wikipedia » Spanish Prepositions]: https://en.wikipedia.org/wiki/Spanish_prepositions
[How To Use the Spanish Preposition 'De']: https://www.thoughtco.com/using-the-preposition-de-3079327

[Spanish words that start with stressed A and HA]: https://www.spanishschoolvalencia.com/spanish-words-that-start-with-stressed-a-and-ha/
[Spanish feminine nouns with masculine articles]: https://holaquepasa.com/spanish-feminine-nouns-with-masculine-article/
[Diccionario panhispánico de dudas » el]: https://www.rae.es/dpd/el
[The Enigmatic Morphology of Spanish _azúcar_ and the "New Feminine _el_"]: https://www.degruyter.com/document/doi/10.1515/ibero-2014-0027/html


<!-- Italian References ------------------------------------------------------>

[English versus Italian]: http://www.tads.org/xlat3/En_vs_It.htm

<!-- ALAN Italian -->

[Alan Italian]: https://github.com/tajmone/Alan3-Italian
[Alan Ita » Wiki]: https://github.com/tajmone/Alan3-Italian/wiki
[Alan Ita » GNA]: https://github.com/tajmone/Alan3-Italian/wiki/GNA-Informese
[Alan Ita » i18n Problems]: https://github.com/tajmone/Alan3-Italian/wiki/i18n-Problems
[Alan Ita » Predefined Player Words]: https://github.com/tajmone/Alan3-Italian/wiki/Predefined-Player-Words

<!-- Italian Grammar -->

[Treccani » PERSONALI, PRONOMI]: https://treccani.it/enciclopedia/pronomi-personali_%28La-grammatica-italiana%29/
[Treccani » ALLOCUTIVI, PRONOMI]: https://treccani.it/enciclopedia/pronomi-allocutivi_(La-grammatica-italiana)/


<!-- Swedish References ------------------------------------------------------>

[Swedish Inform website]: http://www.microheaven.com/svenska/skriva.shtml

[SweLicense.txt]: https://raw.githubusercontent.com/wiki/alan-if/alan-i18n/SweLicense.txt
[SweAlpha.h]: https://raw.githubusercontent.com/wiki/alan-if/alan-i18n/SweAlpha.h "View Inform 6 source (in UTF-8)"
[Swedish.h]: https://raw.githubusercontent.com/wiki/alan-if/alan-i18n/Swedish.h "View Inform 6 source (in UTF-8)"
[SwedishG.h]: https://raw.githubusercontent.com/wiki/alan-if/alan-i18n/SwedishG.h "View Inform 6 source (in UTF-8)"
[SweRout.h]: https://raw.githubusercontent.com/wiki/alan-if/alan-i18n/SweRout.h "View Inform 6 source (in UTF-8)"

<!-- people ------------------------------------------------------------------>

[Fredrik Ramsberg]: https://github.com/fredrikr "View Fredrik Ramsberg's GitHub profile"

<!-- EOF -->
