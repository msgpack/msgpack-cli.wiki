# IMessagePackSerializer.PackTo Method 
 

Serialize specified object with specified <a href="T_MsgPack_Packer">Packer</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
void PackTo(
	Packer packer,
	Object objectTree
)
```

**VB**<br />
``` VB
Sub PackTo ( 
	packer As Packer,
	objectTree As Object
)
```

**VB Usage**<br />
``` VB Usage
Dim instance As IMessagePackSerializer
Dim packer As Packer
Dim objectTree As Object

instance.PackTo(packer, objectTree)
```

**C++**<br />
``` C++
void PackTo(
	Packer^ packer, 
	Object^ objectTree
)
```

**F#**<br />
``` F#
abstract PackTo : 
        packer : Packer * 
        objectTree : Object -> unit 

```


#### Parameters
&nbsp;<dl><dt>packer</dt><dd>Type: <a href="T_MsgPack_Packer">MsgPack.Packer</a><br /><a href="T_MsgPack_Packer">Packer</a> which packs values in *objectTree*.</dd><dt>objectTree</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />Object to be serialized.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*packer* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>*objectTree* is not compatible for this serializer.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>The type of *objectTree* is not serializable etc.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_IMessagePackSerializer">IMessagePackSerializer Interface</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />