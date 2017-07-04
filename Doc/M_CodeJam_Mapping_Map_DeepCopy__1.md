# Map.DeepCopy(*T*) Method 
 

Performs deep copy.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam.Blocks (in CodeJam.Blocks.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static T DeepCopy<T>(
	this T obj
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function DeepCopy(Of T) ( 
	obj As T
) As T
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member DeepCopy : 
        obj : 'T -> 'T 

```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: *T*<br />An object to copy.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of object.</dd></dl>

#### Return Value
Type: *T*<br />Created object.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_Map">Map Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />