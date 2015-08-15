# MessagePackSerializer(*T*).UnpackNil Method 
 

Unpacks the nil value.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected virtual T UnpackNil()
```

**VB**<br />
``` VB
Protected Overridable Function UnpackNil As T
```

**VB Usage**<br />
``` VB Usage
Dim returnValue As T

returnValue = Me.UnpackNil()
```

**C++**<br />
``` C++
protected:
virtual T UnpackNil()
```

**F#**<br />
``` F#
abstract UnpackNil : unit -> 'T 
override UnpackNil : unit -> 'T 
```


#### Return Value
Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">*T*</a><br />A valid value of *T* which represents 'null' state.

## Remarks

This method is invoked from <a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackFrom">UnpackFrom(Unpacker)</a> method when the current <a href="P_MsgPack_Unpacker_LastReadData">LastReadData</a> is <a href="P_MsgPack_MessagePackObject_IsNil">nil</a>.

The implementation of this class returns `null` for nullable types (that is, all reference types and <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_self">Nullable(T)</a>); otherwise, throws <a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a>.

Custom serializers can override this method to provide custom nil representation. For example, built-in <a href="http://msdn2.microsoft.com/en-us/library/934efkk6" target="_self">DBNull</a> serializer overrides this method to return <a href="http://msdn2.microsoft.com/en-us/library/3e77ezy5" target="_self">Value</a> instead of `null`.


## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T) Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />