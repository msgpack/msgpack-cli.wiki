# SerializerRepository Class
 

Repository of known <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>s.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;MsgPack.Serialization.SerializerRepository<br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public sealed class SerializerRepository : IDisposable
```

**VB**<br />
``` VB
Public NotInheritable Class SerializerRepository
	Implements IDisposable
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerRepository
```

**C++**<br />
``` C++
public ref class SerializerRepository sealed : IDisposable
```

**F#**<br />
``` F#
[<SealedAttribute>]
type SerializerRepository =  
    class
        interface IDisposable
    end
```

The SerializerRepository type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializerRepository__ctor">SerializerRepository()</a></td><td>
Initializes a new empty instance of the SerializerRepository class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializerRepository__ctor_1">SerializerRepository(SerializerRepository)</a></td><td>
Initializes a new instance of the SerializerRepository class which has copied serializers.</td></tr></table>&nbsp;
<a href="#serializerrepository-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_MsgPack_Serialization_SerializerRepository_Default">Default</a></td><td> **Obsolete. **
Gets the system default repository bound to default context.</td></tr></table>&nbsp;
<a href="#serializerrepository-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializerRepository_Dispose">Dispose</a></td><td> **Obsolete. **
This method does not perform any operation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializerRepository_Get__1">Get(T)(SerializationContext)</a></td><td>
Gets the registered <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> from this repository without provider parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializerRepository_Get__1_1">Get(T)(SerializationContext, Object)</a></td><td>
Gets the registered <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> from this repository with specified provider parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_SerializerRepository_GetDefault">GetDefault()</a></td><td>
Gets the system default repository bound to default context.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_SerializerRepository_GetDefault_1">GetDefault(PackerCompatibilityOptions)</a></td><td> **Obsolete. **
Gets the system default repository bound to default context.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_SerializerRepository_GetDefault_2">GetDefault(SerializationContext)</a></td><td>
Gets the system default repository bound for specified context.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializerRepository_Register__1">Register(T)</a></td><td>
Registers a <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_SerializerRepository_RegisterOverride__1">RegisterOverride(T)</a></td><td>
Registers a <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> forcibley.</td></tr></table>&nbsp;
<a href="#serializerrepository-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />