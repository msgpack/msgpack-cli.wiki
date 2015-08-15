# UnpackHelpers.ConvertWithEnsuringNotNull(*T*) Method 
 

**Note: This API is now obsolete.**

Ensures the boxed type is not null thus it cannot be unboxing.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
[ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")]
public static T ConvertWithEnsuringNotNull<T>(
	Object boxed,
	string name,
	Type targetType
)

```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>
Public Shared Function ConvertWithEnsuringNotNull(Of T) ( 
	boxed As Object,
	name As String,
	targetType As Type
) As T
```

**VB Usage**<br />
``` VB Usage
Dim boxed As Object
Dim name As String
Dim targetType As Type
Dim returnValue As T

returnValue = UnpackHelpers.ConvertWithEnsuringNotNull(boxed, 
	name, targetType)
```

**C++**<br />
``` C++
public:
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
[ObsoleteAttribute(L"This API is not used at generated serializers in current release, so this API will be removed future.")]
generic<typename T>
static T ConvertWithEnsuringNotNull(
	Object^ boxed, 
	String^ name, 
	Type^ targetType
)
```

**F#**<br />
``` F#
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
[<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>]
static member ConvertWithEnsuringNotNull : 
        boxed : Object * 
        name : string * 
        targetType : Type -> 'T 

```


#### Parameters
&nbsp;<dl><dt>boxed</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />The boxed deserializing value.</dd><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />The name of the member.</dd><dt>targetType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />The type of the target.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the member.</dd></dl>

#### Return Value
Type: *T*<br />The unboxed value.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_UnpackHelpers">UnpackHelpers Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />