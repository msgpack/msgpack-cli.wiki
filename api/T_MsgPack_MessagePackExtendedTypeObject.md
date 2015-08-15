# MessagePackExtendedTypeObject Structure
 

Represents Message Pack extended type object.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public struct MessagePackExtendedTypeObject : IEquatable<MessagePackExtendedTypeObject>
```

**VB**<br />
``` VB
Public Structure MessagePackExtendedTypeObject
	Implements IEquatable(Of MessagePackExtendedTypeObject)
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackExtendedTypeObject
```

**C++**<br />
``` C++
public value class MessagePackExtendedTypeObject : IEquatable<MessagePackExtendedTypeObject>
```

**F#**<br />
``` F#
[<SealedAttribute>]
type MessagePackExtendedTypeObject =  
    struct
        interface IEquatable<MessagePackExtendedTypeObject>
    end
```

The MessagePackExtendedTypeObject type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackExtendedTypeObject__ctor">MessagePackExtendedTypeObject</a></td><td>
Initializes a new instance of the MessagePackExtendedTypeObject struct.</td></tr></table>&nbsp;
<a href="#messagepackextendedtypeobject-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_MessagePackExtendedTypeObject_IsValid">IsValid</a></td><td>
Gets a value indicating whether this instance is valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_MessagePackExtendedTypeObject_TypeCode">TypeCode</a></td><td>
Gets a type code of this object.</td></tr></table>&nbsp;
<a href="#messagepackextendedtypeobject-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackExtendedTypeObject_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">Object</a> is equal to this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_self">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackExtendedTypeObject_Equals">Equals(MessagePackExtendedTypeObject)</a></td><td>
Determines whether the specified MessagePackExtendedTypeObject is equal to this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackExtendedTypeObject_GetBody">GetBody</a></td><td>
Gets a copy of the binary value portion of this object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackExtendedTypeObject_GetHashCode">GetHashCode</a></td><td>
Returns a hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_self">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackExtendedTypeObject_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a> that represents this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_self">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackExtendedTypeObject_Unpack">Unpack</a></td><td>
Creates a new instance of the MessagePackExtendedTypeObject struct.</td></tr></table>&nbsp;
<a href="#messagepackextendedtypeobject-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackExtendedTypeObject_op_Equality">Equality</a></td><td>
Determines whether the specified MessagePackExtendedTypeObjects are equal.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackExtendedTypeObject_op_Inequality">Inequality</a></td><td>
Determines whether the specified MessagePackExtendedTypeObjects are not equal.</td></tr></table>&nbsp;
<a href="#messagepackextendedtypeobject-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack">MsgPack Namespace</a><br />