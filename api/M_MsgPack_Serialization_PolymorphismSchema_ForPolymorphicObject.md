# PolymorphismSchema.ForPolymorphicObject Method (Type)
 

Creates a new instance of the <a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema</a> class for non-collection object which uses type embedding based polymorphism.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public static PolymorphismSchema ForPolymorphicObject(
	Type targetType
)
```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public Shared Function ForPolymorphicObject ( 
	targetType As Type
) As PolymorphismSchema
```

**VB Usage**<br />
``` VB Usage
Dim targetType As Type
Dim returnValue As PolymorphismSchema

returnValue = PolymorphismSchema.ForPolymorphicObject(targetType)
```

**C++**<br />
``` C++
public:
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
static PolymorphismSchema^ ForPolymorphicObject(
	Type^ targetType
)
```

**F#**<br />
``` F#
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
static member ForPolymorphicObject : 
        targetType : Type -> PolymorphismSchema 

```


#### Parameters
&nbsp;<dl><dt>targetType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />The type of the serialization target.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema</a><br />A new instance of the <a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema</a> class for non-collection object which uses type embedding based polymorphism.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*targetType* is `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema Class</a><br /><a href="Overload_MsgPack_Serialization_PolymorphismSchema_ForPolymorphicObject">ForPolymorphicObject Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />