# IMessagePackSerializer.UnpackFrom Method 
 

Deserialize object with specified <a href="T_MsgPack_Unpacker">Unpacker</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
Object UnpackFrom(
	Unpacker unpacker
)
```

**VB**<br />
``` VB
Function UnpackFrom ( 
	unpacker As Unpacker
) As Object
```

**VB Usage**<br />
``` VB Usage
Dim instance As IMessagePackSerializer
Dim unpacker As Unpacker
Dim returnValue As Object

returnValue = instance.UnpackFrom(unpacker)
```

**C++**<br />
``` C++
Object^ UnpackFrom(
	Unpacker^ unpacker
)
```

**F#**<br />
``` F#
abstract UnpackFrom : 
        unpacker : Unpacker -> Object 

```


#### Parameters
&nbsp;<dl><dt>unpacker</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br /><a href="T_MsgPack_Unpacker">Unpacker</a> which unpacks values of resulting object tree.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">Object</a><br />Deserialized object.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*unpacker* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to deserialize object due to invalid unpacker state, stream content, or so.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>Failed to deserialize object due to invalid unpacker state, stream content, or so.</td></tr><tr><td><a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException</a></td><td>Failed to deserialize object due to invalid unpacker state, stream content, or so.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_self">NotSupportedException</a></td><td>Deserializing type is abstract type.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_IMessagePackSerializer">IMessagePackSerializer Interface</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />