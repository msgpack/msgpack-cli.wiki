# Unpacker.ReadNullableSingle Method 
 

Reads next nullable <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_self">Single</a> value from current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[CLSCompliantAttribute(false)]
public virtual bool ReadNullableSingle(
	out Nullable<float> result
)
```

**VB**<br />
``` VB
<CLSCompliantAttribute(false)>
Public Overridable Function ReadNullableSingle ( 
	<OutAttribute> ByRef result As Nullable(Of Single)
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim result As Nullable(Of Single)
Dim returnValue As Boolean

returnValue = instance.ReadNullableSingle(result)
```

**C++**<br />
``` C++
public:
[CLSCompliantAttribute(false)]
virtual bool ReadNullableSingle(
	[OutAttribute] Nullable<float>% result
)
```

**F#**<br />
``` F#
[<CLSCompliantAttribute(false)>]
abstract ReadNullableSingle : 
        result : Nullable<float32> byref -> bool 
[<CLSCompliantAttribute(false)>]
override ReadNullableSingle : 
        result : Nullable<float32> byref -> bool 
```


#### Parameters
&nbsp;<dl><dt>result</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_self">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_self">Single</a>)<br />\[Missing <param name="result"/> documentation for "M:MsgPack.Unpacker.ReadNullableSingle(System.Nullable{System.Single}@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />The nullable <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_self">Single</a> value read from current data source successfully.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException</a></td><td>Cannot read a value because the underlying stream unexpectedly ends.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>A value read from data source is not compatible for the nullable <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_self">Single</a> type.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />