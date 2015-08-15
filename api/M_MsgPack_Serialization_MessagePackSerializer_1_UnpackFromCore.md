# MessagePackSerializer(*T*).UnpackFromCore Method 
 

Deserializes object with specified <a href="T_MsgPack_Unpacker">Unpacker</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected abstract T UnpackFromCore(
	Unpacker unpacker
)
```

**VB**<br />
``` VB
Protected MustOverride Function UnpackFromCore ( 
	unpacker As Unpacker
) As T
```

**VB Usage**<br />
``` VB Usage
Dim unpacker As Unpacker
Dim returnValue As T

returnValue = Me.UnpackFromCore(unpacker)
```

**C++**<br />
``` C++
protected:
virtual T UnpackFromCore(
	Unpacker^ unpacker
) abstract
```

**F#**<br />
``` F#
abstract UnpackFromCore : 
        unpacker : Unpacker -> 'T 

```


#### Parameters
&nbsp;<dl><dt>unpacker</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br /><a href="T_MsgPack_Unpacker">Unpacker</a> which unpacks values of resulting object tree. This value will not be `null`.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">*T*</a><br />Deserialized object.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to deserialize object due to invalid unpacker state, stream content, or so.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>Failed to deserialize object due to invalid unpacker state, stream content, or so.</td></tr><tr><td><a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException</a></td><td>Failed to deserialize object due to invalid unpacker state, stream content, or so.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_self">NotSupportedException</a></td><td>*T* is abstract type.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T) Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />