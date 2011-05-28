# git-branch

## Listing branches
### Displaying local branches while highlighting the current branch with an asterisk
#### Git
```
$ git branch
```
#### LibGit2Sharp
```csharp
using (var repo = new Repository("path/to/your/repo"))
{
    foreach(Branch b in repo.Branches.Where(b => !b.IsRemote))
    {
        Console.WriteLine(string.Format("{0}{1}", b.IsCurrentRepositoryHead ? "*" : " ", b.Name));
    }
}
```

## Creating a branch
To be done
## Renaming/moving a branch
### The new branch doesn't conflict
To be done
### Overwriting an existing branch
To be done
## Resetting a branch to another startpoint
To be done
## Deleting a branch irrespective of its merged status
To be done