# Retrieving value

## Safe way

Basic:
```csharp
 if(id.HasValue()) return id.Value; // Maybe
 if(id.IsRight()) return id.Right; // Either
```
To match value use "Adjust" or "Do" method for void operations.

```csharp
var id = GetNumber()
    .Adjust(val => val + 5, nothing: 69);

GetNumber()
    .Do(
       just: Console.WriteLine, 
       nothing: Console.WriteLine("Error"));

//Or

GetNumber().DoWhenHasValue(Console.WriteLine); // Maybe
GetNumber().DoWhenRight(Console.WriteLine); // Either
```

You can also use a more simple methods like ValueOr.

```csharp
GetNumber().ValueOr(69);
GetNumber().RightOr(69);

using Monads.Extensions;

GetNumber().ValueOrZero();
GetNumber().RightOrLeft(); //For Either<int,int>.
```

## Unsafe way
```csharp
using Monads.Extensions.Unsafe;

GetNumber().Value(); // throw InvalidOperationException
GetNumber().ValueOrDefault();
GetNumber().NullableValue();
GetNumber().ValueOrFail("Error message");
```