The following screenshot is from a catalogue search of bibliographic records in a Voyager install. The same issues can be seen on other platforms.

![Malformed Vietnamese catalogue entry](https://raw.githubusercontent.com/enabling-languages/library-i18n/main/documents/img/malformed_vietnamese_in_catalog.png)

The stacking diacritics that interact typographically are inverted. By interacting typographically, I mean that both diacritics belong to the same combining class and are positioned in the same region with respect to the base character, the vowel in this instance.

The title displays as _Hué̂, di sản & cuộc só̂ng_, rather than _Huế, đi sản & cuộc sống_.

The impact of the relative positioning of diacritics with respect to base character depends on how the diacritics interact.

<table>
    <thead>
        <tr>
            <th>Character</th>
            <th colspan="2">Unicode sequences</th>
            <th>Description</td>
        </tr>
    <thead>
    <tbody>
        <tr>
            <td style="font-size: 24px !important;">e&#x0302;&#x0301;</td>
            <td>U+0065 U+0302 U+0301 (e&#x0302;&#x0301;)</td>
            <td>U+0065 U+0301 U+0302 (e&#x0301;&#x0302;)</td>
            <td>They have the same combining class. Do interact typographically, order matters. They are not canonically equivalent. For the Vietnamese, column two is correct, column 3 is wrong.</td>
        </tr>
        <tr>
            <td style="font-size: 2.0em">e&#x0323;&#x0302;</td>
            <td>U+0065 U+0323 U+0302 (e&#x0323;&#x0302;)</td>
            <td>U+0065 U+0302 U+0323 (e&#x0302;&#x0323;)</td>
            <td>They have different combining classes. Do not interact typographically, order doesn't matter. Canonically equivalent. For Vietnamese, either is correct. But should be normalised.</td>
        </tr>
    </tbody>
<table>

As can be seen from the table, for Unicode, diacritics are placed after the base character. Canonically ordered diacritics go from the bottom of the stack to the top. The order would be __Hue◌̂◌́, đi sa◌̉n & cuo◌̣◌̂c so◌̂◌́ng__.

In MARC-8 there are two important differences with diacritics when compared to Unicode. MARC-8 characters are positioned before their base character, and the diacritics are positioned from top to bottom. The order of MARC-8 characters for this title would be __Hu◌́◌̂e, đi s◌̉an & cu◌̂◌̣oc s◌́◌̂ong__.

Conversion of MARC-8 to Unicode not only requires conversion of the byte sequences from MARC-8 to UTF-8, but also requires repositioning the diacritics after the base character and then the relative reordering of the diacritics.

It is important to note that it is critical to get the reordering of the following characters correct: ằ, ắ, ẵ, ẳ, ầ, ấ, ẫ, ẩ, ề, ế, ễ, ể, ồ, ố, ỗ, and ổ. These are the Vietnamese characters that have stacked diacritics that share the same combining class, and where relative positioning of the diacritics __must__ be correct.

There are two potential problems that can be observed in bibliographic data converted from MARC-8 to Unicode:

1. A naïve approach, where characters are converted, but diacritics are left in the position they occur in, in MARC-8 data, so that in Unicode they are applied to the preceding base character. This would yield __Hú̂e, đi s̉an & cụ̂oc ŝ́ong__.
2. The diacritics, as a group, are repositioned after the base character, but the relative order of the diacritics to the base character remains the same, i.e. the characters are not reordered according to Unicode. This would yield __Hué̂, đi sản & cuộc só̂ng__.

Both 1 and 2 can occur from faulty MARC-8 to Unicode conversions.

© 2022 Enabling Languages<br>
<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/80x15.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License</a>.