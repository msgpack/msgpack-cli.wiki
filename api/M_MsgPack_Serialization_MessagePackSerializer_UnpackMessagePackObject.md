# MessagePackSerializer.UnpackMessagePackObject Method 
 

Directly deserialize specified MessagePack <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> as <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> tree.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static MessagePackObject UnpackMessagePackObject(
	Stream stream
)
```

**VB**<br />
``` VB
Public Shared Function UnpackMessagePackObject ( 
	stream As Stream
) As MessagePackObject
```

**VB Usage**<br />
``` VB Usage
Dim stream As Stream
Dim returnValue As MessagePackObject

returnValue = MessagePackSerializer.UnpackMessagePackObject(stream)
```

**C++**<br />
``` C++
public:
static MessagePackObject UnpackMessagePackObject(
	Stream^ stream
)
```

**F#**<br />
``` F#
static member UnpackMessagePackObject : 
        stream : Stream -> MessagePackObject 

```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">System.IO.Stream</a><br />The stream which contains deserializing data.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_MessagePackObject">MessagePackObject</a><br />A <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> which is root of the deserialized MessagePack object tree.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*stream* is `null`.</td></tr></table>

## Remarks
This method is convinient wrapper for <a href="M_MsgPack_Serialization_MessagePackSerializer_Get__1_1">Get(T)(SerializationContext)</a> for <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>You cannot override this method behavior because this method uses private <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> instead of default context which is able to be accessed via <a href="P_MsgPack_Serialization_SerializationContext_Default">Default</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer">MessagePackSerializer Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />