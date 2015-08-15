# PolymorphismSchema.ForPolymorphicCollection Method (Type, PolymorphismSchema)
 

Creates a new instance of the <a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema</a> class for collection object which uses type embedding based polymorphism.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public static PolymorphismSchema ForPolymorphicCollection(
	Type targetType,
	PolymorphismSchema itemSchema
)
```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public Shared Function ForPolymorphicCollection ( 
	targetType As Type,
	itemSchema As PolymorphismSchema
) As PolymorphismSchema
```

**VB Usage**<br />
``` VB Usage
Dim targetType As Type
Dim itemSchema As PolymorphismSchema
Dim returnValue As PolymorphismSchema

returnValue = PolymorphismSchema.ForPolymorphicCollection(targetType, 
	itemSchema)
```

**C++**<br />
``` C++
public:
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
static PolymorphismSchema^ ForPolymorphicCollection(
	Type^ targetType, 
	PolymorphismSchema^ itemSchema
)
```

**F#**<br />
``` F#
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
static member ForPolymorphicCollection : 
        targetType : Type * 
        itemSchema : PolymorphismSchema -> PolymorphismSchema 

```


#### Parameters
&nbsp;<dl><dt>targetType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />The type of the serialization target.</dd><dt>itemSchema</dt><dd>Type: <a href="T_MsgPack_Serialization_PolymorphismSchema">MsgPack.Serialization.PolymorphismSchema</a><br />The schema for collection items of the serialization target collection.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema</a><br />A new instance of the <a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema</a> class for collection object which uses type embedding based polymorphism.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*targetType* is `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema Class</a><br /><a href="Overload_MsgPack_Serialization_PolymorphismSchema_ForPolymorphicCollection">ForPolymorphicCollection Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />