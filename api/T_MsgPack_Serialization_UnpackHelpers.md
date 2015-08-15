# UnpackHelpers Class<strong>This is intened to MsgPack for CLI internal use. Do not use this type from application directly.</strong> Defines serialization helper APIs.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;MsgPack.Serialization.UnpackHelpers<br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public static class UnpackHelpers
```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public NotInheritable Class UnpackHelpers
```

**VB Usage**<br />
``` VB Usage

```

**C++**<br />
``` C++
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
public ref class UnpackHelpers abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
type UnpackHelpers =  class end
```

The UnpackHelpers type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_ConvertWithEnsuringNotNull__1">ConvertWithEnsuringNotNull(T)</a></td><td> **Obsolete. **
Ensures the boxed type is not null thus it cannot be unboxing.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_GetEqualityComparer__1">GetEqualityComparer(T)</a></td><td>
Gets an <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_self">IEqualityComparer(T)</a> with platform safe fashion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_GetItemsCount">GetItemsCount</a></td><td>
Gets the items count as <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_InvokeUnpackFrom__1">InvokeUnpackFrom(T)</a></td><td> **Obsolete. **
Invokes <a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackFromCore">UnpackFromCore(Unpacker)</a> FAMANDASM method directly.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackArrayTo__1">UnpackArrayTo(T)</a></td><td> **Obsolete. **
Unpacks the array to the specified array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackBinaryValue">UnpackBinaryValue</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadBinary">ReadBinary(Byte[])</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackBooleanValue">UnpackBooleanValue</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableBoolean">ReadNullableBoolean(Nullable(Boolean))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackByteValue">UnpackByteValue</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableByte">ReadNullableByte(Nullable(Byte))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackCollectionTo">UnpackCollectionTo(Unpacker, IEnumerable, Action(Object))</a></td><td> **Obsolete. **
Unpacks the collection with the specified method as colletion of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackCollectionTo__1_1">UnpackCollectionTo(TDiscarded)(Unpacker, IEnumerable, Func(Object, TDiscarded))</a></td><td> **Obsolete. **
Unpacks the collection with the specified method as colletion of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackCollectionTo__1">UnpackCollectionTo(T)(Unpacker, MessagePackSerializer(T), IEnumerable(T), Action(T))</a></td><td> **Obsolete. **
Unpacks the dictionary with the specified method as colletion of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackCollectionTo__2">UnpackCollectionTo(T, TDiscarded)(Unpacker, MessagePackSerializer(T), IEnumerable(T), Func(T, TDiscarded))</a></td><td> **Obsolete. **
Unpacks the dictionary with the specified method as colletion of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackDoubleValue">UnpackDoubleValue</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableDouble">ReadNullableDouble(Nullable(Double))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackInt16Value">UnpackInt16Value</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableInt16">ReadNullableInt16(Nullable(Int16))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackInt32Value">UnpackInt32Value</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableInt32">ReadNullableInt32(Nullable(Int32))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackInt64Value">UnpackInt64Value</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableInt64">ReadNullableInt64(Nullable(Int64))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackMapTo">UnpackMapTo(Unpacker, IDictionary)</a></td><td> **Obsolete. **
Unpacks the dictionary with the specified method as colletion of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackMapTo__2">UnpackMapTo(TKey, TValue)(Unpacker, MessagePackSerializer(TKey), MessagePackSerializer(TValue), IDictionary(TKey, TValue))</a></td><td> **Obsolete. **
Unpacks the dictionary with the specified method as colletion of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackNullableBooleanValue">UnpackNullableBooleanValue</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableBoolean">ReadNullableBoolean(Nullable(Boolean))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackNullableByteValue">UnpackNullableByteValue</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableByte">ReadNullableByte(Nullable(Byte))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackNullableDoubleValue">UnpackNullableDoubleValue</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableDouble">ReadNullableDouble(Nullable(Double))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackNullableInt16Value">UnpackNullableInt16Value</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableInt16">ReadNullableInt16(Nullable(Int16))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackNullableInt32Value">UnpackNullableInt32Value</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableInt32">ReadNullableInt32(Nullable(Int32))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackNullableInt64Value">UnpackNullableInt64Value</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableInt64">ReadNullableInt64(Nullable(Int64))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackNullableSByteValue">UnpackNullableSByteValue</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableSByte">ReadNullableSByte(Nullable(SByte))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackNullableSingleValue">UnpackNullableSingleValue</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableSingle">ReadNullableSingle(Nullable(Single))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackNullableUInt16Value">UnpackNullableUInt16Value</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableUInt16">ReadNullableUInt16(Nullable(UInt16))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackNullableUInt32Value">UnpackNullableUInt32Value</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableUInt32">ReadNullableUInt32(Nullable(UInt32))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackNullableUInt64Value">UnpackNullableUInt64Value</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableUInt64">ReadNullableUInt64(Nullable(UInt64))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackSByteValue">UnpackSByteValue</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableSByte">ReadNullableSByte(Nullable(SByte))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackSingleValue">UnpackSingleValue</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableSingle">ReadNullableSingle(Nullable(Single))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackStringValue">UnpackStringValue</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadString">ReadString(String)</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackUInt16Value">UnpackUInt16Value</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableUInt16">ReadNullableUInt16(Nullable(UInt16))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackUInt32Value">UnpackUInt32Value</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableUInt32">ReadNullableUInt32(Nullable(UInt32))</a> and returns its result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_UnpackHelpers_UnpackUInt64Value">UnpackUInt64Value</a></td><td>
Invokes <a href="M_MsgPack_Unpacker_ReadNullableUInt64">ReadNullableUInt64(Nullable(UInt64))</a> and returns its result.</td></tr></table>&nbsp;
<a href="#unpackhelpers-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />