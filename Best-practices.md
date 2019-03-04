# Best practices

## Do not assert null any more

I Recommend to use Fody/NullGuard with Clean Monads.

With [Fody/NullGuard](https://github.com/Fody/NullGuard) you don't need to create constraint of parameters by hand.
Like:

```csharp
 ChangeName(string name)
 {
    if(name == null) throw new Exception();
```

The "Fody/NullGuard" will be checking all parameters automatically.
