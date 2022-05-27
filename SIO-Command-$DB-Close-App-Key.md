This is a command for Device $70 - The FujiNet Device itself (see [[SIO-Commands-for-Device-ID-$70]]).

 Close App Key ($DB)

## Description

This command is currently not needed, but exists for possible future use. Both the [Write App Key](SIO-Command-$DE-Write-App-Key) and [Read App Key](SIO-Command-$DD-Read-App-Key) will immediately close the key after the command is executed.

## Parameters

| DCB    |Value |
|---     |---   |
| DDEVIC | $70  |
| DUNIT	 | $01 	|
| DCOMND | $DB  |
| DSTATS | $00  |
| DBUF   | 0 - not used |
| DTIMLO | 15   | 
| DBYT   | 0 |
| DAUX  | 0 - not used |


## Examples

See [appkey-sample in the fujinet-apps](https://github.com/FujiNetWIFI/fujinet-apps/tree/master/appkey-sample) repository.

## See Also

* [Open App Key](SIO-Command-$DC-Open-App-Key) 
* [Read App Key](SIO-Command-$DD-Read-App-Key)
* [Write App Key](SIO-Command-$DE-Write-App-Key)
