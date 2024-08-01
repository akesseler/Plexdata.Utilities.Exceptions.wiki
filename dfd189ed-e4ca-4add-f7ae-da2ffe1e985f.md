# Int64Extension.ThrowIfGreaterThan(*TException*) Method (Int64, Int64, String)
 

Throws if *value* is greater than *maximum*.

**Namespace:**&nbsp;<a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Exceptions (in Plexdata.Utilities.Exceptions.dll) Version: 1.0.1+df9d13ef6f9b7216ba6ccad2ee128ae397ac8625

## Syntax

**C#**<br />
``` C#
public static void ThrowIfGreaterThan<TException>(
	this long value,
	long maximum,
	string parameter
)
where TException : Exception

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: System.Int64<br />The value to be checked.</dd><dt>maximum</dt><dd>Type: System.Int64<br />The upper limit to be checked.</dd><dt>parameter</dt><dd>Type: System.String<br />The parameter name that caused the exception.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TException</dt><dd>The type of the exception to be thrown. Such an exception should have at least one constructor taking a string as argument. This argument is initialized with value of *parameter*.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type Int64. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>Exception</td><td>An exception of type *TException* is throw if *value* is greater than *maximum*. Such an exception must have at least one public constructor with one string.</td></tr></table>

## Remarks
This method throws an exception of type *TException* if value of *value* is greater than value of *maximum*. The value of *parameter* is used as first constructor argument.

## See Also


#### Reference
<a href="b6ba6ff0-a14f-9a1c-ada7-8eca4b4a6a81">Int64Extension Class</a><br /><a href="71f62963-47d9-0362-c074-0f59e3a7778d">ThrowIfGreaterThan Overload</a><br /><a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions Namespace</a><br /><a href="6040f7eb-46f7-be68-7216-d5cf0aa6c2db">Int64Extension.ThrowIfGreaterThan(Int64, Int64)</a><br /><a href="99060cad-52a8-0df2-8967-ea853ca45a5b">Int64Extension.ThrowIfGreaterThan(Int64, Int64, String)</a><br /><a href="8c910755-e657-d326-a015-16b0a2308dba">Int64Extension.ThrowIfGreaterThan(Int64, Int64, String, String)</a><br /><a href="0d4260fe-7c67-6d33-358f-87fedab43549">Int64Extension.ThrowIfGreaterThan(TException)(Int64, Int64)</a><br /><a href="f119a423-e056-c7d7-de2b-92030805726d">Int64Extension.ThrowIfGreaterThan(TException)(Int64, Int64, String, String)</a><br />