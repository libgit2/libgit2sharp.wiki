# git-push

### Pushes updates from a remote using Authentication
#### Git
```
$ git push
```

#### LibGit2Sharp
```csharp
using (var repo = new Repository("path/to/your/repo"))
{
    LibGit2Sharp.PushOptions options = new LibGit2Sharp.PushOptions();
    options.CredentialsProvider = new CredentialsHandler(
        (url, usernameFromUrl, types) =>
            return new UsernamePasswordCredentials()
            {
                Username = USERNAME,
                Password = PASSWORD
            });
    repo.Network.Push(repo.Branches[BRANCHNAME], options);
}
```
Another variant, using Remote to push to the origin:
```csharp
using (var repo = new Repository("path/to/your/repo"))
{
	Remote remote = repo.Network.Remotes["origin"];
	var options = new PushOptions();
	options.CredentialsProvider = (_url, _user, _cred) => 
		new UsernamePasswordCredentials { Username = "USERNAME", Password = "PASSWORD" };
	repo.Network.Push(remote, @"refs/heads/master", options);
}
```