# MessagePackSerializer.Get(*T*) Method (Object)
 

Gets existing or new <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> instance with default context (<a href="P_MsgPack_Serialization_SerializationContext_Default">Default</a>).

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static MessagePackSerializer<T> Get<T>(
	Object providerParameter
)

```

**VB**<br />
``` VB
Public Shared Function Get(Of T) ( 
	providerParameter As Object
) As MessagePackSerializer(Of T)
```

**VB Usage**<br />
``` VB Usage
Dim providerParameter As Object
Dim returnValue As MessagePackSerializer(Of T)

returnValue = MessagePackSerializer.Get(providerParameter)
```

**C++**<br />
``` C++
public:
generic<typename T>
static MessagePackSerializer<T>^ Get(
	Object^ providerParameter
)
```

**F#**<br />
``` F#
static member Get : 
        providerParameter : Object -> MessagePackSerializer<'T> 

```


#### Parameters
&nbsp;<dl><dt>providerParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />A provider specific parameter. See remarks section for details.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Target type.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer</a>(*T*)<br /><a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>. If there is exiting one, returns it. Else the new instance will be created.

## Remarks
This method simply invokes <a href="M_MsgPack_Serialization_MessagePackSerializer_Get__1_2">Get(T)(SerializationContext, Object)</a> with <a href="P_MsgPack_Serialization_SerializationContext_Default">Default</a> for the `context`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer">MessagePackSerializer Class</a><br /><a href="Overload_MsgPack_Serialization_MessagePackSerializer_Get">Get Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />