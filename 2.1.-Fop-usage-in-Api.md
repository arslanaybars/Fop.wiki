Basically this wiki helps you to integrate Fop your API easily. 💡

#### Fun Begin 👻

1. Install `Fop` NuGet package from [here](https://www.nuget.org/packages/Fop/). 
````
PM> Install-Package Fop
````

2. Add **FopQuery** parameter to your HttpGet Method.
**FopQuery **already has needed properties to build an **IFopRequest**

3. Then generate the great **IFopRequest **with using **FopExpressionBuilder**
```csharp
[HttpGet]
public async Task<IActionResult> Index([FromQuery] FopQuery request)
{
    // Build IFopRequest from query
    var fopRequest = FopExpressionBuilder<Student>.Build(request.Filter, request.Order, request.PageNumber, request.PageSize);

    // Apply Fop (filter, order, paging)
    var (filteredStudents, totalCount) = _context.Students.ApplyFop(fopRequest);

    var response = await filteredStudents.ToListAsync();

    return Ok(filteredStudents);
}


```

![Fop Response](https://github.com/arslanaybars/Fop/blob/master/media/Filter.png)


***


#### With Page Result Response
It's my simple solution. Normally Fop is not focused to solve your paged response.
Please contribute to sample API if you have better solutions.

1. Don't forget in the _Fun Begin_ part

2. Just I added my paged result solution strategy to my api infrastructure. here is mine.
```csharp
public class PagedResult<T> 
{

    public PagedResult(T data, int totalCount, int pageNumber, int pageSize)
    {
        Data = data;
        TotalCount = totalCount;
        PageNumber = pageNumber;
        PageSize = pageSize;
        TotalPages = ((totalCount - 1) / pageSize) + 1;
    }

    public T Data { get; set; }

    public int TotalCount { get; set; }

    public int PageNumber { get; set; }

    public int PageSize { get; set; }
        
    public int TotalPages { get; set; }
}
```
3.Then just create paged result like below
```csharp
new PagedResult<List<Student>>(filteredStudents, totalCount, request.PageNumber, request.PageSize);
```

Full Action

```csharp
 // You can implement paged result strategy depends on your strategy
 // It's simple 
 // please contribute to improve it
 [HttpGet("PagedResult")]
 public async Task<IActionResult> PagedResult([FromQuery] FopQuery request)
 {
    // Build IFopRequest from query
    var fopRequest = FopExpressionBuilder<Student>.Build(request.Filter, request.Order, request.PageNumber, request.PageSize);
    
    // Apply Fop (filter, order, paging)
    var (filteredStudents, totalCount) = _context.Students.ApplyFop(fopRequest);

    // Create my paged response
    var response = new PagedResult<List<Student>>((await filteredStudents,ToListAsync()), totalCount, request.PageNumber, request.PageSize);

    return Ok(response);
}
```

![Paged Fop Response](https://github.com/arslanaybars/Fop/blob/master/media/Multiple_FIlter_With_Page_Result.png)

That's all 