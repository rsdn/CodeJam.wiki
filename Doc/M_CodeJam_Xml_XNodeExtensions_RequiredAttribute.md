# XNodeExtensions.RequiredAttribute Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns attribute with name *name*, or thows an exception if attribute does not exists.

**Namespace:**&nbsp;<a href="N_CodeJam_Xml">CodeJam.Xml</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static XAttribute RequiredAttribute(
	[NotNullAttribute] this XElement element,
	[NotNullAttribute] XName name
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
Public Shared Function RequiredAttribute ( 
	<NotNullAttribute> element As XElement,
	<NotNullAttribute> name As XName
) As XAttribute
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
static member RequiredAttribute : 
        [<NotNullAttribute>] element : XElement * 
        [<NotNullAttribute>] name : XName -> XAttribute 

```


#### Parameters
&nbsp;<dl><dt>element</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">System.Xml.Linq.XElement</a><br />\[Missing <param name="element"/> documentation for "M:CodeJam.Xml.XNodeExtensions.RequiredAttribute(System.Xml.Linq.XElement,System.Xml.Linq.XName)"\]</dd><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb347810" target="_blank">System.Xml.Linq.XName</a><br />\[Missing <param name="name"/> documentation for "M:CodeJam.Xml.XNodeExtensions.RequiredAttribute(System.Xml.Linq.XElement,System.Xml.Linq.XName)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb300510" target="_blank">XAttribute</a><br />\[Missing <returns> documentation for "M:CodeJam.Xml.XNodeExtensions.RequiredAttribute(System.Xml.Linq.XElement,System.Xml.Linq.XName)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Xml_XNodeExtensions">XNodeExtensions Class</a><br /><a href="N_CodeJam_Xml">CodeJam.Xml Namespace</a><br />