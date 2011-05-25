# git-log

## Show HEAD commit logs
### Limits the number of commits to show
#### Git
```
$ git log -15
```
#### LibGit2Sharp
```csharp
using (var repo = new Repository("path/to/your/repo"))
{
    foreach (var commit in repo.Commits.Take(15))
    {
        Console.WriteLine(commit.Id);   // Of course the output can be prettified ;-)
    }
}
```
### Change the commit ordering
#### Git
```
$ git log --topo-order --reverse
```
#### LibGit2Sharp
```csharp
using (var repo = new Repository("path/to/your/repo"))
{
    var filter = new Filter { SortBy = GitSortOptions.Topologicial | GitSortOptions.Reverse };

    foreach (var commit in repo.Commits.QueryBy(filter))
    {
        Console.WriteLine(commit.Id);   // Of course the output can be prettified ;-)
    }
}
```
## Show only commits between two named commits
#### Git
```
$ git log master..development
```
#### LibGit2Sharp
```csharp
using (var repo = new Repository("path/to/your/repo"))
{
    var filter = new Filter { Since = repo.Branches["master"], Until = repo.Branches["development"] };

    foreach (var commit in repo.Commits.QueryBy(filter))
    {
        Console.WriteLine(commit.Id);   // Of course the output can be prettified ;-)
    }
}
```