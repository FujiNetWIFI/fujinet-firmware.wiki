The XML parser lets an 8-bit program read values out of an XML document, such as an RSS or Atom
feed, a podcast feed or an XML API response. The FujiNet fetches and parses the document. The
program then asks for one value at a time with a path query, much like a JSON pointer with the
[JSON parser](JSON-Parser).

For web pages, use the [HTML Parser](HTML-Parser) instead.

## Steps

| Step | fujinet-lib | Atari BASIC |
|---|---|---|
| Open the URL | `network_open(spec, OPEN_MODE_HTTP_GET, OPEN_TRANS_NONE)` | `OPEN #1,12,0,"N:https://..."` |
| Choose the XML parser | `network_set_parser(spec, PARSER_XML)` | `XIO 252,#1,12,3,"N:"` |
| Set query flags (optional) | `network_set_query_param(spec, QUERY_OUTPUT_ASCII)` | the fourth argument of `XIO 81` |
| Parse | `NETCALL(NETCMD_PARSE, network_unit(spec))` | `XIO 80,#1,12,0,"N:"` |
| Query | `network_html_query(spec, query, buf)` | `XIO 81,#1,12,0,"/path"` |
| Read the value | (returned by the query) | `INPUT #1,A$` |
| Close | `network_close(spec)` | `CLOSE #1` |

`network_xml_parse()` is coming soon to fujinet-lib. Until it arrives, choose the parser and
parse in two calls, as shown above. `network_html_query()` sends the same query command as
`network_json_query()`, so it works for XML too.

## Query syntax

Queries use a subset of XPath:

| Query | Matches |
|---|---|
| `/rss/channel/item/title` | A path from the root element. The leading `/` is optional. |
| `//title` | A `title` element at any depth. |
| `/rss//title` | A `title` anywhere below `rss`. |
| `/rss/*/item` | `*` matches any element name. |
| `//item[2]` | The second `item` (counting from 1). |
| `//item[@id]` | An `item` that has an `id` attribute. |
| `//item[@id="42"]` | An `item` whose `id` is `42`. |
| `//item[text()="Hello"]` | An `item` whose text is `Hello`. |
| `//enclosure/@url` or `//enclosure@url` | The `url` attribute's value instead of the element's text. |
| `//dc:creator` or `//creator` | Namespace prefixes are part of the name, but a bare name also matches a prefixed one. |

- Element names are case-sensitive.
- A step can have more than one predicate, for example `//item[@type="audio"][2]`.
- An element's value is all of its text, including the text of its child elements. CDATA
  sections and entities such as `&amp;` are resolved.
- An empty or malformed query matches nothing. It never causes an error.

## Iterating through matches

A query can match more than one element, so the parser returns one match at a time:

1. **Send the same query again to get the next match.** The first `//title` returns the first
   title, and an identical second query returns the second.
2. **Send a different query to start over.** Changing the query, or parsing again, resets to
   the first match.
3. **Zero bytes back means you're done.** When the matches run out, nothing comes back:
   `STATUS` reports 0 bytes waiting, and a read returns EOF (error 136). A match with empty text
   still sends its end-of-line character, so `STATUS` reports 1.

In C, `network_html_query()` removes the end-of-line, so it returns 0 both when the matches run
out and for a match with empty text. If some values can be empty, stop the loop on a value that
never is.

Because a repeat means "next", you can't read the same match twice in a row. To read it again,
send a different query in between, then repeat the original.

To read several values from each item and keep them together, ask by position instead of by
repetition: `//item[1]/title`, `//item[1]/dc:creator`, `//item[2]/title`, and so on. Each query
is different, so each starts from its own first match. Stop when `//item[n]/title` comes back
empty.

## Output

Each value ends with the platform's end-of-line character (0x9B on the Atari), so `INPUT` reads
one value at a time. `network_html_query()` removes it.

By default, values come back exactly as the document has them, which is usually UTF-8. The
`QUERY_OUTPUT_ASCII` flag (16) decodes entities and turns typographic characters into plain
ASCII. For example, an en dash becomes `-`, curly quotes become straight quotes, and `é` becomes
`e`. Set it after choosing the parser, because query flags are stored on the parser. In Atari
BASIC, pass 16 as the fourth argument of `XIO 81`.

## Errors and limits

- The document must be well-formed XML. If it isn't, the parse fails: `XIO 80` returns an error,
  and `STATUS` reports it.
- Documents over 512 KB are cut off at 512 KB.

## Example: the fujinet.online news feed

`https://fujinet.online/feed/` is an RSS 2.0 feed:

```xml
<rss version="2.0">
  <channel>
    <title>FujiNet</title>
    <item>
      <title>FujiBlast now available in Lobby</title>
      <dc:creator><![CDATA[Thom Cherryhomes]]></dc:creator>
      ...
    </item>
    <item>
      <title>FujiNet Go Emulators</title>
      ...
```

These programs print the title of every article by sending `/rss/channel/item/title` until it
comes back empty.

### fujinet-lib

```c
#include <stdio.h>
#include <string.h>
#include <fujinet-network.h>

#define FEED "N1:HTTPS://fujinet.online/feed/"

char query[256];        /* the query command always sends 256 bytes */
char title[256];

int main(void)
{
    network_open(FEED, OPEN_MODE_HTTP_GET, OPEN_TRANS_NONE);
    network_set_parser(FEED, PARSER_XML);
    network_set_query_param(FEED, QUERY_OUTPUT_ASCII);
    NETCALL(NETCMD_PARSE, network_unit(FEED));

    strcpy(query, "/rss/channel/item/title");
    while (network_html_query(FEED, query, title) > 0)
        printf("%s\n", title);

    network_close(FEED);
    return 0;
}
```

### Atari BASIC

```basic
10 DIM T$(120)
20 OPEN #1,12,0,"N:HTTPS://fujinet.online/feed/"
30 XIO 252,#1,12,3,"N:":REM PARSER 3=XML
40 XIO 80,#1,12,0,"N:":REM PARSE
60 XIO 81,#1,12,16,"/rss/channel/item/title":REM 16=ASCII
70 STATUS #1,S:IF PEEK(746)+256*PEEK(747)=0 THEN 100
80 INPUT #1,T$:? T$
90 GOTO 60
100 CLOSE #1
```

Line 60 sends the same query on every pass, so each pass gets the next title. `STATUS` stores
the number of bytes waiting in locations 746 and 747. When that number is 0, there are no
titles left, and line 70 ends the loop before `INPUT` would hit an EOF error.

Output:

```
FujiBlast now available in Lobby
FujiNet Go Emulators
TNFSD version 26.0915.1
New bring-up: Intellivision
...
```

### Notes for Atari BASIC

- Don't put `N:` at the front of a query. The open channel already names the device, and the
  FujiNet treats the whole string as the query.
- Element names are case-sensitive, and the Atari starts in caps lock. Press CAPS, or
  `POKE 702,0`, before typing lowercase queries.
- Passing the query as a plain string needs the latest firmware. On an older build, the query
  must end in `CHR$(0)`: put it in a string variable `Q$`, run `Q$(LEN(Q$)+1)=CHR$(0)`, and pass
  `Q$` to `XIO 81`.

## Checking for firmware support

The XML parser needs a recent nightly build. Release 1.6.1 and earlier don't have it. Check
for it when you choose the parser, so the program can ask the user to update instead of showing
nothing:

```c
network_open(FEED, OPEN_MODE_HTTP_GET, OPEN_TRANS_NONE);
if (network_set_parser(FEED, PARSER_XML) != FN_ERR_OK) {
    printf("Update your FujiNet firmware to read XML.\n");
    network_close(FEED);
    return 1;
}
if (!NETCALL(NETCMD_PARSE, network_unit(FEED)))
    printf("The document isn't well-formed XML.\n");
else if (network_html_query(FEED, "/rss/channel/title", buf) <= 0)
    printf("Nothing found. Your FujiNet firmware may be too old.\n");
```

- On the Atari, Lynx and RC2014, older firmware rejects the XML parser, so
  `network_set_parser()` returns an error. In Atari BASIC, `XIO 252` with mode 3 fails with
  error 144.
- On the Apple II, CoCo and Adam, older firmware ignores the choice of parser without an error.
  Every query then comes back empty. Run a query you know matches the document, such as the
  feed's title, and treat an empty result as a sign of old firmware.
