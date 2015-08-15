# MessagePackSerializer.Get(*T*) Method (SerializationContext)
 

Gets existing or new <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> instance with specified <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static MessagePackSerializer<T> Get<T>(
	SerializationContext context
)

```

**VB**<br />
``` VB
Public Shared Function Get(Of T) ( 
	context As SerializationContext
) As MessagePackSerializer(Of T)
```

**VB Usage**<br />
``` VB Usage
Dim context As SerializationContext
Dim returnValue As MessagePackSerializer(Of T)

returnValue = MessagePackSerializer.Get(context)
```

**C++**<br />
``` C++
public:
generic<typename T>
static MessagePackSerializer<T>^ Get(
	SerializationContext^ context
)
```

**F#**<br />
``` F#
static member Get : 
        context : SerializationContext -> MessagePackSerializer<'T> 

```


#### Parameters
&nbsp;<dl><dt>context</dt><dd>Type: <a href="T_MsgPack_Serialization_SerializationContext">MsgPack.Serialization.SerializationContext</a><br /><a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> to store known/created serializers.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Target type.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer</a>(*T*)<br /><a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>. If there is exiting one, returns it. Else the new instance will be created.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*context* is `null`.</td></tr></table>

## Remarks
This method simply invokes <a href="M_MsgPack_Serialization_MessagePackSerializer_Get__1_2">Get(T)(SerializationContext, Object)</a> with `null` for the `providerParameter`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer">MessagePackSerializer Class</a><br /><a href="Overload_MsgPack_Serialization_MessagePackSerializer_Get">Get Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />