## Operations on values

The monads give you a possibility to use methods similar to "Select" "Where" like in LINQ, but the use case is different because we not operate on the collection of objects. Purpose of using the methods is to make operations on value or filter only when the value is available.

Let's take a look.

```csharp
surname.Map(val => val.ToUpper());
surname.FatMap(Util.Upper); // Utis.Upper returns Maybe<string>
surname.Filter(val => val == "Mardok"); // Accept only surname "Mardok".
```

For "Maybe" type you can also use method "Or".
When the surname is empty method "Or" will return "Maybe" type with "New name" like below.
```csharp
surname.Or("New name");
```
You can also use Query LINQ sytax.
```csharp
 var sresult =                                                                                                         
    from id in GetId()
    from employe in GetEmploye(id)
    from result in Payment.Payoff(employe, 2900)
    where result == true
    select result;
```
