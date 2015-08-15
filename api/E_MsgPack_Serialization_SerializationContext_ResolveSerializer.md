# SerializationContext.ResolveSerializer Event
 

Occurs when the context have not find appropriate registered nor built-in serializer for specified type.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public event EventHandler<ResolveSerializerEventArgs> ResolveSerializer
```

**VB**<br />
``` VB
Public Event ResolveSerializer As EventHandler(Of ResolveSerializerEventArgs)
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializationContext
Dim handler As EventHandler(Of ResolveSerializerEventArgs)

AddHandler instance.ResolveSerializer, handler

```

**C++**<br />
``` C++
public:
 event EventHandler<ResolveSerializerEventArgs^>^ ResolveSerializer {
	void add (EventHandler<ResolveSerializerEventArgs^>^ value);
	void remove (EventHandler<ResolveSerializerEventArgs^>^ value);
}
```

**F#**<br />
``` F#
member ResolveSerializer : IEvent<EventHandler<ResolveSerializerEventArgs>,
    ResolveSerializerEventArgs>

```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_self">System.EventHandler</a>(<a href="T_MsgPack_Serialization_ResolveSerializerEventArgs">ResolveSerializerEventArgs</a>)

## Remarks
This event will be occured when the context could not found known serializer from:
&nbsp;<ul><li>Known built-in serializers for arrays, nullables, and collections, etc.</li><li>Known default serializers for some known various FCL value types and some reference types.</li><li>Previously registered or generated serializer.</li></ul>&nbsp;
You can instantiate your custom serializer using various <a href="T_MsgPack_Serialization_ResolveSerializerEventArgs">ResolveSerializerEventArgs</a> properties, and then call <a href="M_MsgPack_Serialization_ResolveSerializerEventArgs_SetSerializer__1">SetSerializer(T)(MessagePackSerializer(T))</a> to provide toward the context.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>You can use <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> to get dependent serializers as you like, but you should never explicitly register new serializer(s) explicitly via the context from the event handler and its dependents. Instead, you specify the instanciated serializer with <a href="M_MsgPack_Serialization_ResolveSerializerEventArgs_SetSerializer__1">SetSerializer(T)(MessagePackSerializer(T))</a> once at a time. Dependent serializer(s) should be registered via next (nested) raise of this event.</td></tr></table>&nbsp;
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>The context implicitly holds 'lock' for the target type for the requested serializer in the current thread. So you should not use any synchronization primitives in the event handler and its dependents, or you may face complex dead lock. That is, the event handler should be as simple as possible like just instanciate the serializer and set it to the event argument.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationContext">SerializationContext Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />