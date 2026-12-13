The HTML parser lets an 8-bit program read values out of a web page. The FujiNet fetches and
parses the page. The program then asks for one value at a time with a CSS selector, much like a
JSON pointer with the [JSON parser](JSON-Parser).

For RSS and Atom feeds and other XML, use the [XML Parser](XML-Parser) instead.

## Steps

| Step | fujinet-lib | Atari BASIC |
|---|---|---|
| Open the URL | `network_open(spec, OPEN_MODE_HTTP_GET, OPEN_TRANS_NONE)` | `OPEN #1,12,0,"N:https://..."` |
| Choose the HTML parser and parse | `network_html_parse(spec)` | `XIO 252,#1,12,2,"N:"` then `XIO 80,#1,12,0,"N:"` |
| Set query flags (optional) | `network_set_query_param(spec, QUERY_OUTPUT_ASCII)` | the fourth argument of `XIO 81` |
| Query | `network_html_query(spec, selector, buf)` | `XIO 81,#1,12,0,"selector"` |
| Read the value | (returned by the query) | `INPUT #1,A$` |
| Close | `network_close(spec)` | `CLOSE #1` |

## Query syntax

Queries are CSS selectors, the same ones you'd write in a stylesheet. FujiNet adds one extension:
an `@attr` suffix returns that attribute's value instead of the element's text.

| Selector | Matches |
|---|---|
| `h1` | An element name. |
| `.headline` | An element by class. |
| `#tracking-waiting` | An element by id. |
| `ul.news a` | A descendant: an `a` anywhere inside `ul.news`. |
| `ul > li` | A direct child. |
| `h2 + p`, `h2 ~ p` | The next sibling, or any later sibling. |
| `[href]`, `[rel="next"]` | An attribute that exists, or equals a value. |
| `[href^="https"]`, `[href$=".zip"]`, `[href*="fujinet"]` | An attribute that starts with, ends with, or contains a value. Also `~=` and `\|=`. |
| `tr:nth-child(2)` | Position among siblings. Also `:first-child`, `:last-child`, `:nth-last-child()`, `:nth-of-type()`, `:only-child` and `even`/`odd`. |
| `li:has(a)`, `li:not(.ad)` | An element that contains a match, or doesn't match. |
| `p:contains("FujiNet")` | An element whose text contains a string. |
| `a.download@href` | The `href` attribute of each match instead of its text. |

- An element's value is all of its text, including the text of its child elements. Entities
  such as `&amp;` are decoded.
- If a matched element doesn't have the attribute, the value is empty (just the end-of-line
  character), not "no match".
- Because `@` starts the attribute suffix, a selector can't contain `@` anywhere else.
- A malformed selector matches nothing. It never causes an error.

### Finding a selector

Open the page in a desktop browser, right-click the value you want, and choose *Inspect*. Look
for an `id` or `class` on the element or on one of its parents, and build the selector from that.
Selectors based on ids and classes keep working when a page's layout changes. Long paths of
`div > div > div` break easily.

## Iterating through matches

A selector can match more than one element, so the parser returns one match at a time:

1. **Send the same selector again to get the next match.** The first `ul.news a` returns the
   first link, and an identical second query returns the second.
2. **Send a different selector to start over.** Changing the selector, or parsing again, resets
   to the first match.
3. **Zero bytes back means you're done.** When the matches run out, nothing comes back:
   `STATUS` reports 0 bytes waiting, and a read returns EOF (error 136). A match with empty text
   still sends its end-of-line character, so `STATUS` reports 1.

In C, `network_html_query()` removes the end-of-line, so it returns 0 both when the matches run
out and for a match with empty text. If some values can be empty, stop the loop on a value that
never is.

Because a repeat means "next", you can't read the same match twice in a row. To read it again,
send a different selector in between, then repeat the original.

To read several values from each row of a table or list and keep them together, ask by position
instead of by repetition, with `:nth-child(n)`. The example below does this.

## Output

Each value ends with the platform's end-of-line character (0x9B on the Atari), so `INPUT` reads
one value at a time. `network_html_query()` removes it.

By default, text comes back as UTF-8. The `QUERY_OUTPUT_ASCII` flag (16) turns typographic
characters into plain ASCII. For example, an en dash becomes `-`, curly quotes become straight
quotes, and `é` becomes `e`. Set it after choosing the parser, because query flags are stored on
the parser. In Atari BASIC, pass 16 as the fourth argument of `XIO 81`.

## Errors and limits

- The parser accepts any HTML. Like a browser, it repairs unclosed tags and bad nesting instead
  of rejecting the page.
- Pages over 512 KB are cut off at 512 KB.

## Example: TNFS server status

`https://fujinet.online/tnfs-server-status/` shows a table of public TNFS servers. Each row
looks like this:

```html
<tbody>
  <tr>
    <td>tnfs.fujinet.online</td>
    <td><span ...><img src=".../up.svg" alt="up"></span></td>     <!-- TCP -->
    <td><span ...><img src=".../up.svg" alt="up"></span></td>     <!-- UDP -->
    <td></td>                                                       <!-- downtime -->
  </tr>
  ...
  <tr><td colspan="4">Last checked TNFS status at ...</td></tr>
</tbody>
```

The server name is the text of the first cell. The status is the `alt` attribute of the icon in
the second cell, so that query ends in `@alt`.

The programs read one row at a time with `tr:nth-child(n)`, so each server stays paired with its
status. They ask for the status first. The last row has no status icon, so an empty status means
there are no servers left.

### fujinet-lib

```c
#include <stdio.h>
#include <fujinet-network.h>

#define PAGE "N1:HTTPS://fujinet.online/tnfs-server-status/"

char query[256];        /* the query command always sends 256 bytes */
char server[256];
char tcp[256];

int main(void)
{
    uint8_t row;

    network_open(PAGE, OPEN_MODE_HTTP_GET, OPEN_TRANS_NONE);
    network_html_parse(PAGE);

    for (row = 1; ; row++) {
        sprintf(query, "tbody tr:nth-child(%u) td:nth-child(2) img@alt", row);
        if (network_html_query(PAGE, query, tcp) == 0)
            break;
        sprintf(query, "tbody tr:nth-child(%u) td:nth-child(1)", row);
        network_html_query(PAGE, query, server);
        printf("%-24s %s\n", server, tcp);
    }

    network_close(PAGE);
    return 0;
}
```

### Atari BASIC

```basic
10 DIM S$(40),U$(10),Q$(60)
20 OPEN #1,12,0,"N:HTTPS://fujinet.online/tnfs-server-status/"
30 XIO 252,#1,12,2,"N:":REM PARSER 2=HTML
40 XIO 80,#1,12,0,"N:":REM PARSE
50 FOR R=1 TO 99
60 Q$="tbody tr:nth-child(":Q$(LEN(Q$)+1)=STR$(R)
70 Q$(LEN(Q$)+1)=") td:nth-child(2) img@alt"
80 XIO 81,#1,12,0,Q$
90 STATUS #1,S:IF PEEK(746)+256*PEEK(747)=0 THEN 160
100 INPUT #1,U$
110 Q$="tbody tr:nth-child(":Q$(LEN(Q$)+1)=STR$(R)
120 Q$(LEN(Q$)+1)=") td:nth-child(1)"
130 XIO 81,#1,12,0,Q$
140 INPUT #1,S$:? S$;" ";U$
150 NEXT R
160 CLOSE #1
```

Lines 60 and 70 build the status query for row `R`, such as
`tbody tr:nth-child(3) td:nth-child(2) img@alt`. Lines 110 and 120 build the name query for the
same row. `STATUS` stores the number of bytes waiting in locations 746 and 747, and line 90 ends
the loop when it is 0.

Output:

```
tnfs.fujinet.online up
apps.irata.online up
fujinet.abbuc.de up
...
tnfs.turiecfoto.sk down
coconet.ddns.net up
...
```

### Notes for Atari BASIC

- Don't put `N:` at the front of a query. The open channel already names the device, and the
  FujiNet treats the whole string as the query.
- Class names, ids and attribute values are case-sensitive, and the Atari starts in caps lock.
  Press CAPS, or `POKE 702,0`, before typing lowercase selectors.
- Passing the query without a `CHR$(0)` at the end needs the latest firmware. On an older build,
  run `Q$(LEN(Q$)+1)=CHR$(0)` before each `XIO 81`.

## Checking for firmware support

The HTML parser currently needs a recent nightly build. Release 1.6.1 and earlier don't have it. Check
for it after opening the page, so the program can ask the user to update instead of showing
nothing:

```c
network_open(PAGE, OPEN_MODE_HTTP_GET, OPEN_TRANS_NONE);
if (network_html_parse(PAGE) != FN_ERR_OK) {
    printf("Update your FujiNet firmware to read web pages.\n");
    network_close(PAGE);
    return 1;
}
if (network_html_query(PAGE, "title", buf) <= 0)
    printf("Nothing found. Your FujiNet firmware may be too old.\n");
```

- On the Atari, Lynx and RC2014, older firmware rejects the HTML parser, so
  `network_html_parse()` returns an error. In Atari BASIC, `XIO 252` with mode 2 fails with
  error 144.
- On the Apple II, CoCo and Adam, older firmware ignores the choice of parser without an error.
  Every query then comes back empty. Run a query you know matches the page, such as its
  `title`, and treat an empty result as a sign of old firmware.
