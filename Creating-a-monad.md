# Creating a monad

You can create the monads in 3 basic way.

By implicitly cast:
```csharp
Maybe<int> val = 5;
```

By factory:
```csharp
var val = MaybeFactory.Just(number); // Will throw exception when null;
var val = MaybeFactory.MaybeOf(number); // Create "Nothing" when null.
var  val = MaybeFactory.Nothing; // "Nothing" Returns Maybe<INothing>
Maybe<string>  val = MaybeFactory.Nothing; // Cast to "Nothing" as Maybe<string>
var val = MaybeFactory.NothingOf<int>(); // Returns "Nothing" of Maybe<int>
//etc...

// Or shorteret
using static Monads.MaybeFactory;

var val = Just(number); 
var val = MaybeOf(number);
var val = Nothing;
var val = NothingOf<int>();
var val = Right(5);
var val = Left(5);
//etc...
```

By extension methods:
```csharp
var val = 5.ToMaybe();
var val = 5.ToEither("other");
var val = 5.Just();
var val = 5.Nothing();
var val = 5.ToJustIf(x => x == 5);
//etc...
```