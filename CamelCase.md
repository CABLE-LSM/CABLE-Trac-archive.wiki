= CamelCase

New wiki links are automatically created when concatenating capitalized words, such that for example the words 'Camel' and 'Case' concatenated form a link to this [CamelCase](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/CamelCase) page. 

CamelCase is the original wiki convention for creating hyperlinks, with the additional requirement that the capital letters are followed by a lower-case letter; hence "AlabamA" and "ABc" will not be links.

== Customizing the Wiki behavior

While Trac remains faithful to the original Wiki style, it also provides a number of ways to accommodate users with different preferences:
 * To prevent the creation of a link for the [CamelCase](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/CamelCase) word, prefix the word with an exclamation mark (`!`): `CamelCase`.
 * By default a [CamelCase](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/CamelCase) word with no corresponding Wiki page will be rendered as a gray link followed by a question mark. This is useful for example when the [CamelCase](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/CamelCase) style is used to name code artefacts like class names, and a Wiki page is expected to exist to document each class. The behavior can be configured through the [TracIni#wiki-ignore_missing_pages-option "[wiki] ignore_missing_pages"] option in [TracIni](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/TracIni).
 * To automatically insert space characters between the words of a [CamelCase](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/CamelCase) link when rendering the link, enable [TracIni#wiki-split_page_names-option "[wiki] split_page_names"] of [TracIni](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/TracIni).
 * Creation of explicit Wiki links is also easy, see [WikiPageNames](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/WikiPageNames) for details.
 * Wiki formatting can be disabled completely in some places, for example when rendering commit log messages. See the [TracIni#changeset-wiki_format_messages-option "[wiki] wiki_format_messages"] option in [TracIni](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/TracIni).

See [TracIni](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/TracIni) for more information on the available options.

== More information on CamelCase

 * http://c2.com/cgi/wiki?WikiCase
 * http://en.wikipedia.org/wiki/CamelCase

----
See also: [WikiPageNames](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/WikiPageNames), [WikiNewPage](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/WikiNewPage), [WikiFormatting](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/WikiFormatting), [TracWiki](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/TracWiki)
