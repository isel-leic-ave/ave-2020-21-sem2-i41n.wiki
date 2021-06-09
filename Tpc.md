## <a name="tpc-01">TPC 01</a> ##

Create a private repo in Github for your AVE homework with a distinct folder per workout. 
Add your teacher username as collaborator of your github repo (fmcarvalho or lfalcao-isel).

1. Install last release of .NET SDK from https://dotnet.microsoft.com/download

2. Implement a managed version of `aula02-unmanaged-static-link` with dotnet:
   * `PointLib` folder - contains the equivalent to `Point.kt` in csharp `Point.cs`:
     * run `dotnet new classlib`
     * replace class `Class1.cs` by aforementioned `Point.cs`
     * run `dotnet build`
     * run `dotnet publish`
   * `PointApp` folder - Contains the equivalent to `App.java` in csharp `Program.cs`:
     * run `dotnet new console`
     * run `dotnet run` and check the output
     * modify `Program.cs` to implement the same behavior of `App.java`
     * **NOTICE** you need a reference to `point.dll`: 
       1. copy and paste `point.dll` from publish folder of `PointLib`
       2. Add a reference to `point.dll` in `.csproj` file such as: 
```xml
  <ItemGroup>
    <Reference Include="point">
      <HintPath>point.dll</HintPath>
    </Reference>
  </ItemGroup>
```

3. Check the need of `point.dll` in compile and run time of `App`.

## <a name="tpc-02">TPC 02</a> ##

Create a dotnet console application that prints the names of all types and their methods names contained in `RestSharp.dll` of `aula03-reflection`, such as:

```
IAuthenticator
     Authenticate
HttpBasicAuthenticator
     Authenticate
     GetType
     ToString
     Equals
     GetHashCode
NtlmAuthenticator
     Authenticate
     GetType
     ...
```

## <a name="tpc-03">TPC 03</a> ##

Modify the `Logger.Log` from lesson 5 to present only information of members annotated with `ToLog` _custom attribute_.

## <a name="tpc-04">TPC 04</a> ##

Modify the `Logger.Log` from lesson 6 to present the `label` annotated in `ToLog` _custom attribute_ (if exists).

## <a name="tpc-05">TPC 05</a> ##

Implement a simple naïf `Program.cs` that read all documents from a Collection in a Firestore database following the steps described in [isel-AVE-2021-FireStore-get-started.md](https://github.com/isel-leic-ave/FireMapper/blob/master/isel-AVE-2021-FireStore-get-started.md).

## <a name="tpc-06">TPC 06 - task 0 of 2nd Workout _FireMapper_</a> ##

Refactor project to include a new interface that specifies the way of dealing
with properties, regardless their kind. 
This interface must have distinct implementations depending on whether it deals with 
complex properties (other domain types) or primitive (and string) properties.

## <a name="tpc-07">TPC 07 - Translate IL to C#</a> ##

Write in C# the equivalent program to the IL definition of methods `Foo` and `gcd`
of files `App1.il` and `App2.il` of folder `aula15-il-exercises`.

## <a name="tpc-08">TPC 08 - Generate a `int MyMethod(MyDynamicType other)` on `MyDynamicType` </a> ##

Generate a new method `int MyMethod(MyDynamicType other)` on `MyDynamicType` of lesson 16
that multiplies the values of fields `m_number` between `this` and `other`.
The following sample should produce the result 63 on output.

```csharp
object obj = Activator.CreateInstance(dynType, new object[]{7});
object other = Activator.CreateInstance(dynType, new object[]{9});
object res2 = dynType
    .GetMethod("MyMethod", new Type[]{ dynType }) // Get the MethodInfo of MyMethod
    .Invoke(obj, new object[]{other});            // Invoke that MethodInfo
Console.WriteLine("new MyDynamicType(7).MyMethod(new MyDynamicType(9)) --> " + res2);
```

## <a name="tpc-09">TPC 09 - Implement `Distinct` operation</a> ##

The `Distinct` returns a new Sequence (still _eager_) without repetitions (unique elements).

For example, the execution of [aula34](https://github.com/isel-leic-ave/ave-2020-21-sem2-i41d/tree/main/aula34-sequences-lambdas)
should print: 

```
David
Diogo
Douglas
```
