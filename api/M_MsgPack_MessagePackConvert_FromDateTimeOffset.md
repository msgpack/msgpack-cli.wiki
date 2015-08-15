# MessagePackConvert.FromDateTimeOffset Method 
 

Convert specified <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_self">DateTimeOffset</a> to <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a> as MessagePack defacto-standard.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static long FromDateTimeOffset(
	DateTimeOffset value
)
```

**VB**<br />
``` VB
Public Shared Function FromDateTimeOffset ( 
	value As DateTimeOffset
) As Long
```

**VB Usage**<br />
``` VB Usage
Dim value As DateTimeOffset
Dim returnValue As Long

returnValue = MessagePackConvert.FromDateTimeOffset(value)
```

**C++**<br />
``` C++
public:
static long long FromDateTimeOffset(
	DateTimeOffset value
)
```

**F#**<br />
``` F#
static member FromDateTimeOffset : 
        value : DateTimeOffset -> int64 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_self">System.DateTimeOffset</a><br /><a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_self">DateTimeOffset</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a><br />UTC epoc time from 1970/1/1 0:00:00, in milliseconds.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackConvert">MessagePackConvert Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />