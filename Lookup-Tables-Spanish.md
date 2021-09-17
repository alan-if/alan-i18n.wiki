Lookup tables to quickly find the English counterparts of elements from the Spanish Foundation library.

Useful for translators and maintainers who need to compare code from the Spanish library with the English library to replay changes and new features from the latter unto the former.


> **WARNING** — Some of the information in these tables might be outdated.
> Each table indicates the library versions used at the time of its last update.
> These tables are only updated when someone actually needs them to carry out some work — there's no one in charge of ensuring they always mirror the latest libraries changes.

-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Modules Correspondence: Spanish to English](#modules-correspondence-spanish-to-english)
- [Modules Correspondence: English to Spanish](#modules-correspondence-english-to-spanish)

<!-- /MarkdownTOC -->

-----

# Modules Correspondence: Spanish to English

Beware that some modules found in the Spanish library might not have an English counterpart, because they are unique to the Spanish library and its needs.

Sometimes multiple Spanish modules are associated to the same English module, which means that the original module was split into independent modules for whatever reason.

We strive to keep track of such derivative changes in the comments at the beginning of each module, where the module's filename is followed by one or more modules name, indicating the English source they correspond to, and intermediate module names (in case it was renamed on either library at some stage).

|            Spanish v0.2.0           |                 English v0.2.1                |
|-------------------------------------|-----------------------------------------------|
| [`Library.i`][es Library.i]         | [`Library.i`][en Library.i]                   |
| [`abrir.i`][es abrir.i]             | [`open.i`][en open.i]                         |
| [`atacar.i`][es atacar.i]           | [`attack.i`][en attack.i]                     |
| [`atributos.i`][es atributos.i]     | [`global.i`][en global.i]                     |
| [`besar.i`][es besar.i]             | [`kiss.i`][en kiss.i]                         |
| [`comer.i`][es comer.i]             | [`eat.i`][en eat.i]                           |
| [`dar.i`][es dar.i]                 | [`give.i`][en give.i]                         |
| [`direcciones.i`][es direcciones.i] | [`nowhere.i`][en nowhere.i]                   |
| [`empujar.i`][es empujar.i]         | [`push.i`][en push.i]                         |
| [`encender.i`][es encender.i]       | [`turn.i`][en turn.i]                         |
| [`escenario.i`][es escenario.i]     | [`scenery.i`][en scenery.i]                   |
| [`escuchar.i`][es escuchar.i]       | [`listen.i`][en listen.i]                     |
| [`espera.i`][es espera.i]           | [`wait.i`][en wait.i]                         |
| [`examinar.i`][es examinar.i]       | [`examine.i`][en examine.i]                   |
| [`hablar.i`][es hablar.i]           | [`talk.i`][en talk.i]                         |
| [`heroe.i`][es heroe.i]             | [`hero.i`][en hero.i]                         |
| [`inventario.i`][es inventario.i]   | [`invent.i`][en invent.i]                     |
| [`lanzar.i`][es lanzar.i]           | [`throw.i`][en throw.i]                       |
| [`leer.i`][es leer.i]               | [`read.i`][en read.i]                         |
| [`limbo.i`][es limbo.i]             | [`nowhere.i`][en nowhere.i]                   |
| [`llamar.i`][es llamar.i]           | ???                                           |
| [`llevar.i`][es llevar.i]           | [`wear.i`][en wear.i]                         |
| [`mensajes.i`][es mensajes.i]       | [`messages_runtime.i`][en messages_runtime.i] |
| [`meta_ayuda.i`][es meta_ayuda.i]   | [`meta_help.i`][en meta_help.i]               |
| [`meta_brief.i`][es meta_brief.i]   | [`meta_brief.i`][en meta_brief.i]             |
| [`meta_sesión.i`][es meta_sesión.i] | [`meta_session.i`][en meta_session.i]         |
| [`oler.i`][es oler.i]               | [`smell.i`][en smell.i]                       |
| [`persona.i`][es persona.i]         | [`people.i`][en people.i]                     |
| [`poner.i`][es poner.i]             | [`put.i`][en put.i]                           |
| [`saltar.i`][es saltar.i]           | [`jump.i`][en jump.i]                         |
| [`temp.i`][es temp.i]               | [`temp.i`][en temp.i]                         |
| [`tocar.i`][es tocar.i]             | [`touch.i`][en touch.i]                       |
| [`tomar.i`][es tomar.i]             | [`take.i`][en take.i]                         |

# Modules Correspondence: English to Spanish

|                 English v0.2.1                |                        Spanish v0.2.0                       |
|-----------------------------------------------|-------------------------------------------------------------|
| [`Library.i`][en Library.i]                   | [`Library.i`][es Library.i]                                 |
| [`attack.i`][en attack.i]                     | [`atacar.i`][es atacar.i]                                   |
| [`eat.i`][en eat.i]                           | [`comer.i`][es comer.i]                                     |
| [`examine.i`][en examine.i]                   | [`examinar.i`][es examinar.i]                               |
| [`give.i`][en give.i]                         | [`dar.i`][es dar.i]                                         |
| [`global.i`][en global.i]                     | [`atributos.i`][es atributos.i]                             |
| [`hero.i`][en hero.i]                         | [`heroe.i`][es heroe.i]                                     |
| [`invent.i`][en invent.i]                     | [`inventario.i`][es inventario.i]                           |
| [`jump.i`][en jump.i]                         | [`saltar.i`][es saltar.i]                                   |
| [`kiss.i`][en kiss.i]                         | [`besar.i`][es besar.i]                                     |
| [`knock.i`][en knock.i]                       | _none_                                                      |
| [`listen.i`][en listen.i]                     | [`escuchar.i`][es escuchar.i]                               |
| [`lock.i`][en lock.i]                         | [`abrir.i`][es abrir.i]                                     |
| [`look.i`][en look.i]                         | [`examinar.i`][es examinar.i]                               |
| [`messages_runtime.i`][en messages_runtime.i] | [`mensajes.i`][es mensajes.i]                               |
| [`meta_brief.i`][en meta_brief.i]             | [`meta_brief.i`][es meta_brief.i]                           |
| [`meta_help.i`][en meta_help.i]               | [`meta_ayuda.i`][es meta_ayuda.i]                           |
| [`meta_session.i`][en meta_session.i]         | [`meta_sesión.i`][es meta_sesión.i]                         |
| [`nowhere.i`][en nowhere.i]                   | [`direcciones.i`][es direcciones.i]/[`limbo.i`][es limbo.i] |
| [`open.i`][en open.i]                         | [`abrir.i`][es abrir.i]                                     |
| [`people.i`][en people.i]                     | [`persona.i`][es persona.i]                                 |
| [`push.i`][en push.i]                         | [`empujar.i`][es empujar.i]                                 |
| [`put.i`][en put.i]                           | [`poner.i`][es poner.i]                                     |
| [`read.i`][en read.i]                         | [`leer.i`][es leer.i]                                       |
| [`scenery.i`][en scenery.i]                   | [`escenario.i`][es escenario.i]                             |
| [`smell.i`][en smell.i]                       | [`oler.i`][es oler.i]                                       |
| [`take.i`][en take.i]                         | [`tomar.i`][es tomar.i]                                     |
| [`talk.i`][en talk.i]                         | [`hablar.i`][es hablar.i]                                   |
| [`temp.i`][en temp.i]                         | [`temp.i`][es temp.i]                                       |
| [`throw.i`][en throw.i]                       | [`lanzar.i`][es lanzar.i]                                   |
| [`touch.i`][en touch.i]                       | [`tocar.i`][es tocar.i]                                     |
| [`turn.i`][en turn.i]                         | [`encender.i`][es encender.i]                               |
| [`wait.i`][en wait.i]                         | [`espera.i`][es espera.i]                                   |
| [`wear.i`][en wear.i]                         | [`llevar.i`][es llevar.i]                                   |


<!-----------------------------------------------------------------------------
                               REFERENCE LINKS
------------------------------------------------------------------------------>

<!-- Spanish Foundation modules -->

[es Library.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/Library.i "View Spanish source file"

[es abrir.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/abrir.i "View Spanish source file"
[es atacar.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/atacar.i "View Spanish source file"
[es atributos.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/atributos.i "View Spanish source file"
[es besar.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/besar.i "View Spanish source file"
[es comer.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/comer.i "View Spanish source file"
[es dar.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/dar.i "View Spanish source file"
[es direcciones.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/direcciones.i "View Spanish source file"
[es empujar.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/empujar.i "View Spanish source file"
[es encender.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/encender.i "View Spanish source file"
[es escenario.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/escenario.i "View Spanish source file"
[es escuchar.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/escuchar.i "View Spanish source file"
[es espera.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/espera.i "View Spanish source file"
[es examinar.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/examinar.i "View Spanish source file"
[es hablar.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/hablar.i "View Spanish source file"
[es heroe.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/heroe.i "View Spanish source file"
[es inventario.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/inventario.i "View Spanish source file"
[es lanzar.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/lanzar.i "View Spanish source file"
[es leer.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/leer.i "View Spanish source file"
[es Library.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/Library.i "View Spanish source file"
[es limbo.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/limbo.i "View Spanish source file"
[es llamar.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/llamar.i "View Spanish source file"
[es llevar.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/llevar.i "View Spanish source file"
[es mensajes.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/mensajes.i "View Spanish source file"
[es meta_ayuda.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/meta_ayuda.i "View Spanish source file"
[es meta_brief.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/meta_brief.i "View Spanish source file"
[es meta_sesión.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/meta_sesión.i "View Spanish source file"
[es oler.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/oler.i "View Spanish source file"
[es persona.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/persona.i "View Spanish source file"
[es poner.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/poner.i "View Spanish source file"
[es saltar.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/saltar.i "View Spanish source file"
[es temp.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/temp.i "View Spanish source file"
[es tocar.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/tocar.i "View Spanish source file"
[es tomar.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_es/Foundation/tomar.i "View Spanish source file"

<!-- English Foundation modules -->

[en Library.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/Library.i "View English source file"

[en attack.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/attack.i "View English source file"
[en eat.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/eat.i "View English source file"
[en examine.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/examine.i "View English source file"
[en give.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/give.i "View English source file"
[en global.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/global.i "View English source file"
[en hero.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/hero.i "View English source file"
[en invent.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/invent.i "View English source file"
[en jump.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/jump.i "View English source file"
[en kiss.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/kiss.i "View English source file"
[en knock.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/knock.i "View English source file"
[en listen.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/listen.i "View English source file"
[en lock.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/lock.i "View English source file"
[en look.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/look.i "View English source file"
[en messages_runtime.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/messages_runtime.i "View English source file"
[en meta_brief.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/meta_brief.i "View English source file"
[en meta_help.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/meta_help.i "View English source file"
[en meta_session.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/meta_session.i "View English source file"
[en nowhere.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/nowhere.i "View English source file"
[en open.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/open.i "View English source file"
[en people.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/people.i "View English source file"
[en push.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/push.i "View English source file"
[en put.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/put.i "View English source file"
[en read.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/read.i "View English source file"
[en scenery.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/scenery.i "View English source file"
[en smell.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/smell.i "View English source file"
[en take.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/take.i "View English source file"
[en talk.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/talk.i "View English source file"
[en temp.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/temp.i "View English source file"
[en throw.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/throw.i "View English source file"
[en touch.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/touch.i "View English source file"
[en turn.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/turn.i "View English source file"
[en wait.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/wait.i "View English source file"
[en wear.i]: https://github.com/alan-if/alan-i18n/blob/main/alan_en/Foundation/wear.i "View English source file"

<!-- EOF -->
