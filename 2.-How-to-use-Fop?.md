1. Install `Fop` NuGet package from [here](https://www.nuget.org/packages/Fop/). 🚀
````
PM> Install-Package Fop
````

2. Then use **ApplyFop(IFopRequest)** 🚀

```csharp
var result = _context.Students.ApplyFop(request);
```

Actually that's all.

But fop have one more extension to create IFopRequest from string text, see next. 

3. **FopExpressionBuilder<T>.Build()**  returns us IFopRequest! 🚀

```csharp 
var fopRequest = FopExpressionBuilder<T>.Build(request.Filter, request.Order, request.PageNumber, request.PageSize);
```

now we can use fopRequest as ApplyFop(fopRequest) parameter
