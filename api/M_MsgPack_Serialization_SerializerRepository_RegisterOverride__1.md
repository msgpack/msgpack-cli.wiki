# SerializerRepository.RegisterOverride(*T*) Method 
 

Registers a <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> forcibley.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public void RegisterOverride<T>(
	MessagePackSerializer<T> serializer
)

```

**VB**<br />
``` VB
Public Sub RegisterOverride(Of T) ( 
	serializer As MessagePackSerializer(Of T)
)
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerRepository
Dim serializer As MessagePackSerializer(Of T)

instance.RegisterOverride(serializer)
```

**C++**<br />
``` C++
public:
generic<typename T>
void RegisterOverride(
	MessagePackSerializer<T>^ serializer
)
```

**F#**<br />
``` F#
member RegisterOverride : 
        serializer : MessagePackSerializer<'T> -> unit 

```


#### Parameters
&nbsp;<dl><dt>serializer</dt><dd>Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MsgPack.Serialization.MessagePackSerializer</a>(*T*)<br /><a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> instance.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of serialization target.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*serializer* is `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerRepository">SerializerRepository Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />