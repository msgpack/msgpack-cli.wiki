# PolymorphismSchema.ForPolymorphicDictionary Method (Type, IDictionary(String, Type), PolymorphismSchema, PolymorphismSchema)
 

Creates a new instance of the <a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema</a> class for dictionary object which uses ext-type code mapping based polymorphism.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public static PolymorphismSchema ForPolymorphicDictionary(
	Type targetType,
	IDictionary<string, Type> codeTypeMapping,
	PolymorphismSchema keySchema,
	PolymorphismSchema valueSchema
)
```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public Shared Function ForPolymorphicDictionary ( 
	targetType As Type,
	codeTypeMapping As IDictionary(Of String, Type),
	keySchema As PolymorphismSchema,
	valueSchema As PolymorphismSchema
) As PolymorphismSchema
```

**VB Usage**<br />
``` VB Usage
Dim targetType As Type
Dim codeTypeMapping As IDictionary(Of String, Type)
Dim keySchema As PolymorphismSchema
Dim valueSchema As PolymorphismSchema
Dim returnValue As PolymorphismSchema

returnValue = PolymorphismSchema.ForPolymorphicDictionary(targetType, 
	codeTypeMapping, keySchema, valueSchema)
```

**C++**<br />
``` C++
public:
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
static PolymorphismSchema^ ForPolymorphicDictionary(
	Type^ targetType, 
	IDictionary<String^, Type^>^ codeTypeMapping, 
	PolymorphismSchema^ keySchema, 
	PolymorphismSchema^ valueSchema
)
```

**F#**<br />
``` F#
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
static member ForPolymorphicDictionary : 
        targetType : Type * 
        codeTypeMapping : IDictionary<string, Type> * 
        keySchema : PolymorphismSchema * 
        valueSchema : PolymorphismSchema -> PolymorphismSchema 

```


#### Parameters
&nbsp;<dl><dt>targetType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />The type of the serialization target.</dd><dt>codeTypeMapping</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_self">System.Collections.Generic.IDictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a>)<br />The code type mapping which maps between ext-type codes and .NET <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a>s.</dd><dt>keySchema</dt><dd>Type: <a href="T_MsgPack_Serialization_PolymorphismSchema">MsgPack.Serialization.PolymorphismSchema</a><br />The schema for dictionary keys of the serialization target dictionary.</dd><dt>valueSchema</dt><dd>Type: <a href="T_MsgPack_Serialization_PolymorphismSchema">MsgPack.Serialization.PolymorphismSchema</a><br />The schema for dictionary values of the serialization target dictionary.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema</a><br />A new instance of the <a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema</a> class for dictionary object which uses ext-type code mapping based polymorphism.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*targetType* is `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema Class</a><br /><a href="Overload_MsgPack_Serialization_PolymorphismSchema_ForPolymorphicDictionary">ForPolymorphicDictionary Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />