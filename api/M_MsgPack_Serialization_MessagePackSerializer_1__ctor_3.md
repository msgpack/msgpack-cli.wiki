# MessagePackSerializer(*T*) Constructor (SerializationContext, PackerCompatibilityOptions)
 

Initializes a new instance of the <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> class with explicitly specified compatibility option.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected MessagePackSerializer(
	SerializationContext ownerContext,
	PackerCompatibilityOptions packerCompatibilityOptions
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	ownerContext As SerializationContext,
	packerCompatibilityOptions As PackerCompatibilityOptions
)
```

**VB Usage**<br />
``` VB Usage
Dim ownerContext As SerializationContext
Dim packerCompatibilityOptions As PackerCompatibilityOptions

Dim instance As New MessagePackSerializer(ownerContext, 
	packerCompatibilityOptions)
```

**C++**<br />
``` C++
protected:
MessagePackSerializer(
	SerializationContext^ ownerContext, 
	PackerCompatibilityOptions packerCompatibilityOptions
)
```

**F#**<br />
``` F#
new : 
        ownerContext : SerializationContext * 
        packerCompatibilityOptions : PackerCompatibilityOptions -> MessagePackSerializer
```


#### Parameters
&nbsp;<dl><dt>ownerContext</dt><dd>Type: <a href="T_MsgPack_Serialization_SerializationContext">MsgPack.Serialization.SerializationContext</a><br />A <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which owns this serializer.</dd><dt>packerCompatibilityOptions</dt><dd>Type: <a href="T_MsgPack_PackerCompatibilityOptions">MsgPack.PackerCompatibilityOptions</a><br />The <a href="P_MsgPack_Serialization_MessagePackSerializer_1_PackerCompatibilityOptions">PackerCompatibilityOptions</a> for new packer creation.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*ownerContext* is `null`.</td></tr></table>

## Remarks
This method also supports backword compatibility with 0.4.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T) Class</a><br /><a href="Overload_MsgPack_Serialization_MessagePackSerializer_1__ctor">MessagePackSerializer(T) Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />