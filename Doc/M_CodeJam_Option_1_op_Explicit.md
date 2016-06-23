# Option(*T*)&nbsp;Explicit Conversion (Option(*T*) to *T*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Extracts value from *option*

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static explicit operator T (
	Option<T> option
)
```

**VB**<br />
``` VB
Public Shared Narrowing Operator CType ( 
	option As Option(Of T)
) As T
```

**F#**<br />
``` F#

```


#### Parameters
&nbsp;<dl><dt>option</dt><dd>Type: <a href="T_CodeJam_Option_1">CodeJam.Option</a>(<a href="T_CodeJam_Option_1">*T*</a>)<br /></dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Option_1">*T*</a><br />Value of *option*

## See Also


#### Reference
<a href="T_CodeJam_Option_1">Option(T) Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />