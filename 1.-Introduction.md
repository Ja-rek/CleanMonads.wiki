# Introduction to Clean Monads

## Maybe
Maybe is an alternative for a nullable object to deal with null.

For example: 
```csharp
 return id.Adjust(
    val => val + 3,
    nothing: 69);

//or
 return id.ValueOrZero();
```

instad of:
```csharp
 if (id.HasValue)
 {
    return id.Value + 3;
 }
 Else
 {
    return 69;
 }

//or
 if (!id.HasValue) return 0;
```

## Either
Either can be used as an alternative for an exception or any "extra state" of an application.

For example:
```csharp
 bakery.GetBread(policyLoafDiscount)
    .Do(
       left: loaf => Send(loaf),
       right: bread => Send(bread.PackIn(CarryBag)));

//or
 return bakery.GetBread()
    .Map(brad => bread.PackIn(CarryBag))
    .RightOr(AlternativeBread);
```


Of course, there are existing other monads but these two are most used in not functional (not pure functional) languages. The "Maybe type" you can know also as Optional type.

It was a very simple example, you will get why you should use the monad in a more complicated cases.

The advantage of monad is also that you don't need to write any comment to expose that the method returns any null or alternative state. You can see it on the type, for example: ``Maybe<Product>`` or ``Either<ErroState,Product>``