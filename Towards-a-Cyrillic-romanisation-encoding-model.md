# Towards a Cyrillic romanisation encoding model

The ALA-LC Cyrillic romanisation tables make use of non-spacing ligature ties in the romanisation of a range of Cyrillic characters. MARC-8 Extended Latin (ANSEL) character repertoire used two diacritics, one of each letter, to display the ligature ties. The Unicode standard contains two equivalent non-spacing characters: __Combining Ligature Left Half (U+FE20)__ and __Combining Ligature Right Half (U+FE21)__. Unicode also has a double width non-spacing mark, __Combining Double Inverted Breve (U+0361)__.

The original MARC-8 to Unicode mapping of __LIGATURE, FIRST HALF (EB)__ to  __Combining Ligature Left Half (U+FE20)__, and __LIGATURE, SECOND HALF (EC)__ to __Combining Ligature Right Half (U+FE21)__. In 2004, the mapping table was updated, mapping a string containing __LIGATURE, FIRST HALF (EB)__ and __LIGATURE, SECOND HALF (EC)__ to __Combining Double Inverted Breve (U+0361)__, inline with the Unicode's recommendations to use U+0361 instead of U+FE20 and U+FE21.

The two half marks are more common than the single double diacritic, and font support for U+FE20, U+FE21, and U+0361 is very limited. These diacritics require OpenType fonts, that support these diacritics and diacritic stacking, and sophisticated font rendering support.

## Examples from the Church Slavic romanisation table

<table>
    <thead>
        <tr>
            <th>Cyrillic glyph</th>
            <th>Half form</th>
            <th>Double span diacritic</th>
            <th>Romanised glyph</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="2" style="text-align:center; font-size:2.0em; font-family: Gentium Plus, Noto Serif, Noto Sans;">ѥ</td>
            <td>i + ◌︠ + e + ◌︡</td>
            <td>i + ◌͡ + e</td>
            <td rowspan="2" style="text-align:center; font-size:2.0em; font-family: Gentium Plus, Noto Serif, Noto Sans;">i͡e</td>
        </tr>
        <tr>
            <td>U+0069 <span style="color: green; font-weight: 700;">U+FE20</span> U+0065 <span style="color: green; font-weight: 700;">U+FE21</span></td>
            <td>U+0069 <span style="color: blue; font-weight: 700;">U+0361</span> U+0065</td>
        </tr>
        <tr>
            <td rowspan=2 style="text-align:center; font-size:2.0em; font-family: Gentium Plus, Noto Serif, Noto Sans;">ѿ</td>
            <td>o + ◌̄ + ◌︠ + t + ◌︡</td>
            <td>o + ◌̄ + ◌͡ + t</td>
            <td rowspan="2" style="text-align:center; font-size:2.0em; font-family: Gentium Plus, Noto Serif, Noto Sans;">ō͡t</td>
        </tr>
        <tr>
            <td>U+006F <span style="color: green; font-weight: 700;">U+0304</span> <span style="color: green; font-weight: 700;">U+FE20</span> U+0074 <span style="color: green; font-weight: 700;">U+FE21</span></td>
            <td>U+006F <span style="color: green; font-weight: 700;">U+0304</span> <span style="color: blue; font-weight: 700;">U+0361</span> U+0074</td>
        </tr>
        <tr>
            <td rowspan=2 style="text-align:center; font-size:2.0em; font-family: Gentium Plus, Noto Serif, Noto Sans;">ѩ</td>
            <td>i + ◌︠ + e + ◌̨ + ◌︡</td>
            <td>i + ◌͡ + e + ◌̨</td>
            <td rowspan=2 style="text-align:center; font-size:2.0em; font-family: Gentium Plus, Noto Serif, Noto Sans;">i͡ę</td>
        </tr>
        <tr>
            <td>U+0069 <span style="color: green; font-weight: 700;">U+FE20</span> U+0065 <span style="color: #CC5500; font-weight: 700;">U+0328</span> <span style="color: green; font-weight: 700;">U+FE21</span></td>
            <td>U+0069 <span style="color: blue; font-weight: 700;">U+0361</span> U+0065 <span style="color: #CC5500; font-weight: 700;">U+0328</span></td>
        </tr>
    </tbody>
</table>

The following diacritics are used in the above examples:

<table>
    <thead>
        <tr>
            <th>Character</th>
            <th>Codepoint</th>
            <th>Combining class</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>◌͡◌</td>
            <td>U+0361</td>
            <td>Double Above (234)</td>
        </tr>
        <tr>
            <td>◌︠</td>
            <td>U+FE20</td>
            <td>Above (230)</td>
        </tr>
        <tr>
            <td>◌︡</td>
            <td>U+FE21</td>
            <td>Above (230)</td>
        </tr>
        <tr>
            <td>◌̄</td>
            <td>U+0304</td>
            <td>Above (230)</td>
        </tr>
        <tr>
            <td>◌̨</td>
            <td>U+0328</td>
            <td>Attached Below (202)</td>
        </tr>
    </tbody>
</table>

__ѥ__ illustrates the two basic patterns for encoding ligated romanised glyphs in various Cyrillic roanisation tables:

1. __base_character__ plus __Combining Ligature Left Half (U+FE20)__ plus __base_character__ plus __Combining Ligature Right Half (U+FE21)__
2. __base_character__ plus __Combining Double Inverted Breve (U+0361)__ plus __base_character__

__ѿ__ introduces diacritic stacking, where diacritics interact typographically (when using the half forms). __Combining Macron (U+0304)__ and __Combining Ligature Left Half (U+FE20)__ belong to the same combining class. This means that the order of the diacritics is significant.

The sequence U+006F U+0304 U+FE20 U+0074 U+FE21 is not the same as U+006F U+FE20 U+0304 U+0074 U+FE21. They are not canonnically equivalent. Unicode normalisation will not reorder these diacritics. For the first sequence, a well designed font will display U+006F U+0304 U+FE20 U+0074 U+FE21 as the letter __o__ with a __Combining Macron (U+0304)__ directly above the __o__, and __Combining Ligature Left Half (U+FE20)__ directly above the macron.

For the second sequence, U+006F U+FE20 U+0304 U+0074 U+FE21, the order of diacritics is reversed:, giving the letter __o__ with a __Combining Ligature Left Half (U+FE20)__ directly above the __o__, and a __Combining Macron (U+0304)__ stacked directly above the __Combining Ligature Left Half (U+FE20)__ and __o__.

On the other hand, __Combining Macron (U+0304)__ and  __Combining Double Inverted Breve (U+0361)__ have different combining classes, so the sequences U+006F U+0304 U+0361 U+0074 and U+006F U+0361 U+0304 U+0074 are canonically equivalent and should render identically. When the strings are normalised, the diacritics are cannonically ordered to U+006F U+0304 U+0361 U+0074. The cannonically ordered sequence is the preferred form.

__ѩ__ provides an example of multiple diacritics where the diacritics do not interact typographically. The sequence U+0069 U+FE20 U+0065 U+0328 U+FE21 is canonically equivalent to U+0069 U+FE20 U+0065 U+FE21 U+0328, with U+0069 U+FE20 U+0065 U+0328 U+FE21 being the canonically ordered version.

## Examples from the romanisation table for Non-Slavic Languages (in Cyrillic Script)

Most instances of ligature ties in the Non-Slavic table are the simple instances that do not involve multiple diacritics. The one standout example is the romanisation of the Abkhaz letter __ҵ__.



<table>
    <thead>
        <tr>
            <th>Cyrillic glyph</th>
            <th>Half form</th>
            <th>Double span diacritic</th>
            <th>Romanised glyph</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="2" style="text-align:center; font-size:2.0em; font-family: Gentium Plus, Noto Serif, Noto Sans;">ҵ</td>
            <td></td>
            <td>t+ ◌͡ + CGJ +◌̇ + s</td>
            <td rowspan="2" style="text-align:center; font-size:2.0em; font-family: Noto Serif, Noto Sans;line-hieght: 1.8em;">t͡͏̇s</td>
        </tr>
        <tr>
            <td><em>No valid Unicode sequence.</em></td>
            <td>U+0074 <span style="color: blue; font-weight: 700;">U+0361</span> <span style="color: purple; font-weight: 700;">U+034F</span> <span style="color: green; font-weight: 700;">U+0307</span> U+0073</td>
        </tr>
    </tbody>
</table>

To apply a combining diacritic stacked above the combining double diacritic, it is necessary to use the __Combining Grapheme Joiner (CGJ) U+034F__.

---

<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a>.