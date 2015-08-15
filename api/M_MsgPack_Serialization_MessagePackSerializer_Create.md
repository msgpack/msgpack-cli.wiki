# MessagePackSerializer.Create Method (Type)
 

**Note: This API is now obsolete.**

Creates new <a href="T_MsgPack_Serialization_IMessagePackSerializer">IMessagePackSerializer</a> instance with <a href="P_MsgPack_Serialization_SerializationContext_Default">Default</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use Get(Type) instead.")]
public static IMessagePackSingleObjectSerializer Create(
	Type targetType
)
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use Get(Type) instead.")>
Public Shared Function Create ( 
	targetType As Type
) As IMessagePackSingleObjectSerializer
```

**VB Usage**<br />
``` VB Usage
Dim targetType As Type
Dim returnValue As IMessagePackSingleObjectSerializer

returnValue = MessagePackSerializer.Create(targetType)
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"Use Get(Type) instead.")]
static IMessagePackSingleObjectSerializer^ Create(
	Type^ targetType
)
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Use Get(Type) instead.")>]
static member Create : 
        targetType : Type -> IMessagePackSingleObjectSerializer 

```


#### Parameters
&nbsp;<dl><dt>targetType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />Target type.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_IMessagePackSingleObjectSerializer">IMessagePackSingleObjectSerializer</a><br />New <a href="T_MsgPack_Serialization_IMessagePackSingleObjectSerializer">IMessagePackSingleObjectSerializer</a> instance to serialize/deserialize the object tree which the top is *targetType*.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*targetType* is `null`.</td></tr></table>

## Remarks
To avoid boxing and strongly typed API is prefered, use <a href="M_MsgPack_Serialization_MessagePackSerializer_Create__1">Create(T)()</a> instead when possible.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer">MessagePackSerializer Class</a><br /><a href="Overload_MsgPack_Serialization_MessagePackSerializer_Create">Create Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />