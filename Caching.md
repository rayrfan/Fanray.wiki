Caching helps your application's throughput, Fanray uses caching in its [domain](https://github.com/FanrayMedia/Fanray/wiki/Architecture#domain) layer to achieve most flexibility and reuse.

Fanray provides caching through an extension method on the `IDistributedCache` interface. It makes really easy dealing with a common code pattern when working with cache:

1. You check if your object is in the cache, if cache has it then return it from cache.  
2. If cache does not have your object, then run some code to get it, from database etc.
3. After that you put the object into the cache, before you finally return it.

Instead of doing that over and over again, now caching becomes simpler to write and understand. For example to retrive a list of blog categories, the above logic is done with 3 lines of code.

```c#
public async Task<List<Category>> GetAllAsync()
{
    return await _cache.GetAsync(BlogCache.KEY_ALL_CATS, BlogCache.Time_AllCats, async () => {
        return await _catRepo.GetListAsync();
    });
}
```

This code is from blog app's `CategoryService`. The `_cache` is an instance of `IDistributedCache` injected through the CategoryService's constructor. `KEY_ALL_CATS` is the cache key, a const string. `Time_AllCats` is the cache duration, a static readonly TimeSpan. The `_catRepo` is the `ICategoryRepository` used to retrieve the categories.

When using cache I default all cache durations to 10 minutes, you can fine tune this based on your need.
