### Migration for db.
`dotnet ef migrations add {AnyName} --project KevBlog.Infrastructure --startup-project KevBlog.Api`

### Database update.
`dotnet ef database update {AnyName} --project KevBlog.Infrastructure --startup-project KevBlog.Api`