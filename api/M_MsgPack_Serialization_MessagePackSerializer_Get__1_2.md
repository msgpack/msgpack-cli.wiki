# MessagePackSerializer.Get(*T*) Method (SerializationContext, Object)
 

Gets existing or new <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> instance with specified <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static MessagePackSerializer<T> Get<T>(
	SerializationContext context,
	Object providerParameter
)

```

**VB**<br />
``` VB
Public Shared Function Get(Of T) ( 
	context As SerializationContext,
	providerParameter As Object
) As MessagePackSerializer(Of T)
```

**VB Usage**<br />
``` VB Usage
Dim context As SerializationContext
Dim providerParameter As Object
Dim returnValue As MessagePackSerializer(Of T)

returnValue = MessagePackSerializer.Get(context, providerParameter)
```

**C++**<br />
``` C++
public:
generic<typename T>
static MessagePackSerializer<T>^ Get(
	SerializationContext^ context, 
	Object^ providerParameter
)
```

**F#**<br />
``` F#
static member Get : 
        context : SerializationContext * 
        providerParameter : Object -> MessagePackSerializer<'T> 

```


#### Parameters
&nbsp;<dl><dt>context</dt><dd>Type: <a href="T_MsgPack_Serialization_SerializationContext">MsgPack.Serialization.SerializationContext</a><br /><a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> to store known/created serializers.</dd><dt>providerParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />A provider specific parameter. See remarks section for details.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Target type.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer</a>(*T*)<br /><a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>. If there is exiting one, returns it. Else the new instance will be created.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*context* is `null`.</td></tr></table>

## Remarks

This method simply invokes <a href="M_MsgPack_Serialization_SerializationContext_GetSerializer__1_1">GetSerializer(T)(Object)</a>, so see the method description for details.

Currently, only following provider parameters are supported.
&nbsp;<table><tr><th>Target type</th><th>Provider parameter</th></tr><tr><td><a href="T_MsgPack_Serialization_EnumMessagePackSerializer_1">EnumMessagePackSerializer(TEnum)</a> or its descendants.</td><td><a href="T_MsgPack_Serialization_EnumSerializationMethod">EnumSerializationMethod</a>. The returning instance corresponds to this value for serialization.</td></tr></table>&nbsp;
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>`null` is valid value for *providerParameter* and it indeicates default behavior of parameter.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer">MessagePackSerializer Class</a><br /><a href="Overload_MsgPack_Serialization_MessagePackSerializer_Get">Get Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />