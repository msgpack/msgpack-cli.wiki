# MessagePackSerializer(*T*).PackTo Method 
 

Serializes specified object with specified <a href="T_MsgPack_Packer">Packer</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public void PackTo(
	Packer packer,
	T objectTree
)
```

**VB**<br />
``` VB
Public Sub PackTo ( 
	packer As Packer,
	objectTree As T
)
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackSerializer
Dim packer As Packer
Dim objectTree As T

instance.PackTo(packer, objectTree)
```

**C++**<br />
``` C++
public:
void PackTo(
	Packer^ packer, 
	T objectTree
)
```

**F#**<br />
``` F#
member PackTo : 
        packer : Packer * 
        objectTree : 'T -> unit 

```


#### Parameters
&nbsp;<dl><dt>packer</dt><dd>Type: <a href="T_MsgPack_Packer">MsgPack.Packer</a><br /><a href="T_MsgPack_Packer">Packer</a> which packs values in *objectTree*.</dd><dt>objectTree</dt><dd>Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">*T*</a><br />Object to be serialized.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*packer* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>*T* is not serializable etc.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T) Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />