Love Google Sprint
---
[GitHub](https://github.com/))

`


protected override void OnModelCreating(ModelBuilder modelBuilder) {

      modelBuilder.Entity<SamuraiBattle>()
        .HasKey(s => new { s.BattleId, s.SamuraiId });

      foreach (var entityType in modelBuilder.Model.GetEntityTypes()) {
        modelBuilder.Entity(entityType.Name).Property<DateTime>("LastModified");
        modelBuilder.Entity(entityType.Name).Ignore("IsDirty");
      }
    }


`





