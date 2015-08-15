# MessagePackObject Structure
 

Represents deserialized object of MsgPack.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct MessagePackObject : IEquatable<MessagePackObject>, 
	IPackable
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure MessagePackObject
	Implements IEquatable(Of MessagePackObject), IPackable
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObject
```

**C++**<br />
``` C++
[SerializableAttribute]
public value class MessagePackObject : IEquatable<MessagePackObject>, 
	IPackable
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<SerializableAttribute>]
type MessagePackObject =  
    struct
        interface IEquatable<MessagePackObject>
        interface IPackable
    end
```

The MessagePackObject type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_3">MessagePackObject(Boolean)</a></td><td>
Initializes a new instance of the MessagePackObject type which wraps <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_4">MessagePackObject(Byte)</a></td><td>
Initializes a new instance of the MessagePackObject type which wraps <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_5">MessagePackObject(Byte[])</a></td><td>
Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[] type which wraps <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[] instance with specified manner.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_9">MessagePackObject(Double)</a></td><td>
Initializes a new instance of the MessagePackObject type which wraps <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_self">Double</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_10">MessagePackObject(Int16)</a></td><td>
Initializes a new instance of the MessagePackObject type which wraps <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_self">Int16</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_11">MessagePackObject(Int32)</a></td><td>
Initializes a new instance of the MessagePackObject type which wraps <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_12">MessagePackObject(Int64)</a></td><td>
Initializes a new instance of the MessagePackObject type which wraps <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_13">MessagePackObject(SByte)</a></td><td>
Initializes a new instance of the MessagePackObject type which wraps <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_14">MessagePackObject(Single)</a></td><td>
Initializes a new instance of the MessagePackObject type which wraps <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_self">Single</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_15">MessagePackObject(String)</a></td><td>
Initializes a new instance of the MessagePackObject type which wraps <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_16">MessagePackObject(UInt16)</a></td><td>
Initializes a new instance of the MessagePackObject type which wraps <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_self">UInt16</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_17">MessagePackObject(UInt32)</a></td><td>
Initializes a new instance of the MessagePackObject type which wraps <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_self">UInt32</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_18">MessagePackObject(UInt64)</a></td><td>
Initializes a new instance of the MessagePackObject type which wraps <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_self">UInt64</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor">MessagePackObject(MessagePackExtendedTypeObject)</a></td><td>
Initializes a new instance of the MessagePackObject type which wraps <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_7">MessagePackObject(IList(MessagePackObject))</a></td><td>
Initializes a new instance wraps <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_self">IList(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_1">MessagePackObject(MessagePackObjectDictionary)</a></td><td>
Initializes a new instance wraps <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_6">MessagePackObject(Byte[], Boolean)</a></td><td>
Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[] type which wraps <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[] instance with specified manner.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_8">MessagePackObject(IList(MessagePackObject), Boolean)</a></td><td>
Initializes a new instance wraps <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_self">IList(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject__ctor_2">MessagePackObject(MessagePackObjectDictionary, Boolean)</a></td><td>
Initializes a new instance wraps <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a>.</td></tr></table>&nbsp;
<a href="#messagepackobject-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_MessagePackObject_IsArray">IsArray</a></td><td>
Get the value indicates whether this instance wraps list (array) or not.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_MessagePackObject_IsDictionary">IsDictionary</a></td><td>
Get the value indicates whether this instance wraps dictionary (map) or not.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_MessagePackObject_IsList">IsList</a></td><td>
Get the value indicates whether this instance wraps list (array) or not.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_MessagePackObject_IsMap">IsMap</a></td><td>
Get the value indicates whether this instance wraps dictionary (map) or not.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_MessagePackObject_IsNil">IsNil</a></td><td>
Get whether this instance represents nil.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_MessagePackObject_IsRaw">IsRaw</a></td><td>
Get the value indicates whether this instance wraps raw binary (or string) or not.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_MessagePackObject_UnderlyingType">UnderlyingType</a></td><td>
Get underlying type of this instance.</td></tr></table>&nbsp;
<a href="#messagepackobject-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsBinary">AsBinary</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[] instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsBoolean">AsBoolean</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsByte">AsByte</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsCharArray">AsCharArray</a></td><td>
Get underlying value as UTF-16 charcter array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsDictionary">AsDictionary</a></td><td>
Get underlying value as <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsDouble">AsDouble</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_self">Double</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsEnumerable">AsEnumerable</a></td><td>
Get underlying value as <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_self">IEnumerable(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsInt16">AsInt16</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_self">Int16</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsInt32">AsInt32</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsInt64">AsInt64</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsList">AsList</a></td><td>
Get underlying value as <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_self">IList(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsMessagePackExtendedTypeObject">AsMessagePackExtendedTypeObject</a></td><td>
Convert this instance to <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsSByte">AsSByte</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsSingle">AsSingle</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_self">Single</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsString">AsString()</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsString_1">AsString(Encoding)</a></td><td>
Gets the underlying value as string encoded with specified <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsStringUtf16">AsStringUtf16</a></td><td>
Get underlying value as UTF-16 string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsStringUtf8">AsStringUtf8</a></td><td>
Get underlying value as UTF8 string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsUInt16">AsUInt16</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_self">UInt16</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsUInt32">AsUInt32</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_self">UInt32</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_AsUInt64">AsUInt64</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_self">UInt64</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_Equals_1">Equals(Object)</a></td><td>
Compare two instances are equal.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_self">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_Equals">Equals(MessagePackObject)</a></td><td>
Compare two instances are equal.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_FromObject">FromObject</a></td><td>
Wraps specified object as MessagePackObject recursively.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_GetHashCode">GetHashCode</a></td><td>
Get hash code of this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_self">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_IsTypeOf">IsTypeOf(Type)</a></td><td>
Determine whether the underlying value of this instance is specified type or not.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_IsTypeOf__1">IsTypeOf(T)()</a></td><td>
Determine whether the underlying value of this instance is specified type or not.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_PackToMessage">PackToMessage</a></td><td>
Pack this instance itself using specified <a href="T_MsgPack_Packer">Packer</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_ToObject">ToObject</a></td><td>
Get boxed underlying value for this object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObject_ToString">ToString</a></td><td>
Returns a string that represents the current object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_self">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#messagepackobject-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Equality">Equality</a></td><td>
Compare two instances are equal.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Explicit">Explicit(MessagePackObject to Boolean)</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a> instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Explicit_1">Explicit(MessagePackObject to Byte)</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Explicit_2">Explicit(MessagePackObject to SByte)</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a> instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Explicit_3">Explicit(MessagePackObject to Int16)</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_self">Int16</a> instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Explicit_4">Explicit(MessagePackObject to UInt16)</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_self">UInt16</a> instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Explicit_5">Explicit(MessagePackObject to Int32)</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a> instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Explicit_6">Explicit(MessagePackObject to UInt32)</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_self">UInt32</a> instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Explicit_7">Explicit(MessagePackObject to Int64)</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a> instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Explicit_8">Explicit(MessagePackObject to UInt64)</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_self">UInt64</a> instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Explicit_9">Explicit(MessagePackObject to Single)</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_self">Single</a> instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Explicit_10">Explicit(MessagePackObject to Double)</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_self">Double</a> instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Explicit_11">Explicit(MessagePackObject to String)</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a> instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Explicit_12">Explicit(MessagePackObject to Byte[])</a></td><td>
Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[] instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Explicit_13">Explicit(MessagePackObject to MessagePackExtendedTypeObject)</a></td><td>
Convert this instance to <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a> instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Implicit_2">Implicit(Boolean to MessagePackObject)</a></td><td>
Convert <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a>instance to MessagePackObject instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Implicit_3">Implicit(Byte to MessagePackObject)</a></td><td>
Convert <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>instance to MessagePackObject instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Implicit_4">Implicit(Byte[] to MessagePackObject)</a></td><td>
Convert <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[]instance to MessagePackObject instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Implicit_5">Implicit(Double to MessagePackObject)</a></td><td>
Convert <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_self">Double</a>instance to MessagePackObject instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Implicit_6">Implicit(Int16 to MessagePackObject)</a></td><td>
Convert <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_self">Int16</a>instance to MessagePackObject instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Implicit_7">Implicit(Int32 to MessagePackObject)</a></td><td>
Convert <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a>instance to MessagePackObject instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Implicit_8">Implicit(Int64 to MessagePackObject)</a></td><td>
Convert <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a>instance to MessagePackObject instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Implicit_9">Implicit(SByte to MessagePackObject)</a></td><td>
Convert <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a>instance to MessagePackObject instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Implicit_10">Implicit(Single to MessagePackObject)</a></td><td>
Convert <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_self">Single</a>instance to MessagePackObject instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Implicit_11">Implicit(String to MessagePackObject)</a></td><td>
Convert <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a>instance to MessagePackObject instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Implicit_12">Implicit(UInt16 to MessagePackObject)</a></td><td>
Convert <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_self">UInt16</a>instance to MessagePackObject instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Implicit_13">Implicit(UInt32 to MessagePackObject)</a></td><td>
Convert <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_self">UInt32</a>instance to MessagePackObject instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Implicit_14">Implicit(UInt64 to MessagePackObject)</a></td><td>
Convert <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_self">UInt64</a>instance to MessagePackObject instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Implicit">Implicit(MessagePackExtendedTypeObject to MessagePackObject)</a></td><td>
Convert <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a>instance to MessagePackObject instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Implicit_1">Implicit(MessagePackObject[] to MessagePackObject)</a></td><td>
Convert MessagePackObject[] instance to MessagePackObject instance.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_MessagePackObject_op_Inequality">Inequality</a></td><td>
Compare two instances are not equal.</td></tr></table>&nbsp;
<a href="#messagepackobject-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MsgPack_MessagePackObject_Nil">Nil</a></td><td>
Instance represents nil. This is equal to default value.</td></tr></table>&nbsp;
<a href="#messagepackobject-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack">MsgPack Namespace</a><br />