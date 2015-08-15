# MessagePackSerializer.Get Method (Type)
 

Gets existing or new <a href="T_MsgPack_Serialization_IMessagePackSerializer">IMessagePackSerializer</a> instance with default context (<a href="P_MsgPack_Serialization_SerializationContext_Default">Default</a>).

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static IMessagePackSingleObjectSerializer Get(
	Type targetType
)
```

**VB**<br />
``` VB
Public Shared Function Get ( 
	targetType As Type
) As IMessagePackSingleObjectSerializer
```

**VB Usage**<br />
``` VB Usage
Dim targetType As Type
Dim returnValue As IMessagePackSingleObjectSerializer

returnValue = MessagePackSerializer.Get(targetType)
```

**C++**<br />
``` C++
public:
static IMessagePackSingleObjectSerializer^ Get(
	Type^ targetType
)
```

**F#**<br />
``` F#
static member Get : 
        targetType : Type -> IMessagePackSingleObjectSerializer 

```


#### Parameters
&nbsp;<dl><dt>targetType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />Target type.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_IMessagePackSingleObjectSerializer">IMessagePackSingleObjectSerializer</a><br /><a href="T_MsgPack_Serialization_IMessagePackSingleObjectSerializer">IMessagePackSingleObjectSerializer</a>. If there is exiting one, returns it. Else the new instance will be created.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*targetType* is `null`.</td></tr></table>

## Remarks

This method simply invokes <a href="M_MsgPack_Serialization_SerializationContext_GetSerializer">GetSerializer(Type)</a>, so see the method description for details.

Although <a href="M_MsgPack_Serialization_MessagePackSerializer_Get__1">Get(T)()</a> is preferred, this method can be used from non-generic type or methods.


## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer">MessagePackSerializer Class</a><br /><a href="Overload_MsgPack_Serialization_MessagePackSerializer_Get">Get Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />