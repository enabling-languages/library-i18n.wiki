The code-table for [Extended Latin (ANSEL)](https://memory.loc.gov/diglib/codetables/45.html) provides the following data for _alif_ and _ayn_:

|MARC-8  |MARC-8 as C1 |UCS  |UTF-8  |CHAR  |C?  |NAME  |ALT  |ALT UTF-8  |
|------  |-----------  |---  |-----  |----  |--  |----  |---  |---------  |
|2E	     |AE           |02BC |CABC   |ʼ     |    |ALIF / MODIFIER LETTER APOSTROPHE  |  |  |
|30	     |B0           |02BB |CABB   |ʻ     |    |AYN / MODIFIER LETTER TURNED COMMA  |  |  |

The MARC-8 to Unicode tables provide both the MARC-8 (ANSEL) character name and the corresponding Unicode name. _Alif_ and _ayn_ are the corresponding MARC-8 (ANSEL) character names under discussion.

[Proposal 2005-05](https://www.loc.gov/marc/marbi/2005/2005-05.html) changed the mapping of MARC-8 to Unicode codepoints for _alif_ from U+02BE (MODIFIER LETTER RIGHT HALF RING) to U+02BC (MODIFIER LETTER APOSTROPHE). The existing mapping table on the Library of Congress website reflects this change.

Unicode's [Spacing Modifier Letters](https://unicode.org/charts/PDF/U02B0.pdf) contains the following data for U+02BB and U+02BC:

```txt
02BC ʼ MODIFIER LETTER APOSTROPHE
  = apostrophe
  • glottal stop, glottalization, ejective
  • many languages use this as a letter of their alphabets
  • used as a tone marker in Bodo, Dogri, and Maithili
  • 2019 ’ is the preferred character for a punctuation apostrophe
  → 0027 ' apostrophe
  → 0313 ◌̓ combining comma above
  → 0315 ◌̕ combining comma above right
  → 055A ՚ armenian apostrophe
  → 07F4 ߴ nko high tone apostrophe
  → 1FBF  ̓ greek psili
  → 2019 ’ right single quotation mark
02BB ʻ MODIFIER LETTER TURNED COMMA
  • typographical alternate for 02BD ʽ or 02BF ʿ
  • used in some Polynesian orthographies for glottal stop
  • Hawaiʻian: ʻokina
  • Tongan: fakauʻa
  → 0312 ◌̒ combining turned comma above
  → 07F5 ߵ nko low tone apostrophe
  → 2018 ‘ left single quotation mark
```

Other transliteration and transcription systems use the following Unicode characters:

```txt
02BE ʾ MODIFIER LETTER RIGHT HALF RING
  • transliteration of Arabic hamza (glottal stop)
  • transliteration of Hebrew alef
  → 055A ՚ armenian apostrophe
  → 05D0 א hebrew letter alef
  → 0621 ء arabic letter hamza
02BF ʿ MODIFIER LETTER LEFT HALF RING
  • transliteration of Arabic ain (voiced pharyngeal fricative)
  • transliteration of Hebrew ayin
  → 0559 ՙ armenian modifier letter left half ring
  → 05E2 ע hebrew letter ayin
  → 0639 ع arabic letter ain
```

The post-1997 tables do not indicate which codepoints to use.

## Alif

In the 1997 edition of the romanisation tables, Latin _alif_ was represented by the MARC-8 byte sequence `AE`. The equivalent Unicode codepoint was U+02BE (MODIFIER LETTER RIGHT HALF RING) but was updated to U+02BC (MODIFIER LETTER APOSTROPHE) in 2005.

1997 tables that use _alif_: Amharic, Arabic, Azerbaijani, Burmese, Hebrew and Yiddish, Kashmiri, Khmer, Korean, Kurdish, Moplah (Arabi Malayalam), Non-Slavic Cyrillic, Ottoman Turkish, Persian, Pashto, Tigrinya, Urdu.

A closed [Sinopia issue](https://github.com/LD4P/sinopia_editor/issues/2526#issuecomment-700253842) indicates some confusion on the correct character to use.

## Ayn

_Ayn_ was represented in the 1997 tables by the MARC-8 byte sequence `B0`. The equivalent Unicode codepoint was U+02BF (MODIFIER LETTER LEFT HALF RING), but this was changed to U+02BB (MODIFIER LETTER TURNED COMMA) in 1999.

1997 tables that use _ayn_: Amharic, Arabic, Armenian, Azerbaijani, Balinese, Burmese, Divehi, Georgian, Hebrew and Yiddish, Kashmiri, Khmer, Korean, Kurdish, Lao, Lepcha, Moplah (Arabi Malayalam), Non-Slavic Cyrillic, Ottoman Turkish, Persian, Pashto, Sindhi, Thai, Tigrinya, Urdu

A closed [Sinopia issue](https://github.com/LD4P/sinopia_editor/issues/2526#issuecomment-700257257) indicates some confusion on the correct character to use.

© 2022 Enabling Languages<br>
<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/80x15.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License</a>.