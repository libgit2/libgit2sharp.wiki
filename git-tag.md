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
## Creating tags
### Lightweight tag pointing at the current HEAD

### Lightweight tag pointing at a specific target

### Annotated tag pointing at a specific target

## Overwriting an existing tag

## Deleting a tag