
Without analysing the records being imported, and the contents of Oracle after import, I would need to make an educated guess. I have seen similar effect in records before. The records being imported were MARC-8 records and were converted to Unicode, using the CESU-8 encodings (in Voyager's case).

In MARC-8 there are two important differences with diacritics when compared to Unicode. In Unicode the diacritics follow the base character, and as a rule the codepoints are positioned from the bottom of the stack to the top of the stack.

So __ế__ would be __e◌̂◌́__, i.e. U+0065 (LATIN SMALL LETTER E), then U+0302 (COMBINING CIRCUMFLEX ACCENT), then finally U+0301 (COMBINING ACUTE ACCENT). For [MARC-8](https://www.loc.gov/marc/specifications/speccharmarc8.html#combine), the diacritics would be ordered from the top to the bottom, preceding the base: __◌́◌̂e__.

There are two potential problems that can be observed in bibliographic data:

1. A naïve approach, where characters are converted but diacritics are left in the position they occur in, in MARC-8 data, so that in Unicode they are applied to the preceding base character.
2. The diacritics as a group are moved after the base character, but the relative order of the diacritics to the base character remains the same, i.e. the characters are not reordered according to Unicode.

Both 1 and 2 occur from faulty MARC-8 to Unicode conversion code.

THis may be what is occurring, but without further detail and analysis, it is an assumption.