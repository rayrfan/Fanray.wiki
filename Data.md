Fanray uses EF Core Code First for data access. Each model class that results into a database table needs to derive from the `Entity` class.

```c#
public class Entity
{
    public int Id { get; set; }
}
```

Every application that needs to persist data needs an Entity Model Builder that implements the `IEntityModelBuilder` interface.

```c#
public interface IEntityModelBuilder
{
    /// <summary>
    /// Creates the entity model for the project.
    /// </summary>
    /// <param name="builder"></param>
    void CreateModel(ModelBuilder builder);
}
```

In a typical Entity Model Builder class, you will find database table name mappings to entity classes, relations, indexes, constraints etc. For example, here is the `CoreEntityModelBuilder` class in the Fan project.

```c#
public class CoreEntityModelBuilder : IEntityModelBuilder
{
    public void CreateModel(ModelBuilder builder)
    {
        builder.Entity<User>().ToTable("Core_User");
        builder.Entity<Role>().ToTable("Core_Role");
        builder.Entity<IdentityUserClaim<int>>().ToTable("Core_UserClaim");
        builder.Entity<IdentityRoleClaim<int>>().ToTable("Core_RoleClaim");
        builder.Entity<IdentityUserRole<int>>().ToTable("Core_UserRole");
        builder.Entity<IdentityUserLogin<int>>().ToTable("Core_UserLogin");
        builder.Entity<IdentityUserToken<int>>().ToTable("Core_UserToken");
        builder.Entity<Meta>(entity =>
        {
            entity.ToTable("Core_Meta");
            entity.HasKey(e => e.Id).ForSqlServerIsClustered(clustered: false);
            entity.HasIndex(e => new { e.Type, e.Key }).IsUnique().ForSqlServerIsClustered();
        });
        builder.Entity<Media>(entity =>
        {
            entity.ToTable("Core_Media");
            entity.HasIndex(e => new { e.MediaType, e.UploadedOn });
        });
    }
}
```

There is only one DbContext in the entire solution called `FanDbContext` which lives in the Fan project. Upon application startup this dbcontext will scan all the DLLs to look for entities that are derived from `Entity` class along with Migrations to create or update your database.

The migrations are inside the Migrations folder in the Fan project. There is one migration per release, for example next release will be v1.1 therefore you will two migrations there `FanV1` and `FanV1_1`, along with `FanDbContextModelSnapshot` there. For more information on how to work with EF Core migrations, please see the README.md inside that folder.

![](img/Fanray-db-schema.png)

The data access tier uses Repository Pattern, it provides a `IRepository<T>` interface and `EntityRepository<T>` base class that implements that interface with default implementations on common CRUD operations. Each individual repository can override these methods and provide additional methods.
