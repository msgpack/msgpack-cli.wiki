# MessagePackSerializer(*T*).UnpackTo Method 
 

Deserializes collection items with specified <a href="T_MsgPack_Unpacker">Unpacker</a> and stores them to *collection*.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public void UnpackTo(
	Unpacker unpacker,
	T collection
)
```

**VB**<br />
``` VB
Public Sub UnpackTo ( 
	unpacker As Unpacker,
	collection As T
)
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackSerializer
Dim unpacker As Unpacker
Dim collection As T

instance.UnpackTo(unpacker, collection)
```

**C++**<br />
``` C++
public:
void UnpackTo(
	Unpacker^ unpacker, 
	T collection
)
```

**F#**<br />
``` F#
member UnpackTo : 
        unpacker : Unpacker * 
        collection : 'T -> unit 

```


#### Parameters
&nbsp;<dl><dt>unpacker</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br /><a href="T_MsgPack_Unpacker">Unpacker</a> which unpacks values of resulting object tree.</dd><dt>collection</dt><dd>Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">*T*</a><br />Collection that the items to be stored.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*unpacker* is `null`. Or *collection* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to deserialize object due to invalid unpacker state, stream content, or so.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>Failed to deserialize object due to invalid unpacker state, stream content, or so.</td></tr><tr><td><a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException</a></td><td>Failed to deserialize object due to invalid unpacker state, stream content, or so.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_self">NotSupportedException</a></td><td>*T* is not collection.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T) Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />