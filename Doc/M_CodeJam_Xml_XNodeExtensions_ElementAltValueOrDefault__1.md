# XNodeExtensions.ElementAltValueOrDefault(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns value of optional element.

**Namespace:**&nbsp;<a href="N_CodeJam_Xml">CodeJam.Xml</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static T ElementAltValueOrDefault<T>(
	this XElement parent,
	Func<XElement, T> valueSelector,
	T defaultValue,
	params XName[] names
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ElementAltValueOrDefault(Of T) ( 
	parent As XElement,
	valueSelector As Func(Of XElement, T),
	defaultValue As T,
	ParamArray names As XName()
) As T
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ElementAltValueOrDefault : 
        parent : XElement * 
        valueSelector : Func<XElement, 'T> * 
        defaultValue : 'T * 
        names : XName[] -> 'T 

```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">System.Xml.Linq.XElement</a><br />Parent element.</dd><dt>valueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>, *T*)<br />Function to select element value</dd><dt>defaultValue</dt><dd>Type: *T*<br />Default value.</dd><dt>names</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb347810" target="_blank">System.Xml.Linq.XName</a>[]<br />Array of possible element names.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of value</dd></dl>

#### Return Value
Type: *T*<br />Selected element value or *defaultValue* if element does not exist.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*parent* or *valueSelector* or *names* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Xml_XNodeExtensions">XNodeExtensions Class</a><br /><a href="N_CodeJam_Xml">CodeJam.Xml Namespace</a><br />