## EF Core Commands
### Migration for db.
`dotnet ef migrations add {AnyName} --project HBlog.Infrastructure --startup-project HBlog.Api`
### Database update.
`dotnet ef database update {AnyName} --project HBlog.Infrastructure --startup-project HBlog.Api`