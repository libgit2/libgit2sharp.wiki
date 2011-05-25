# git-tag

## Listing all tags
#### Git
```
$ git tag
```
#### LibGit2Sharp
```csharp
using (var repo = new Repository("path/to/your/repo"))
{
    foreach (Tag t in repo.Tags)
    {
        Console.WriteLine(t.Name);
    }
}
```