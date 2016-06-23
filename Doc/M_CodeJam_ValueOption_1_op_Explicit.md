# ValueOption(*T*)&nbsp;Explicit Conversion (ValueOption(*T*) to *T*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Extracts value from *option*

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static explicit operator T (
	ValueOption<T> option
)
```

**VB**<br />
``` VB
Public Shared Narrowing Operator CType ( 
	option As ValueOption(Of T)
) As T
```

**F#**<br />
``` F#

```


#### Parameters
&nbsp;<dl><dt>option</dt><dd>Type: <a href="T_CodeJam_ValueOption_1">CodeJam.ValueOption</a>(<a href="T_CodeJam_ValueOption_1">*T*</a>)<br /></dd></dl>

#### Return Value
Type: <a href="T_CodeJam_ValueOption_1">*T*</a><br />Value of *option*

## See Also


#### Reference
<a href="T_CodeJam_ValueOption_1">ValueOption(T) Structure</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />