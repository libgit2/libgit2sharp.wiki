# git-status

## Get repository status
#### Git
```
$ git status
```
#### LibGit2Sharp
```csharp
using (var repo = new Repository("path/to/your/repo"))
{
    foreach (var item in repo.Index.RetrieveStatus())
    {
        Console.WriteLine(item.FilePath);
    }
}
```