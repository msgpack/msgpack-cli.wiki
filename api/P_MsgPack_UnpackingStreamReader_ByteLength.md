# UnpackingStreamReader.ByteLength Property 
 

Gets the length of the underlying raw binary length.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public long ByteLength { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property ByteLength As Long
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As UnpackingStreamReader
Dim value As Long

value = instance.ByteLength

```

**C++**<br />
``` C++
public:
property long long ByteLength {
	long long get ();
}
```

**F#**<br />
``` F#
member ByteLength : int64 with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a><br />The length of the underlying raw binary length. This value will not be negative.

## See Also


#### Reference
<a href="T_MsgPack_UnpackingStreamReader">UnpackingStreamReader Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />