# PolymorphismSchema.ForPolymorphicObject Method (Type, IDictionary(String, Type))
 

Creates a new instance of the <a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema</a> class for non-collection object which uses ext-type code mapping based polymorphism.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public static PolymorphismSchema ForPolymorphicObject(
	Type targetType,
	IDictionary<string, Type> codeTypeMapping
)
```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public Shared Function ForPolymorphicObject ( 
	targetType As Type,
	codeTypeMapping As IDictionary(Of String, Type)
) As PolymorphismSchema
```

**VB Usage**<br />
``` VB Usage
Dim targetType As Type
Dim codeTypeMapping As IDictionary(Of String, Type)
Dim returnValue As PolymorphismSchema

returnValue = PolymorphismSchema.ForPolymorphicObject(targetType, 
	codeTypeMapping)
```

**C++**<br />
``` C++
public:
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
static PolymorphismSchema^ ForPolymorphicObject(
	Type^ targetType, 
	IDictionary<String^, Type^>^ codeTypeMapping
)
```

**F#**<br />
``` F#
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
static member ForPolymorphicObject : 
        targetType : Type * 
        codeTypeMapping : IDictionary<string, Type> -> PolymorphismSchema 

```


#### Parameters
&nbsp;<dl><dt>targetType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />The type of the serialization target.</dd><dt>codeTypeMapping</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_self">System.Collections.Generic.IDictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a>)<br />The code-type mapping which maps between ext-type codes and .NET <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a>s.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema</a><br />A new instance of the <a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema</a> class for non-collection object which uses ext-type code mapping based polymorphism.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*targetType* is `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema Class</a><br /><a href="Overload_MsgPack_Serialization_PolymorphismSchema_ForPolymorphicObject">ForPolymorphicObject Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />