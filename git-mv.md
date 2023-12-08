The following examples assume you already have a repository in place to work with. If not, see [[git-init]].

## Move
### Git
````
$ git mv <file> <new/path>
````

#### LibGit2Sharp
```c#
using (var repo = new Repository("<repoPath>"))
{
    // Moves the file. Path must be in Posix format (using '/' as path separator)
    Commands.Move(repo, "<file>", "<new/path>")
}
````