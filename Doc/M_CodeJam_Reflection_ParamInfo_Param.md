# ParamInfo.Param Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Initializes a new instance of the <a href="T_CodeJam_Reflection_ParamInfo">ParamInfo</a> class.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static ParamInfo Param(
	string name,
	Object value,
	bool required = true
)
```

**VB**<br />
``` VB
Public Shared Function Param ( 
	name As String,
	value As Object,
	Optional required As Boolean = true
) As ParamInfo
```

**F#**<br />
``` F#
static member Param : 
        name : string * 
        value : Object * 
        ?required : bool 
(* Defaults:
        let _required = defaultArg required true
*)
-> ParamInfo 

```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the parameter.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Value of the parameter.</dd><dt>required (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`True` if parameter required.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Reflection_ParamInfo">ParamInfo</a><br />Instance of <a href="T_CodeJam_Reflection_ParamInfo">ParamInfo</a>.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_ParamInfo">ParamInfo Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />