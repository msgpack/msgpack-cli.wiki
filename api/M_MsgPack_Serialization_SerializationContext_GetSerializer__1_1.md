# SerializationContext.GetSerializer(*T*) Method (Object)
 

Gets the <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> with this instance.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackSerializer<T> GetSerializer<T>(
	Object providerParameter
)

```

**VB**<br />
``` VB
Public Function GetSerializer(Of T) ( 
	providerParameter As Object
) As MessagePackSerializer(Of T)
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializationContext
Dim providerParameter As Object
Dim returnValue As MessagePackSerializer(Of T)

returnValue = instance.GetSerializer(providerParameter)
```

**C++**<br />
``` C++
public:
generic<typename T>
MessagePackSerializer<T>^ GetSerializer(
	Object^ providerParameter
)
```

**F#**<br />
``` F#
member GetSerializer : 
        providerParameter : Object -> MessagePackSerializer<'T> 

```


#### Parameters
&nbsp;<dl><dt>providerParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />A provider specific parameter. See remarks section for details.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of serialization/deserialization target.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer</a>(*T*)<br /><a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>. If there is exiting one, returns it. Else the new instance will be created.

## Remarks

This method automatically register new instance via <a href="M_MsgPack_Serialization_SerializerRepository_Register__1">Register(T)(MessagePackSerializer(T))</a>.

Currently, only following provider parameters are supported.
&nbsp;<table><tr><th>Target type</th><th>Provider parameter</th></tr><tr><td><a href="T_MsgPack_Serialization_EnumMessagePackSerializer_1">EnumMessagePackSerializer(TEnum)</a> or its descendants.</td><td><a href="P_MsgPack_Serialization_SerializationContext_EnumSerializationMethod">EnumSerializationMethod</a>. The returning instance corresponds to this value for serialization.</td></tr></table>&nbsp;
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>`null` is valid value for *providerParameter* and it indeicates default behavior of parameter.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationContext">SerializationContext Class</a><br /><a href="Overload_MsgPack_Serialization_SerializationContext_GetSerializer">GetSerializer Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />