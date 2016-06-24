# CodeJam.Mapping Namespace
 

The CodeJam.Mapping namespace contains type converters and object mappers.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Mapping_CodeJamConvertException">CodeJamConvertException</a></td><td>
Defines the base class for the namespace exceptions.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Mapping_CodeJamMappingException">CodeJamMappingException</a></td><td>
Defines the base class for the namespace exceptions.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Mapping_Convert_2">Convert(TFrom, TTo)</a></td><td>
Provides data convertion functionality.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Mapping_Converter">Converter</a></td><td>
Provides data convertion functionality.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Mapping_ConvertTo_1">ConvertTo(TTo)</a></td><td>
A helper class to convert a value of <i>TTo</i> type.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Mapping_DefaultValue">DefaultValue</a></td><td>
Provides default value service.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Mapping_DefaultValue_1">DefaultValue(T)</a></td><td>
Provides default value service.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_CodeJam_Mapping_Map">Map</a></td><td>
Mapper helper class.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_CodeJam_Mapping_Mapper_2">Mapper(TFrom, TTo)</a></td><td>
Maps an object of <i>TFrom</i> type to an object of <i>TTo</i> type.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder(TFrom, TTo)</a></td><td>
Builds a mapper that maps an object of <i>TFrom</i> type to an object of <i>TTo</i> type.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Mapping_MappingSchema">MappingSchema</a></td><td>
Providers object / value mapping support.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Mapping_MapValue">MapValue</a></td><td>
Mapping value.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Mapping_MapValueAttribute">MapValueAttribute</a></td><td>
Uses to define  for enumtype.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Mapping_ScalarTypeAttribute">ScalarTypeAttribute</a></td><td>
Defines target type as scalar type.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_CodeJam_Mapping_IMapperBuilder">IMapperBuilder</a></td><td>
Builds a mapper that maps an object of <i>TFrom</i> type to an object of <i>TTo</i> type.</td></tr></table>

## Examples
This example shows how to map one object to another. 
**C#**<br />
``` C#
using System;

using CodeJam.Expressions;
using CodeJam.Strings;

using NUnit.Framework;

#pragma warning disable 649

namespace CodeJam.Mapping.Examples
{
    [TestFixture]
    public class MapTests
    {
        class Class1
        {
            public int    Prop1 { get; set; }
            public string Field1;
        }

        class Class2
        {
            public string    Prop1 { get; set; }
            public DateTime? Field1;
        }

        static readonly Mapper<Class1,Class2> _class1ToClass2Mapper = Map.GetMapper<Class1,Class2>();

        [Test]
        public void Test1()
        {
            // Create new Class2 and map Class1 to it.
            //
            var c2 = _class1ToClass2Mapper.Map(
                new Class1
                {
                    Prop1  = 41,
                    Field1 = "2016-01-01"
                });

            Assert.That(c2.Prop1,        Is.EqualTo("41"));
            Assert.That(c2.Field1?.Year, Is.EqualTo(2016));

            var expr = _class1ToClass2Mapper.GetMapperExpressionEx();

            Assert.That(
                expr.GetDebugView().Remove(" ", "\t", "\r", "\n", "CodeJam.Mapping.Examples.MapTests+"),
                Is.EqualTo(@"
                    .Lambda #Lambda1<System.Func`2[Class1,Class2]>(Class1 $from)
                    {
                        .New Class2()
                        {
                            Prop1  = .Call ($from.Prop1).ToString(),
                            Field1 = .If ($from.Field1 != null)
                            {
                                (System.Nullable`1[System.DateTime]).Call System.DateTime.Parse(
                                    $from.Field1,
                                    null,
                                    .Constant<System.Globalization.DateTimeStyles>(NoCurrentDateDefault))
                            } .Else {
                                null
                            }
                        }
                    }".Remove(" ", "\t", "\r", "\n")));
        }

        [Test]
        public void Test2()
        {
            var c2 = new Class2();

            // Map Class1 to existing Class2.
            //
            _class1ToClass2Mapper.Map(
                new Class1
                {
                    Prop1  = 41,
                    Field1 = "2016-01-01"
                }, c2);

            Assert.That(c2.Prop1,        Is.EqualTo("41"));
            Assert.That(c2.Field1?.Year, Is.EqualTo(2016));

            var expr = _class1ToClass2Mapper.GetMapperExpression();

            Assert.That(
                expr.GetDebugView().Remove(" ", "\t", "\r", "\n", "CodeJam.Mapping.Examples.MapTests+"),
                Is.EqualTo(@"
                    .Lambda #Lambda1<System.Func`4[
                        Class1,
                        Class2,
                        System.Collections.Generic.IDictionary`2[System.Object,System.Object],
                        Class2]>
                        (
                            Class1 $from,
                            Class2 $to,
                            System.Collections.Generic.IDictionary`2[System.Object,System.Object] $dic1
                        )
                    {
                        (Class2)(.Call CodeJam.Mapping.ExpressionBuilderHelper.GetValue($dic1,$from)
                        ??
                        .Block(Class2 $obj2)
                        {
                            $obj2 = .If ($to == null) { .New Class2() } .Else { $to };

                            .Call CodeJam.Mapping.ExpressionBuilderHelper.Add($dic1, $from, $obj2);

                            $obj2.Prop1  = .Call ($from.Prop1).ToString();

                            $obj2.Field1 = .If ($from.Field1 != null)
                            {
                                (System.Nullable`1[System.DateTime]).Call System.DateTime.Parse(
                                    $from.Field1,
                                    null,
                                    .Constant<System.Globalization.DateTimeStyles>(NoCurrentDateDefault))
                            }
                            .Else
                            {
                                null
                            };

                            $obj2
                        })
                    }".Remove(" ", "\t", "\r", "\n")));
        }
    }
}
```
