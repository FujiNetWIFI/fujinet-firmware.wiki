Thanks to Jeffrey Worley of Cheeze Daddy's House of Funk BBS for taking the time to modify his Carina 2.7 installation to work with #FujiNet!

The following modifications were made:

## MODULE>WAITCALL

```basic
2335 ? #C2;"Atari Telnet Connection Active. Whack a key."
2350 GOSUB 1300:GOSUB 1300:GOSUB 1100:GOSUB 1100
2355 STATUS #C2,X:X=PEEK(747):IF X-C0 OR X>Y THEN Y=X:GOTO 2355
```

For best results, use the max baud rate of 19200

