# MessagePackSerializer.Get(*T*) Method 
 

Gets existing or new <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> instance with default context (<a href="P_MsgPack_Serialization_SerializationContext_Default">Default</a>).

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static MessagePackSerializer<T> Get<T>()

```

**VB**<br />
``` VB
Public Shared Function Get(Of T) As MessagePackSerializer(Of T)
```

**VB Usage**<br />
``` VB Usage
Dim returnValue As MessagePackSerializer(Of T)

returnValue = MessagePackSerializer.Get()
```

**C++**<br />
``` C++
public:
generic<typename T>
static MessagePackSerializer<T>^ Get()
```

**F#**<br />
``` F#
static member Get : unit -> MessagePackSerializer<'T> 

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Target type.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer</a>(*T*)<br /><a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>. If there is exiting one, returns it. Else the new instance will be created.

## Remarks
This method simply invokes <a href="M_MsgPack_Serialization_MessagePackSerializer_Get__1_1">Get(T)(SerializationContext)</a> with <a href="P_MsgPack_Serialization_SerializationContext_Default">Default</a> for the `context`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer">MessagePackSerializer Class</a><br /><a href="Overload_MsgPack_Serialization_MessagePackSerializer_Get">Get Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />