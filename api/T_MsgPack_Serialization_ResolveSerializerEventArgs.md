# ResolveSerializerEventArgs Class
 

Represents event information for <a href="E_MsgPack_Serialization_SerializationContext_ResolveSerializer">ResolveSerializer</a> event.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_self">System.EventArgs</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MsgPack.Serialization.ResolveSerializerEventArgs<br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public sealed class ResolveSerializerEventArgs : EventArgs
```

**VB**<br />
``` VB
Public NotInheritable Class ResolveSerializerEventArgs
	Inherits EventArgs
```

**VB Usage**<br />
``` VB Usage
Dim instance As ResolveSerializerEventArgs
```

**C++**<br />
``` C++
public ref class ResolveSerializerEventArgs sealed : public EventArgs
```

**F#**<br />
``` F#
[<SealedAttribute>]
type ResolveSerializerEventArgs =  
    class
        inherit EventArgs
    end
```

The ResolveSerializerEventArgs type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_ResolveSerializerEventArgs_Context">Context</a></td><td>
Gets the <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which raises this event.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_ResolveSerializerEventArgs_PolymorphismSchema">PolymorphismSchema</a></td><td>
Gets the <a href="P_MsgPack_Serialization_ResolveSerializerEventArgs_PolymorphismSchema">PolymorphismSchema</a> which represents polymorphism information for the current member.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Serialization_ResolveSerializerEventArgs_TargetType">TargetType</a></td><td>
Gets the target type which is getting serializer.</td></tr></table>&nbsp;
<a href="#resolveserializereventargs-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_ResolveSerializerEventArgs_SetSerializer__1">SetSerializer(T)</a></td><td>
Sets the serializer instance which can handle <a href="P_MsgPack_Serialization_ResolveSerializerEventArgs_TargetType">TargetType</a> type instance correctly.</td></tr></table>&nbsp;
<a href="#resolveserializereventargs-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br /><a href="E_MsgPack_Serialization_SerializationContext_ResolveSerializer">SerializationContext.ResolveSerializer</a><br />