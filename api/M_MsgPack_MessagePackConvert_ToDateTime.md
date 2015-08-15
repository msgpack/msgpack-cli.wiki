# MessagePackConvert.ToDateTime Method 
 

Convert specified <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a> to <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_self">DateTime</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static DateTime ToDateTime(
	long value
)
```

**VB**<br />
``` VB
Public Shared Function ToDateTime ( 
	value As Long
) As DateTime
```

**VB Usage**<br />
``` VB Usage
Dim value As Long
Dim returnValue As DateTime

returnValue = MessagePackConvert.ToDateTime(value)
```

**C++**<br />
``` C++
public:
static DateTime ToDateTime(
	long long value
)
```

**F#**<br />
``` F#
static member ToDateTime : 
        value : int64 -> DateTime 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">System.Int64</a><br /><a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a> value which is unpacked from packed message and may represent date-time value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_self">DateTime</a><br /><a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_self">DateTime</a>. This value is always UTC.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackConvert">MessagePackConvert Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />