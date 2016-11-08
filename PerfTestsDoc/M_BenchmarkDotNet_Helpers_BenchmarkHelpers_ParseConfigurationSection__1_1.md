# BenchmarkHelpers.ParseConfigurationSection(*TSection*) Method (String, Assembly[])
 

Retuns configuration section from app.config or (if none) from first of the *fallbackAssemblies* that have the section in its config.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static TSection ParseConfigurationSection<TSection>(
	string sectionName,
	params Assembly[] fallbackAssemblies
)
where TSection : ConfigurationSection

```

**VB**<br />
``` VB
Public Shared Function ParseConfigurationSection(Of TSection As ConfigurationSection) ( 
	sectionName As String,
	ParamArray fallbackAssemblies As Assembly()
) As TSection
```

**F#**<br />
``` F#
static member ParseConfigurationSection : 
        sectionName : string * 
        fallbackAssemblies : Assembly[] -> 'TSection  when 'TSection : ConfigurationSection

```


#### Parameters
&nbsp;<dl><dt>sectionName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the section.</dd><dt>fallbackAssemblies</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">System.Reflection.Assembly</a>[]<br />The assemblies to check for the config section if the app.config does not contain the section.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSection</dt><dd>Type of the section.</dd></dl>

#### Return Value
Type: *TSection*<br />Configuration section with the name specified in *sectionName*.

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers Class</a><br /><a href="Overload_BenchmarkDotNet_Helpers_BenchmarkHelpers_ParseConfigurationSection">ParseConfigurationSection Overload</a><br /><a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers Namespace</a><br />