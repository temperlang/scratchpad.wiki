TLDR:

- Support default null return value is hard on older dotnet in the face of reference vs value types
- Does it matter if `Value` here returns some other default than `null` for value types when `Done` is also available?

This fails on `Value`:

```cs
    public sealed class DoneResult<T> : IGeneratorResult<T>
    {
        public static readonly DoneResult<T> Singleton = new DoneResult<T>();

        public T? Value => null;
        public bool Done => true;

        private DoneResult() { }
    }
```

Error message:

> error CS0403: Cannot convert null to type parameter 'T' because it could be a non-nullable value type. Consider using default('T') instead.

This version using [default(T?)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/default-values) works on dotnet 6.0 when [nullable reference types](https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references) are enabled:

```cs
        public T? Value => default(T?);
```

But on dotnet 4.8, that also fails.

The following compiles on dotnet 4.8 but produces, for example, the value 0 for type `int`:

```cs
        public T Value => default(T);
```

I haven't found a variation that works reliably for reference vs value types on dotnet 4.8. You can check at runtime if you have a value type, but I haven't seen it branch sufficiently at compile time to generate code that always makes value types nullable and therefore null.