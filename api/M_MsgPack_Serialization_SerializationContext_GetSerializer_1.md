# SerializationContext.GetSerializer Method (Type, Object)
 

Gets the serializer for the specified <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public IMessagePackSingleObjectSerializer GetSerializer(
	Type targetType,
	Object providerParameter
)
```

**VB**<br />
``` VB
Public Function GetSerializer ( 
	targetType As Type,
	providerParameter As Object
) As IMessagePackSingleObjectSerializer
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializationContext
Dim targetType As Type
Dim providerParameter As Object
Dim returnValue As IMessagePackSingleObjectSerializer

returnValue = instance.GetSerializer(targetType, 
	providerParameter)
```

**C++**<br />
``` C++
public:
IMessagePackSingleObjectSerializer^ GetSerializer(
	Type^ targetType, 
	Object^ providerParameter
)
```

**F#**<br />
``` F#
member GetSerializer : 
        targetType : Type * 
        providerParameter : Object -> IMessagePackSingleObjectSerializer 

```


#### Parameters
&nbsp;<dl><dt>targetType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />Type of the serialization target.</dd><dt>providerParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />A provider specific parameter. See remarks section of <a href="M_MsgPack_Serialization_SerializationContext_GetSerializer__1_1">GetSerializer(T)(Object)</a> for details.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_IMessagePackSingleObjectSerializer">IMessagePackSingleObjectSerializer</a><br /><a href="T_MsgPack_Serialization_IMessagePackSingleObjectSerializer">IMessagePackSingleObjectSerializer</a>. If there is exiting one, returns it. Else the new instance will be created.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*targetType* is `null`.</td></tr></table>

## Remarks
Although <a href="M_MsgPack_Serialization_SerializationContext_GetSerializer__1_1">GetSerializer(T)(Object)</a> is preferred, this method can be used from non-generic type or methods.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationContext">SerializationContext Class</a><br /><a href="Overload_MsgPack_Serialization_SerializationContext_GetSerializer">GetSerializer Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />