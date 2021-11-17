# Alan's Predefined Player Words

The _Predefined Player Words_ are five lists of words which are treated specially by the parser when encountered in the player's input.

These words lists are hardcoded into the ALAN compiler, and are available in every locale natively supported by ALAN (i.e. English, German and Swedish).
Depending on the locale settings of the adventure, as defined by [`Options language`][§3.3.] (the default locale is English), the compiler will add to the generated storyfile the _Predefined Player Words_ for that locale.

Since the hardcoded lists can't be edited from within an adventure or library, this article will explain how porters of the _Foundation Library_ to new locales can implement the required _player words_ in the target locale, by creating them as `SYNONYMS` of known _Predefined Player Words_.

-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [About Predefined Player Words](#about-predefined-player-words)
    - [ALL WORDS](#all-words)
    - [CONJUNCTION WORDS](#conjunction-words)
    - [EXCEPT WORDS](#except-words)
    - [THEM WORDS](#them-words)
    - [NOISE WORDS](#noise-words)
- [Changing The Predefined Player Words](#changing-the-predefined-player-words)
- [Player Words and i18n](#player-words-and-i18n)
    - [Italian Player Words](#italian-player-words)
- [Alan Source Code References](#alan-source-code-references)
- [Reference Links](#reference-links)

<!-- /MarkdownTOC -->

-----

# About Predefined Player Words

From _[The ALAN Manual]_, [Appendix E: Predefined Player Words][App. E]:

> Alan defines a set of words for the player to use, which are required for the syntax variations described in _[Player Input][§5.2.]_.
> These words are available even without any declarations at all in the game source.
> Some of these might conflict with, or complement, words defined in the source.
> The lists below contain those player words for the currently defined languages.

<!--
The ALAN Manual | 2021/11/17 | Alan 3.0beta8
-->

The following table resumes the predefined _player words_ for the natively supported locales:


|  locale |      ALL WORDS      | CONJUNCTION WORDS |    EXCEPT WORDS   |  THEM WORDS  |         NOISE WORDS          |
|---------|---------------------|-------------------|-------------------|--------------|------------------------------|
| English | `all`, `everything` | `and`, `then`     | `but`, `except`   | `them`       | `go`, `the`                  |
| German  | `alles`             | `und`             | `ausser`          | `sie`        | `das`, `der`, `die`, `gehen` |
| Swedish | `alla`, `allt`      | `och`             | `förutom`, `utom` | `dem`, `dom` | `de`, `den`, `det`, `gå`     |

<!--
alan-if/alan/compiler/wrd.c | 2021/11/17 | Alan 3.0beta8
-->

As you can see from the above table, there are five distinct groups (i.e. lists) of _player words_, according to their function:

1. **[ALL WORDS](#all-words)**
2. **[CONJUNCTION WORDS](#conjunction-words)**
3. **[EXCEPT WORDS](#except-words)**
4. **[THEM WORDS](#them-words)**
5. **[NOISE WORDS](#noise-words)**

We shall now look into each these groups of player words and explain the special roles in ALAN's parsing of the player input.


## ALL WORDS

These are terms which, when used as a verb parameter, indicate that the player wants the verb to target every object in scope.

Examples:

> &gt; take ALL

<!-- sep -->

> &gt; take EVERYTHING

When the ALAN interpreter encounters one of this terms it will try to carry out the verb action on every object in scope.
This only works with verbs that support multiple parameters.


## CONJUNCTION WORDS

These terms are used to concatenate parameters or player commands.

Examples:

> &gt; take apple AND banana

<!-- sep -->

> &gt; take apple THEN eat it


## EXCEPT WORDS

> _TBD!_


## THEM WORDS

> _TBD!_


## NOISE WORDS

> _TBD!_


# Changing The Predefined Player Words

The predefined player words are hardcoded into Alan (see below), and currently there is no way to redefine them; but you can create synonyms for them.

> __NOTE__ — On Alan's planning board there are currently two proposals to overcome this limitation and allow using unsupported languages without having to edit and recompile Alan source files:
> 
> 1. Implementing a `NEW` clause to (re)define new player words. <sup>([Pivotal #3991234])</sup>
> 2. Via external translation files. <sup>([Pivotal #3991235])</sup>


# Player Words and i18n

If you're porting the Foundation Library to another locale, your main concern is that none of the predefined Player Words conflicts with other meaningful words of the target locale.

By default, Alan uses English as the base language, unless you explicitly specify another language via `Options`.
If one of the English Player Words should conflict with the target locale, you can always switch to another natively supported language as the base locale (i.e., German ot Swedish) — after all, you're going anyway to create `Synonyms` for the Player Words to enable their use in the target language, and you're also going to translate the run-time messages, therefore it doesn't really matter which locale you use as a base locale since in the final adventure it won't be exposed to the player.

Below are some examples of _player words_ `Synonyms` from locales others than those natively supported.

## Italian Player Words

These are the player words for Italian, implemented as synonyms:

|   ALL   |  AND  |    BUT    | THEM |  NOISE  |
|---------|-------|-----------|------|---------|
| `tutto` | `e`   | `tranne`  |      | `il`    |
| `tutti` | `poi` | `eccetto` |      | `lo`    |
| `tutte` |       | `escluso` |      | `la`    |
|         |       | `esclusa` |      | `i`     |
|         |       | `esclusi` |      | `gli`   |
|         |       | `escluse` |      | `le`    |
|         |       |           |      | `'l'''` |


# Alan Source Code References

These player words are hardcoded into Alan, and their definition can be found in [`compiler/wrd.c`][wrd.c:181] (181–232):


```c
/*======================================================================
  prepareWords()
  Prepare the dictionary by inserting some words dependent on the
  selected language, for example.
*/
void prepareWords(void)
{

    /* Enter some words in the dictionary. Predefined pronouns are added
       to the classes, not here */
    switch (opts[OPTLANG].value) {
    case L_ENGLISH:
        newWord("go", NOISE_WORD, 0, NULL);
        newWord("them", THEM_WORD, 0, NULL);
        newWord("except", EXCEPT_WORD, 0, NULL);
        newWord("but", EXCEPT_WORD, 0, NULL);
        newWord("the", NOISE_WORD, 0, NULL);
        newWord("and", CONJUNCTION_WORD, 0, NULL);
        newWord("all", ALL_WORD, 0, NULL);
        newWord("everything", ALL_WORD, 0, NULL);
        newWord("then", CONJUNCTION_WORD, 0, NULL);
        break;
    case L_SWEDISH:
        newWord("g\xE5", NOISE_WORD, 0, NULL);
        newWord("dem", THEM_WORD, 0, NULL);
        newWord("utom", EXCEPT_WORD, 0, NULL);
        newWord("f\xF5rutom", EXCEPT_WORD, 0, NULL);
        newWord("den", NOISE_WORD, 0, NULL);
        newWord("det", NOISE_WORD, 0, NULL);
        newWord("de", NOISE_WORD, 0, NULL);
        newWord("och", CONJUNCTION_WORD, 0, NULL);
        newWord("allt", ALL_WORD, 0, NULL);
        newWord("alla", ALL_WORD, 0, NULL);
        break;
    case L_GERMAN:
        newWord("gehen", NOISE_WORD, 0, NULL);
        newWord("sie", THEM_WORD, 0, NULL);
        newWord("ausser", EXCEPT_WORD, 0, NULL);
        newWord("und", CONJUNCTION_WORD, 0, NULL);
        newWord("alles", ALL_WORD, 0, NULL);
        newWord("der", NOISE_WORD, 0, NULL);
        newWord("die", NOISE_WORD, 0, NULL);
        newWord("das", NOISE_WORD, 0, NULL);
        break;
    default:
        SYSERR("Unrecognized language", nulsrcp);
        break;
    }
}
```

<!--
alan-if/alan/compiler/wrd.c | 2021/11/17 | Alan 3.0beta8
-->

-------------------------------------------------------------------------------

# Reference Links

- [_The ALAN Adventure Language Reference Manual_][The ALAN Manual] — online edition:
    + [§3.3. Options][§3.3.]
    + [§5.2. Player Input][§5.2.]
    + [Appendix E: Predefined Player Words][App. E]


<!-----------------------------------------------------------------------------
                               REFERENCE LINKS                                
------------------------------------------------------------------------------>

<!-- ALAN Manual -->

[The ALAN Manual]: https://alan-if.github.io/alan-docs/manual-beta/manual.html "The ALAN Manual (online edition)"

[§5.2.]: https://alan-if.github.io/alan-docs/manual-beta/manual.html#_player_input "The ALAN Manual » §5.2. Player Input"
[§3.3.]: https://alan-if.github.io/alan-docs/manual-beta/manual.html#_options "The ALAN Manual » §3.3. Options"
[App. E]: https://alan-if.github.io/alan-docs/manual-beta/manual.html#_predefined_player_words "The ALAN Manual » Appendix E: Predefined Player Words"

<!-- ALAN source code -->

[wrd.c:181]: https://github.com/alan-if/alan/blob/master/compiler/wrd.c#L181 "View the source file on Bitbucket"


<!-- Pivotal ----------------------------------------------------------------->


<!-- #3991234 » Language texts in external files  -->

[Pivotal #3991234]: https://www.pivotaltracker.com/n/projects/92303/stories/3991234 "View it on Pivotal Tracker"

<!-- #3991235 »  How to handle special dictionary entries in unsupported languages? -->

[Pivotal #3991235]: https://www.pivotaltracker.com/n/projects/92303/stories/3991235 "View it on Pivotal Tracker"
