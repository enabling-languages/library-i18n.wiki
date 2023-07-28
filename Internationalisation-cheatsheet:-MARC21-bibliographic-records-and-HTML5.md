<table>
    <thead>
        <tr>
            <th>Task</th>
            <th>MARC21</th>
            <th>HTML5</th>
            <th>XML</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><p>Declare encoding</p></td>
            <td><p><a href="https://www.loc.gov/marc/bibliographic/bdleader.html">Leader position 09</a></p><p>[space] = MARC-8; <strong>a</strong> = UTF-8</p></td>
            <td><code>&lt;meta charset="UTF-8"&gt;</code></td>
            <td>Use  <code>encoding</code> attribute of XML declaration:<br><code>&lt;?xml version="1.0" encoding="utf-8"?&gt;</code></td>
        </tr>
         <tr>
            <td><p>User interface language</p></td>
            <td><p>-</p></td>
            <td><code>&lt;html lang="en"&gt;</code><br>Use BCP-47 language tag</td>
            <td>Use  <code>xml:lang</code> (or the schema's equivalent) on the root element</td>
        </tr>
         <tr>
            <td rowspan=2><p>Cataloguing language</p></td>
            <td rowspan=2><p><a href="https://www.loc.gov/marc/bibliographic/bd040.html">040$b</a></p> <p>Use ISO 639-2/B</p></td>
            <td><p>If cataloguing language is also the UI language: <code>&lt;html lang="en"&gt;</code></p><p>Use BCP-47 language tag</p></td>
            <td><p>If cataloguing language is also the UI language, use <code>xml:lang</code> attribute on root element.</p><p>Use BCP-47 language tag</p></td>
        </tr>
         <tr>
            <td><p>If catalogue language is <strong>not</strong> the UI language: add the <code>lang</code> attribute to the relevant elements</p><p>Use BCP-47 language tag</p></td>
            <td><p>If catalogue language is <strong>not</strong> the UI language: add the  <code>xml:lang</code> attribute to the relevant elements</p><p>Use BCP-47 language tag</p></td>
        </tr>
         <tr>
            <td rowspan=2><p>Language of resource</p></td>
            <td rowspan=2><p>Use <a href="https://www.loc.gov/marc/bibliographic/bd008.html">008 positions 35-37</a> and <a href="https://www.loc.gov/marc/bibliographic/bd041.html">041</a> as specified in MARC21 documentation. </p><p>Default language tagging schema is ISO 639-2/B. Alternative schemas can be specified and used.<p></td>
            <td><p>Add the <code>lang</code> attribute to the relevant elements</p><p>Use BCP-47 language tag</p></td>
             <td><p>Add the <code>xml:lang</code> attribute to the relevant elements</p><p>Use BCP-47 language tag</p></td>
        </tr>
        <tr>
            <td colspan=2><p>For fields containing romanised data, use the <code>008 (35-37)</code> and/or <code>041</code> to construct a BCP47 language tag using the T extension.</p>
            <p><code>lang_subtag-Latn-t-lang_subtag-script_subtag-m0-alaloc-YEAR</code></p>
            <p>N.B. There is no data available in the MARC record to indicate the version of the relevant romanisation table that has been used.</p>
        </tr>
         <tr>
            <td><p>Text direction</p></td>
            <td><p><a href="https://www.loc.gov/marc/bibliographic/ecbdcntf.html">880$6</a> linkage subfield can include an orientation code to indicate direction. LTR is default and no code is added. Orientation code for RTL is <code>r</code>. The orientation code is used with and follows the script identification code.</p><p>In Unicode records, <a href="https://help.oclc.org/Metadata_Services/Connexion/Connexion_client_3_0/International_cataloging/Input_methods_for_languages_that_use_non-Latin_scripts/Catalog_using_Arabic_scripts?sl=en#Use_Unicode_formatting_characters_to_control_bidirectional_data">Unicode formatting characters</a> are available, but their use is discouraged in MARC21 records.</p></td>
            <td><p>Use <code>dir</code> attribute on relevant block or inline elements<br>Valid values: <code>ltr</code> (default), <code>rtl</code> or <code>auto</code>. Alternatively, the <code>bdi</code> element with appropriate <code>dir</code> attribute and value. <code>bdi</code> defaults to <code>auto</code>.</p><p>If directional formatting characters are in the string, they should be replaced with the correct HTML5 markup.</p></td>
            <td><p>Use <code>its:dir</code> (or the schema's equivalent) on the relevant elements.</p></td>
        </tr>
        <tr>
            <td><p>Identify scripts</p></td>
            <td><p><a href="https://www.loc.gov/marc/bibliographic/ecbdcntf.html">880$6</a> linkage subfields can contain script identification codes.</p><p>For MARC-8 this is limited to Arabic, Latin, Han ideographs, Cyrillic, Greek, and Hebrew, refer to the MARC21 documentation. In UTF-8 encoded MARC21 records, you can use the ISO 15924 4-alpha or 3-digit script codes.</p><p>The <a href="https://www.loc.gov/marc/bibliographic/bd066.html">066</a> field, is system generated, and specifies the scripts or MARC-8 tables present within the record.</p></td>
            <td colspan=2><p>Script subtag used in BCP 47 language tag, if language subtag does not have suppress script field.</p></td>
        </tr>
    </tbody>
</table>

## Resources

* [BCP 47](https://tools.ietf.org/search/bcp47) (Tags for Identifying Languages) (IANA)
* [BCP 46 language subtag registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) (IANA)
* [BCP47 language subtag lookup](https://r12a.github.io/app-subtags/)
* [Character pickers](https://r12a.github.io/pickers/)
* [Guidelines for contributing non-Latin script bibliographic records to WorldCat](https://help.oclc.org/Metadata_Services/Connexion/Connexion_client_3_0/International_cataloging/Get_started/20Guidelines_for_contributing_non_Latin_script_bibliographic_records_to_WorldCat#How_the_client_manages_non-Latin_script_data_in_bibliographic_records) (OCLC)
* [How to use Unicode controls for bidi text](https://www.w3.org/International/questions/qa-bidi-unicode-controls) (W3C)
* [ISO 15924 Registration Authority](https://www.unicode.org/iso15924/)  (Unicode)
* [ISO 639-2 Registration Authority](https://www.loc.gov/standards/iso639-2/)  (LC)
* MARC21 [multiscript records](https://www.loc.gov/marc/bibliographic/ecbdmulti.html) (LC)
* [Uniview](https://r12a.github.io/uniview/)
* [W3C internationalization checker](https://validator.w3.org/i18n-checker/)
* [W3C internationalization working group](https://www.w3.org/blog/international/), start with [Getting Started with Internationalization](https://www.w3.org/International/i18n-drafts/getting-started/index.html)
* [Work with international records](https://help.oclc.org/Metadata_Services/Connexion/Connexion_client_3_0/International_cataloging/Work_with_international_records) (OCLC)

<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a>.