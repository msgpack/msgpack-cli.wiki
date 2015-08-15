# MessagePackConvert.ToDateTimeOffset Method 
 

Convert specified <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a> to <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_self">DateTimeOffset</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static DateTimeOffset ToDateTimeOffset(
	long value
)
```

**VB**<br />
``` VB
Public Shared Function ToDateTimeOffset ( 
	value As Long
) As DateTimeOffset
```

**VB Usage**<br />
``` VB Usage
Dim value As Long
Dim returnValue As DateTimeOffset

returnValue = MessagePackConvert.ToDateTimeOffset(value)
```

**C++**<br />
``` C++
public:
static DateTimeOffset ToDateTimeOffset(
	long long value
)
```

**F#**<br />
``` F#
static member ToDateTimeOffset : 
        value : int64 -> DateTimeOffset 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">System.Int64</a><br /><a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a> value which is unpacked from packed message and may represent date-time value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_self">DateTimeOffset</a><br /><a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_self">DateTimeOffset</a>. Offset of this value always 0.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackConvert">MessagePackConvert Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />