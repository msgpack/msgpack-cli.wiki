# SerializerRepository.Register(*T*) Method 
 

Registers a <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool Register<T>(
	MessagePackSerializer<T> serializer
)

```

**VB**<br />
``` VB
Public Function Register(Of T) ( 
	serializer As MessagePackSerializer(Of T)
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerRepository
Dim serializer As MessagePackSerializer(Of T)
Dim returnValue As Boolean

returnValue = instance.Register(serializer)
```

**C++**<br />
``` C++
public:
generic<typename T>
bool Register(
	MessagePackSerializer<T>^ serializer
)
```

**F#**<br />
``` F#
member Register : 
        serializer : MessagePackSerializer<'T> -> bool 

```


#### Parameters
&nbsp;<dl><dt>serializer</dt><dd>Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MsgPack.Serialization.MessagePackSerializer</a>(*T*)<br /><a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> instance.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of serialization target.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if success to register; otherwise, `false`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*serializer* is `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerRepository">SerializerRepository Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />