# MessagePackSerializer(*T*).Pack Method 
 

Serializes specified object to the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public void Pack(
	Stream stream,
	T objectTree
)
```

**VB**<br />
``` VB
Public Sub Pack ( 
	stream As Stream,
	objectTree As T
)
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackSerializer
Dim stream As Stream
Dim objectTree As T

instance.Pack(stream, objectTree)
```

**C++**<br />
``` C++
public:
void Pack(
	Stream^ stream, 
	T objectTree
)
```

**F#**<br />
``` F#
member Pack : 
        stream : Stream * 
        objectTree : 'T -> unit 

```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">System.IO.Stream</a><br />Destination <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.</dd><dt>objectTree</dt><dd>Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">*T*</a><br />Object to be serialized.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*stream* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>*T* is not serializable etc.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T) Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />