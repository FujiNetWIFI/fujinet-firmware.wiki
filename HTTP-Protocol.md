The HTTP protocol allows for network communications over both HTTP and HTTPS.

## Devicespec

The HTTP protocol devicespec is:

```
N:HTTP://HOST:PORT/PATH/?key=val
```

## Open

Opening an HTTP connection is the same as any other protocol, and is defined here: [N: SIO Open](https://github.com/FujiNetWIFI/fujinet-platformio/wiki/N%3A-SIO-Command-%27O%27---Open)

### AUX1 Values for Open

The aux1 value specifies the HTTP mode to use:

| AUX1 | Mode 
|---   |---
| 4    | GET
| 6    | PROPFIND
| 8    | PUT
| 13   | POST

### AUX2 values for Open

Currently AUX2 is used to specify the translation mode for CR/LF to EOL. [[N: AUX2 Values]]

## GET

When GET is specified, the URL is specified entirely in the devicespec, and subsequent reads will return the HTTP body of the request. Once the body has been returned to the Atari, any subsequent reads will return an error 136 (via the STATUS command).

### GET CIO Example

Here is an example which retrieves a copy of the GPL 3.0 license from GNU.ORG over HTTPS, and displays it.

```
10 DIM A$(128)
11 TRAP 60
20 OPEN #1,4,3,"N:HTTPS://www.gnu.org/licenses/gpl-3.0.txt"
30 INPUT #1,A$
40 ? A$
50 GOTO 40
60 CLOSE #1
70 END
```