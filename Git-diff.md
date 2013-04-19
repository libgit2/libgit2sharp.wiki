# git-diff

## Compare with working directory or index
### Return changes in working directory
#### Git
```
$ git diff
```
#### LibGit2Sharp
```csharp
using (var repo = new Repository("path/to/your/repo"))
{
    foreach (TreeEntryChanges c in repo.Diff.Compare(repo.Head.Tip.Tree,
                                                  DiffTargets.WorkingDirectory);)
    {
        Console.WriteLine(c));
    }
}
```

### Return changes in index
#### Git
```
$ git diff --cached
```
#### LibGit2Sharp
```csharp
using (var repo = new Repository("path/to/your/repo"))
{
    foreach (TreeEntryChanges c in repo.Diff.Compare(repo.Head.Tip.Tree,
                                                  DiffTargets.Index);)
    {
        Console.WriteLine(c));
    }
}
```

### Return changes in index and working directory
#### Git
```
$ git diff HEAD
```
#### LibGit2Sharp
```csharp
using (var repo = new Repository("path/to/your/repo"))
{
    foreach (TreeEntryChanges c in repo.Diff.Compare(repo.Head.Tip.Tree,
                                                  DiffTargets.Index | DiffTargets.WorkingDirectory);)
    {
        Console.WriteLine(c));
    }
}
```