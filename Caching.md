Caching helps your application's throughput, Fanray uses caching in its [domain](https://github.com/FanrayMedia/Fanray/wiki/Architecture#domain) layer for most flexibility and reuse.

Fanray provides caching through an extension method on the `IDistributedCache` interface. It makes really easy dealing with a common code pattern when working with cache:

- First you check if your object is in the cache, if cache has it then just return the object.  
- If cache does not have your object, you run some code to get it, usually from database.
- Then you put the object in cache before you finally return it.

Instead of doing the above over and over again, now caching becomes simpler. For example to retrive a list of blog categories, the following few lines of code will do.  It will see if categories are already in cache, if not call data access to retrieve them, put them into cache, then return them.

```c#
public async Task<List<Category>> GetAllAsync()
{
    return await _cache.GetAsync(BlogCache.KEY_ALL_CATS, BlogCache.Time_AllCats, async () => {
        return await _catRepo.GetListAsync();
    });
}
```

This code is from blog app's `CategoryService`, where `KEY_ALL_CATS` is the cache key, a const string; `Time_AllCats` is the cache duration, a static readonly TimeSpan; and the _catRepo is the `ICategoryRepository` used to retrieve the categories.

When using cache I default all cache durations to 10 minutes, you can fine tune this based on your need.