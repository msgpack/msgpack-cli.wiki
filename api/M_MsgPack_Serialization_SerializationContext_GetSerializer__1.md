# SerializationContext.GetSerializer(*T*) Method 
 

Gets the <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> with this instance without provider parameter.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackSerializer<T> GetSerializer<T>()

```

**VB**<br />
``` VB
Public Function GetSerializer(Of T) As MessagePackSerializer(Of T)
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializationContext
Dim returnValue As MessagePackSerializer(Of T)

returnValue = instance.GetSerializer()
```

**C++**<br />
``` C++
public:
generic<typename T>
MessagePackSerializer<T>^ GetSerializer()
```

**F#**<br />
``` F#
member GetSerializer : unit -> MessagePackSerializer<'T> 

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of serialization/deserialization target.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer</a>(*T*)<br /><a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>. If there is exiting one, returns it. Else the new instance will be created.

## Remarks
This method automatically register new instance via <a href="M_MsgPack_Serialization_SerializerRepository_Register__1">Register(T)(MessagePackSerializer(T))</a>.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationContext">SerializationContext Class</a><br /><a href="Overload_MsgPack_Serialization_SerializationContext_GetSerializer">GetSerializer Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />