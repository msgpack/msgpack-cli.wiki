# MessagePackSerializer.Get Method (Type, Object)
 

Gets existing or new <a href="T_MsgPack_Serialization_IMessagePackSerializer">IMessagePackSerializer</a> instance with default context (<a href="P_MsgPack_Serialization_SerializationContext_Default">Default</a>).

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static IMessagePackSingleObjectSerializer Get(
	Type targetType,
	Object providerParameter
)
```

**VB**<br />
``` VB
Public Shared Function Get ( 
	targetType As Type,
	providerParameter As Object
) As IMessagePackSingleObjectSerializer
```

**VB Usage**<br />
``` VB Usage
Dim targetType As Type
Dim providerParameter As Object
Dim returnValue As IMessagePackSingleObjectSerializer

returnValue = MessagePackSerializer.Get(targetType, 
	providerParameter)
```

**C++**<br />
``` C++
public:
static IMessagePackSingleObjectSerializer^ Get(
	Type^ targetType, 
	Object^ providerParameter
)
```

**F#**<br />
``` F#
static member Get : 
        targetType : Type * 
        providerParameter : Object -> IMessagePackSingleObjectSerializer 

```


#### Parameters
&nbsp;<dl><dt>targetType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />Target type.</dd><dt>providerParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />A provider specific parameter. See remarks section for details.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_IMessagePackSingleObjectSerializer">IMessagePackSingleObjectSerializer</a><br /><a href="T_MsgPack_Serialization_IMessagePackSingleObjectSerializer">IMessagePackSingleObjectSerializer</a>. If there is exiting one, returns it. Else the new instance will be created.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*targetType* is `null`.</td></tr></table>

## Remarks

This method simply invokes <a href="M_MsgPack_Serialization_SerializationContext_GetSerializer_1">GetSerializer(Type, Object)</a>, so see the method description for details.

Although <a href="M_MsgPack_Serialization_MessagePackSerializer_Get__1_3">Get(T)(Object)</a> is preferred, this method can be used from non-generic type or methods.


## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer">MessagePackSerializer Class</a><br /><a href="Overload_MsgPack_Serialization_MessagePackSerializer_Get">Get Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />