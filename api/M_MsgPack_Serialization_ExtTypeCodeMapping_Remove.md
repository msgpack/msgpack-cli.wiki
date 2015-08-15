# ExtTypeCodeMapping.Remove Method (Byte)
 

Removes the mapping with specified code.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool Remove(
	byte typeCode
)
```

**VB**<br />
``` VB
Public Function Remove ( 
	typeCode As Byte
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As ExtTypeCodeMapping
Dim typeCode As Byte
Dim returnValue As Boolean

returnValue = instance.Remove(typeCode)
```

**C++**<br />
``` C++
public:
bool Remove(
	unsigned char typeCode
)
```

**F#**<br />
``` F#
member Remove : 
        typeCode : byte -> bool 

```


#### Parameters
&nbsp;<dl><dt>typeCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a><br />The type code of the ext type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if *typeCode* was registered and has been removed successfully; `false`, otherwise.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_self">ArgumentOutOfRangeException</a></td><td>*typeCode* is greater than 0x7F.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_ExtTypeCodeMapping">ExtTypeCodeMapping Class</a><br /><a href="Overload_MsgPack_Serialization_ExtTypeCodeMapping_Remove">Remove Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />