# SerializerRepository.Get(*T*) Method (SerializationContext, Object)
 

Gets the registered <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> from this repository with specified provider parameter.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackSerializer<T> Get<T>(
	SerializationContext context,
	Object providerParameter
)

```

**VB**<br />
``` VB
Public Function Get(Of T) ( 
	context As SerializationContext,
	providerParameter As Object
) As MessagePackSerializer(Of T)
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerRepository
Dim context As SerializationContext
Dim providerParameter As Object
Dim returnValue As MessagePackSerializer(Of T)

returnValue = instance.Get(context, providerParameter)
```

**C++**<br />
``` C++
public:
generic<typename T>
MessagePackSerializer<T>^ Get(
	SerializationContext^ context, 
	Object^ providerParameter
)
```

**F#**<br />
``` F#
member Get : 
        context : SerializationContext * 
        providerParameter : Object -> MessagePackSerializer<'T> 

```


#### Parameters
&nbsp;<dl><dt>context</dt><dd>Type: <a href="T_MsgPack_Serialization_SerializationContext">MsgPack.Serialization.SerializationContext</a><br />A serialization context.</dd><dt>providerParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />A provider specific parameter. See remarks section of <a href="M_MsgPack_Serialization_SerializationContext_GetSerializer__1_1">GetSerializer(T)(Object)</a> for details.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of the object to be marshaled/unmarshaled.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer</a>(*T*)<br /><a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>. If no appropriate mashalers has benn registered, then `null`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerRepository">SerializerRepository Class</a><br /><a href="Overload_MsgPack_Serialization_SerializerRepository_Get">Get Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />