# XNodeExtensions.ElementValueOrDefault(*T*) Method (XElement, XName, Func(XElement, *T*), *T*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns value of optional element.

**Namespace:**&nbsp;<a href="N_CodeJam_Xml">CodeJam.Xml</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static T ElementValueOrDefault<T>(
	this XElement parent,
	XName name,
	Func<XElement, T> valueSelector,
	T defaultValue
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ElementValueOrDefault(Of T) ( 
	parent As XElement,
	name As XName,
	valueSelector As Func(Of XElement, T),
	defaultValue As T
) As T
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ElementValueOrDefault : 
        parent : XElement * 
        name : XName * 
        valueSelector : Func<XElement, 'T> * 
        defaultValue : 'T -> 'T 

```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">System.Xml.Linq.XElement</a><br />Parent element.</dd><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb347810" target="_blank">System.Xml.Linq.XName</a><br />Element name.</dd><dt>valueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>, *T*)<br />Function to select element value</dd><dt>defaultValue</dt><dd>Type: *T*<br />Default value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of value</dd></dl>

#### Return Value
Type: *T*<br />Selected element value or *defaultValue* if element does not exist

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*parent* or *valueSelector* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Xml_XNodeExtensions">XNodeExtensions Class</a><br /><a href="Overload_CodeJam_Xml_XNodeExtensions_ElementValueOrDefault">ElementValueOrDefault Overload</a><br /><a href="N_CodeJam_Xml">CodeJam.Xml Namespace</a><br />