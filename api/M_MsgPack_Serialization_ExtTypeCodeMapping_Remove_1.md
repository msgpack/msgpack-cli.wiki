# ExtTypeCodeMapping.Remove Method (String)
 

Removes the mapping with specified name.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool Remove(
	string name
)
```

**VB**<br />
``` VB
Public Function Remove ( 
	name As String
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As ExtTypeCodeMapping
Dim name As String
Dim returnValue As Boolean

returnValue = instance.Remove(name)
```

**C++**<br />
``` C++
public:
bool Remove(
	String^ name
)
```

**F#**<br />
``` F#
member Remove : 
        name : string -> bool 

```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />The name of the ext type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if *name* was registered and has been removed successfully; `false`, otherwise.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*name* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>*name* is empty.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_ExtTypeCodeMapping">ExtTypeCodeMapping Class</a><br /><a href="Overload_MsgPack_Serialization_ExtTypeCodeMapping_Remove">Remove Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />