# LibGit2Sharp Hitchhiker's Guide to Git

This page lists the standard git commands and, when available, links to code samples describing how to leverage LibGit2Sharp in order to replicate their behavior.

Please, keep in mind that this document is a work in progress. _It's not in sync with the current state of the library which is able to handle much more than what is linked below._

_Note:_ The list of the git commands and their descriptions has been scraped from the official [git man page](http://www.kernel.org/pub/software/scm/git/docs/git.html).

## High-level commands (porcelain)

### Main porcelain commands
 - **[[git-add]]** _(Add file contents to the index.)_
 - **git-am**  _(Apply a series of patches from a mailbox.)_
 - **git-archive**  _(Create an archive of files from a named tree.)_
 - **git-bisect** _(Find by binary search the change that introduced a bug.)_
 - **[[git-branch]]** _(List, create, or delete branches.)_
 - **git-bundle** _(Move objects and refs by archive.)_
 - **[[git-checkout]]** _(Checkout a branch or paths to the working tree.)_
 - **git-cherry-pick** _(Apply the changes introduced by some existing commits.)_
 - **git-citool** _(Graphical alternative to git-commit.)_
 - **[[git-clean]]** _(Remove untracked files from the working tree.)_
 - **[[git-clone]]** _(Clone a repository into a new directory.)_
 - **[[git-commit]]** _(Record changes to the repository.)_
 - **git-describe** _(Show the most recent tag that is reachable from a commit.)_
 - **[[git-diff]]** _(Show changes between commits, commit and working tree, etc.)_
 - **[[git-fetch]]** _(Download objects and refs from another repository.)_
 - **git-format-patch** _(Prepare patches for e-mail submission.)_
 - **git-gc** _(Cleanup unnecessary files and optimize the local repository.)_
 - **git-grep** _(Print lines matching a pattern.)_
 - **git-gui** _(A portable graphical interface to Git.)_
 - **[[git-init]]** _(Create an empty git repository or reinitialize an existing one.)_
 - **[[git-log]]** _(Show commit logs.)_
 - **git-merge** _(Join two or more development histories together.)_
 - **[[git-mv]]** _(Move or rename a file, a directory, or a symlink.)_
 - **git-notes** _(Add or inspect object notes.)_
 - **[[git-pull]]** _(Fetch from and merge with another repository or a local branch.)_
 - **[[git-push]]** _(Update remote refs along with associated objects.)_
 - **git-rebase** _(Forward-port local commits to the updated upstream head.)_
 - **[[git-reset]]** _(Reset current HEAD to the specified state.)_
 - **git-revert** _(Revert some existing commits.)_
 - **[[git-rm]]** _(Remove files from the working tree and from the index.)_
 - **git-shortlog** _(Summarize git log output.)_
 - **[[git-show]]** _(Show various types of objects.)_
 - **git-stash** _(Stash the changes in a dirty working directory away.)_
 - **[[git-status]]** _(Show the working tree status.)_
 - **[[git-submodule]]** _(Initialize, update or inspect submodules.)_
 - **[[git-tag]]** _(Create, list, delete or verify a tag object signed with GPG.)_
 - **gitk** _(The git repository browser.)_

### Ancillary Commands
 1.Manipulators

 - **[[git-config]]** _(Get and set repository or global options.)_
 - **git-fast-export** _(Git data exporter.)_
 - **git-fast-import** _(Backend for fast Git data importers.)_
 - **git-filter-branch** _(Rewrite branches.)_
 - **git-lost-found** _((deprecated) Recover lost refs that luckily have not yet been pruned.)_
 - **git-mergetool** _(Run merge conflict resolution tools to resolve merge conflicts.)_
 - **git-pack-refs** _(Pack heads and tags for efficient repository access.)_
 - **git-prune** _(Prune all unreachable objects from the object database.)_
 - **git-reflog** _(Manage reflog information.)_
 - **git-relink** _(Hardlink common objects in local repositories.)_
 - **git-remote** _(manage set of tracked repositories.)_
 - **git-repack** _(Pack unpacked objects in a repository.)_
 - **git-replace** _(Create, list, delete refs to replace objects.)_
 - **git-repo-config** _((deprecated) Get and set repository or global options.)_

 2.Interrogators

 - **git-annotate** _(Annotate file lines with commit information.)_
 - **git-blame** _(Show what revision and author last modified each line of a file.)_
 - **git-cherry** _(Find commits not merged upstream.)_
 - **git-count-objects** _(Count unpacked number of objects and their disk consumption.)_
 - **git-difftool** _(Show changes using common diff tools.)_
 - **git-fsck** _(Verifies the connectivity and validity of the objects in the database.)_
 - **git-get-tar-commit-id** _(Extract commit ID from an archive created using git-archive.)_
 - **git-help** _(display help information about git.)_
 - **git-instaweb** _(Instantly browse your working repository in gitweb.)_
 - **git-merge-tree** _(Show three-way merge without touching index.)_
 - **git-rerere** _(Reuse recorded resolution of conflicted merges.)_
 - **git-rev-parse** _(Pick out and massage parameters.)_
 - **git-show-branch** _(Show branches and their commits.)_
 - **git-verify-tag** _(Check the GPG signature of tags.)_
 - **git-whatchanged** _(Show logs with difference each commit introduces.)_

## Interacting with Others

These commands are to interact with foreign SCM and with other people via patch over e-mail.

 - **git-archimport** _(Import an Arch repository into git.)_
 - **git-cvsexportcommit** _(Export a single commit to a CVS checkout.)_
 - **git-cvsimport** _(Salvage your data out of another SCM people love to hate.)_
 - **git-cvsserver** _(A CVS server emulator for git.)_
 - **git-imap-send** _(Send a collection of patches from stdin to an IMAP folder.)_
 - **git-quiltimport** _(Applies a quilt patchset onto the current branch.)_
 - **git-request-pull** _(Generates a summary of pending changes.)_
 - **git-send-email** _(Send a collection of patches as emails.)_
 - **git-svn** _(Bidirectional operation between a Subversion repository and git.)_

## Low-level commands (plumbing)
Although git includes its own porcelain layer, its low-level commands are sufficient to support development of alternative porcelains. Developers of such porcelains might start by reading about git-update-index and git-read-tree.

The interface (input, output, set of options and the semantics) to these low-level commands are meant to be a lot more stable than Porcelain level commands, because these commands are primarily for scripted use. The interface to Porcelain commands on the other hand are subject to change in order to improve the end user experience.

The following description divides the low-level commands into commands that manipulate objects (in the repository, index, and working tree), commands that interrogate and compare objects, and commands that move objects and references between repositories.

### Manipulation commands
 - **git-apply** _(Apply a patch to files and/or to the index.)_
 - **git-checkout-index** _(Copy files from the index to the working tree.)_
 - **[[git-commit-tree]]** _(Create a new commit object.)_
 - **git-hash-object** _(Compute object ID and optionally creates a blob from a file.)_
 - **git-index-pack** _(Build pack index file for an existing packed archive.)_
 - **git-merge-file** _(Run a three-way file merge.)_
 - **git-merge-index** _(Run a merge for files needing merging.)_
 - **git-mktag** _(Creates a tag object.)_
 - **git-mktree** _(Build a tree-object from ls-tree formatted text.)_
 - **git-pack-objects** _(Create a packed archive of objects.)_
 - **git-prune-packed** _(Remove extra objects that are already in pack files.)_
 - **git-read-tree** _(Reads tree information into the index.)_
 - **[[git-symbolic-ref]]** _(Read and modify symbolic refs.)_
 - **git-unpack-objects** _(Unpack objects from a packed archive.)_
 - **[[git-update-index]]** _(Register file contents in the working tree to the index.)_
 - **git-update-ref** _(Update the object name stored in a ref safely.)_
 - **git-write-tree** _(Create a tree object from the current index.)_

### Interrogation commands
 - **git-cat-file** _(Provide content or type and size information for repository objects.)_
 - **git-diff-files** _(Compares files in the working tree and the index.)_
 - **git-diff-index** _(Compares content and mode of blobs between the index and repository.)_
 - **git-diff-tree** _(Compares the content and mode of blobs found via two tree objects.)_
 - **[[git-for-each-ref]]** _(Output information on each ref.)_
 - **[[git-ls-files]]** _(Show information about files in the index and the working tree.)_
 - **git-ls-remote** _(List references in a remote repository.)_
 - **[[git-ls-tree]]** _(List the contents of a tree object.)_
 - **[[git-merge-base]]** _(Find as good common ancestors as possible for a merge.)_
 - **git-name-rev** _(Find symbolic names for given revs.)_
 - **git-pack-redundant** _(Find redundant pack files.)_
 - **git-rev-list** _(Lists commit objects in reverse chronological order.)_
 - **git-show-index** _(Show packed archive index.)_
 - **[[git-show-ref]]** _(List references in a local repository.)_
 - **git-tar-tree** _((deprecated) Create a tar archive of the files in the named tree object.)_
 - **git-unpack-file** _(Creates a temporary file with a blob’s contents.)_
 - **git-var** _(Show a git logical variable.)_
 - **git-verify-pack** _(Validate packed git archive files.)_

In general, the interrogate commands do not touch the files in the working tree.

### Synching repositories
 - **git-daemon** _(A really simple server for git repositories.)_
 - **git-fetch-pack** _(Receive missing objects from another repository.)_
 - **git-http-backend** _(Server side implementation of Git over HTTP.)_
 - **git-send-pack** _(Push objects over git protocol to another repository.)_
 - **git-update-server-info** _(Update auxiliary info file to help dumb servers.)_

The following are helper commands used by the above; end users typically do not use them directly.

 - **git-http-fetch** _(Download from a remote git repository via HTTP.)_
 - **git-http-push** _(Push objects over HTTP/DAV to another repository.)_
 - **git-parse-remote** _(Routines to help parsing remote repository access parameters.)_
 - **git-receive-pack** _(Receive what is pushed into the repository.)_
 - **git-shell** _(Restricted login shell for Git-only SSH access.)_
 - **git-upload-archive** _(Send archive back to git-archive.)_
 - **git-upload-pack** _(Send objects packed back to git-fetch-pack.)_

### Internal helper commands
These are internal helper commands used by other commands; end users typically do not use them directly.

 - **git-check-attr** _(Display gitattributes information.)_
 - **git-check-ref-format** _(Ensures that a reference name is well formed.)_
 - **git-fmt-merge-msg** _(Produce a merge commit message.)_
 - **git-mailinfo** _(Extracts patch and authorship from a single e-mail message.)_
 - **git-mailsplit** _(Simple UNIX mbox splitter program.)_
 - **git-merge-one-file** _(The standard helper program to use with git-merge-index.)_
 - **git-patch-id** _(Compute unique ID for a patch.)_
 - **git-peek-remote** _((deprecated) List the references in a remote repository.)_
 - **git-sh-setup** _(Common git shell script setup code.)_
 - **git-stripspace** _(Filter out empty lines.)_