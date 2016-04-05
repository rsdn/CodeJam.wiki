# ReflectionExtensions.GetDelegateParams Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns delegate parameter infos.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static ParameterInfo[] GetDelegateParams(
	Type delegateType
)
```

**VB**<br />
``` VB
Public Shared Function GetDelegateParams ( 
	delegateType As Type
) As ParameterInfo()
```

**F#**<br />
``` F#
static member GetDelegateParams : 
        delegateType : Type -> ParameterInfo[] 

```


#### Parameters
&nbsp;<dl><dt>delegateType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type of delegate</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/t2czes9w" target="_blank">ParameterInfo</a>[]<br />Array of <a href="http://msdn2.microsoft.com/en-us/library/t2czes9w" target="_blank">ParameterInfo</a>.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_ReflectionExtensions">ReflectionExtensions Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />