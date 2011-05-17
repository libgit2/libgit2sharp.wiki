# git-init

## Create a new standard ".git" repository from a rooted path

**Plain Git**
```
$ git init /d/temp/rooted/path
Initialized empty Git repository in d:/rooted/path/.git/
```

**LibGit2Sharp**
```csharp
string rootedPath = Repository.Init("D:\temp\rooted\path");

Console.WriteLine(rootedPath);    // "D:\temp\rooted\path\.git\\"
```

## Create a new bare repository from a rooted path

**Plain Git**
```
$ git init --bare /d/temp/rooted/path
Initialized empty Git repository in d:/rooted/path/
```

**LibGit2Sharp**
```csharp
string rootedPath = Repository.Init("D:\temp\rooted\path", true);

Console.WriteLine(rootedPath);    // "D:\temp\rooted\path\\"
```