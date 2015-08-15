# Unpacker.ReadNullableMessagePackExtendedTypeObject Method 
 

Reads next nullable <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a> value from current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public virtual bool ReadNullableMessagePackExtendedTypeObject(
	out Nullable<MessagePackExtendedTypeObject> result
)
```

**VB**<br />
``` VB
Public Overridable Function ReadNullableMessagePackExtendedTypeObject ( 
	<OutAttribute> ByRef result As Nullable(Of MessagePackExtendedTypeObject)
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim result As Nullable(Of MessagePackExtendedTypeObject)
Dim returnValue As Boolean

returnValue = instance.ReadNullableMessagePackExtendedTypeObject(result)
```

**C++**<br />
``` C++
public:
virtual bool ReadNullableMessagePackExtendedTypeObject(
	[OutAttribute] Nullable<MessagePackExtendedTypeObject>% result
)
```

**F#**<br />
``` F#
abstract ReadNullableMessagePackExtendedTypeObject : 
        result : Nullable<MessagePackExtendedTypeObject> byref -> bool 
override ReadNullableMessagePackExtendedTypeObject : 
        result : Nullable<MessagePackExtendedTypeObject> byref -> bool 
```


#### Parameters
&nbsp;<dl><dt>result</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_self">System.Nullable</a>(<a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a>)<br />\[Missing <param name="result"/> documentation for "M:MsgPack.Unpacker.ReadNullableMessagePackExtendedTypeObject(System.Nullable{MsgPack.MessagePackExtendedTypeObject}@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />The nullable <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a> value read from current data source successfully.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException</a></td><td>Cannot read a value because the underlying stream unexpectedly ends.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>A value read from data source is not compatible for the nullable <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a> type.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />