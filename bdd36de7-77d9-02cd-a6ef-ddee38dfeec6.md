# SByteExtension.ThrowIfGreaterThan(*TException*) Method (SByte, SByte)
 

Throws if *value* is greater than *maximum*.

**Namespace:**&nbsp;<a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Exceptions (in Plexdata.Utilities.Exceptions.dll) Version: 1.0.1+df9d13ef6f9b7216ba6ccad2ee128ae397ac8625

## Syntax

**C#**<br />
``` C#
public static void ThrowIfGreaterThan<TException>(
	this sbyte value,
	sbyte maximum
)
where TException : Exception

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: System.SByte<br />The value to be checked.</dd><dt>maximum</dt><dd>Type: System.SByte<br />The upper limit to be checked.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TException</dt><dd>The type of the exception to be thrown. Such an exception should have at least a default constructor.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type SByte. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>Exception</td><td>An exception of type *TException* is throw if *value* is greater than *maximum*. Such an exception must have at least one public default constructor.</td></tr></table>

## Remarks
This method throws an exception of type *TException* if value of *value* is greater than value of *maximum*.

## See Also


#### Reference
<a href="1524aa75-9586-acfa-e37b-6ae468e39ac0">SByteExtension Class</a><br /><a href="6636c155-2f3c-a311-bb87-cbf468ed1830">ThrowIfGreaterThan Overload</a><br /><a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions Namespace</a><br /><a href="94007ec4-1465-ca2d-7212-d1c21b9ad3ac">SByteExtension.ThrowIfGreaterThan(SByte, SByte)</a><br /><a href="0d7198e4-d6cd-9812-9603-84cac0000554">SByteExtension.ThrowIfGreaterThan(SByte, SByte, String)</a><br /><a href="9fa4f88c-a5f8-bc01-e98e-c412d504c9ca">SByteExtension.ThrowIfGreaterThan(SByte, SByte, String, String)</a><br /><a href="e64b161b-4440-6770-a464-8c1a78f27ab0">SByteExtension.ThrowIfGreaterThan(TException)(SByte, SByte, String)</a><br /><a href="8b583139-e88d-6a33-e48a-ab5fd945d2bf">SByteExtension.ThrowIfGreaterThan(TException)(SByte, SByte, String, String)</a><br />