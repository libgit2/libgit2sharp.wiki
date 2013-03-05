# git-merge-base

## Get tree items
#### Git
```
$ git ls-tree commit
```
#### LibGit2Sharp
```csharp
using (var repo = new Repository("path/to/your/repo"))
{
    var tree = Repository.Lookup<Tree>(id);
    foreach(var item in tree)
        Console.WriteLine(item.Name);
}
```