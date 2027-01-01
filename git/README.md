# git

Git repositories for [Duckstruct](https://josephharrisonlim.com/duckstruct/): a library, and a
program built on it, `dgit`. They're written in Duckstruct, and never run the `git` command.

They do a day's work on a repository with SHA-1 or SHA-256 ids: cloning, fetching and pushing over HTTPS and SSH,
branches, commits, diffs and history, merging and rebasing, and looking after a repository. In one with 146,000 commits,
everyday commands take at most 3 times as long as git's, and most less than 2: [the plan](PLAN.md#7-large-repositories) has
the times. Where it does better than git, and how, is in [IDEAS.md](IDEAS.md).

It's for native programs, so it needs a `ds` built with LLVM. It has to be from Duckstruct's `main` branch, with
[duckstruct#345](https://github.com/jharrilim/duckstruct/pull/345) or later.

## Add it

```bash
ds add git --git https://github.com/jharrilim/duckstruct-packages.git --dir git
```

## Use it

```duckstruct nocheck
use git::{ Repository }

let repo = Repository::open(".").await?
let head = repo.resolve("HEAD").await?
for one in repo.log(head, most=10).await? {
  print("${repo.short(one.id).await?} ${one.commit.subject().to_text_lossy()}")
}
match repo.file(head, b"README.md").await? {
  Option::Some(text) => print(text.to_text_lossy()),
  Option::None => print("it has no README.md"),
}
```

To keep what's in the working tree on a branch of its own, and go back:

```duckstruct nocheck
for row in repo.status().await?.rows { print(row.path.to_text_lossy()) }
repo.make_branch("ducks").await?
repo.checkout("ducks").await?
repo.add(["src", ":!*.log"]).await?
repo.make_commit("Feed the ducks\n").await?
print(repo.diff("main", "ducks").await?.to_text_lossy())
repo.checkout("main").await?
```

To get a repository, and later what's new in it:

```duckstruct nocheck
let repo = Repository::clone("https://github.com/jharrilim/duckstruct.git", "duckstruct").await?
let (repo, refs) = repo.fetch().await?
for one in refs { print("${one.ours} is at ${one.to}") }
```

To go on to what's new, and send back what you've made of it:

```duckstruct nocheck
let (repo, _) = repo.pull().await?
repo.make_commit("Feed the ducks\n").await?
for one in repo.push().await? {
  print("${one.theirs}: ${if one.outcome.is_fine() { "sent" } else { "refused" }}")
}
```

To merge a branch into the one you're on:

```duckstruct nocheck
let done = repo.merge("ducks").await?
if done.conflicts.length() == 0 {
  print("merged, as ${done.commit}")
} else {
  // Each has markers in it. Solve them, `add` the files, and `make_commit` ends the merge.
  for path in done.conflicts { print(path.to_text_lossy()) }
}
```

A `Repository` is a handle: what it gives is what's on disk at the time. Threads can share one.
Paths, messages and files are `bytes`, as git doesn't say they're UTF-8.

## `Repository`

All but the first group are tasks, so they need an `await`, and give an `Err` of `GitError` if something
is damaged, isn't supported or can't be read.

| Call | Gives |
|---|---|
| `repo.folder()`, `repo.work_tree()` | Where it is, and where its files are, unless it's bare |
| `repo.hash()` | What its ids are made with: `Hash::Sha1` or `Hash::Sha256` |
| `repo.setting(name)` | The last value of a setting, such as `user.email` |
| | |
| `Repository::open(path)` | The one that the folder `path` is in |
| `Repository::init(path, hash, branch, bare)` | A new one, or the one that's there |
| `Repository::clone(address, path, bare, branch, depth)` | A new one with what another has |
| `repo.fetch(from, specs, depth)` | Gets what another has and this one doesn't. Gives the repository as it is after, and what became of each ref |
| `repo.pull(from, specs)` | Fetches, and merges that into the branch that's checked out. Gives the repository as it is after, and the same as `merge` |
| `repo.push(to, specs)` | Sends another what it's missing, and has its refs lead to that. Gives what became of each ref |
| `repo.resolve(name)` | The id that `main`, `HEAD~2`, `v1.0^{tree}` or `main:README.md` leads to |
| `repo.find(name)` | The same, or `None` if there's nothing of that name |
| `repo.short(id)` | The start of an id, enough to tell it from the others |
| `repo.log(from, most, without)` | A commit and those before it, the latest first |
| `repo.commit(id)` | One commit |
| `repo.blame(path, from)` | Which commit each line of a file is from, and where it was in the file then |
| `repo.files(of)` | Every file in a commit, with its path, mode and id |
| `repo.file(of, path)` | What's in one, or `None` if it isn't there |
| `repo.refs(prefix)`, `repo.branch()` | Branches and tags, and the branch that's checked out |
| `repo.merge_bases(one, other)` | The best commits that both lead to |
| `repo.is_ancestor(id, other)` | Whether `other` leads to `id` |
| `repo.read(id)`, `repo.has(id)` | An object of any kind, and whether it's there |
| `repo.write(kind, data)` | Keeps an object, and gives its id |
| | |
| `repo.status()` | What's been changed, in the index and in the working tree, and what isn't in the index |
| `repo.add(paths, forced)` | Puts what's in the working tree in the index, and gives what that changed |
| `repo.write_tree()` | Makes a tree of what's in the index |
| `repo.make_commit(message)` | Makes a commit of what's in the index, on the branch that's checked out. If a merge isn't done yet, it's that merge. Hooks aren't run |
| `repo.commit_tree(tree, parents, message)` | Makes a commit of a tree. No branch changes |
| `repo.diff(from, to)` | How two commits differ, as a patch |
| `repo.make_branch(name, from)` | Makes a branch, and stays where it is |
| `repo.tag(name, of, message)` | Makes a tag: an object of its own if there's a message |
| `repo.merge(name, message)` | Merges a branch or commit into the branch that's checked out. Gives the commit that's at then, and the files with conflicts: if there are any, there's no commit yet |
| `repo.checkout(name, forced)` | Goes to a branch or commit, unless that would lose something |
| `repo.restore(paths, from)` | Brings back files from the index, or from a commit. What was changed in them is lost |
| `repo.reset(name, hard)` | Has the branch go to another commit, and the index with it. With `hard`, the files too: what was changed is lost |

`hash` is SHA-1, `branch` is `main` and `bare` is `false` unless said otherwise. `clone` takes the branch that the other
one is on, and all of its history without a `depth`. `fetch` is from `origin`, and gets what the settings say, unless
it's told what: `["main", "+side:theirs"]`. So is `push`, but to `origin`. `pull` is from what the branch follows. `merge` writes the message git does, unless it's given
one. `log` gives all of them without `most`. `add` takes everything without `paths`. `make_branch`, `tag` and `reset` are about `HEAD` unless told
otherwise. If `checkout`, `merge` or `pull` would lose what's been changed, it does nothing to the files and gives a
`GitError::WouldLose` with the paths. With `forced`, `checkout` loses it.

For more, such as other orders of history or `git log`'s formats, use the modules listed at the top of
[`src/lib.ds`](src/lib.ds).

## `dgit`

```bash
cd git/cli && ds compile .
```

That makes `git/cli/output/llvm/dgit`. It takes git's own flags, and prints what git does:

| Command | Of git's flags, it has |
|---|---|
| `init` | `--bare`, `-b`, `--object-format`, `-q` |
| `clone` | `--bare`, `-b`, `--depth`, `--[no-]single-branch`, `--no-tags`, `-n`, `-o`, `-u`, `-q`, `--progress` |
| `fetch` | What to fetch, `--all`, `-a`, `--depth`, `--deepen`, `--unshallow`, `-t`, `-n`, `-p`, `-f`, `-u`, `--dry-run`, `--upload-pack`, `-q`, `-v` |
| `pull` | What `fetch` has, `-r` and `--no-rebase`, and most of what `merge` has |
| `push` | What to push, `--all`, `--tags`, `--follow-tags`, `--mirror`, `-d`, `--prune`, `-f`, `--force-with-lease`, `--atomic`, `-o`, `-u`, `--repo`, `--[no-]thin`, `--no-verify`, `--receive-pack`, `--porcelain`, `-n`, `-q`, `-v` |
| `ls-remote` | `--heads`, `--tags`, `--refs`, `--symref`, `--exit-code`, `--get-url`, `-q` |
| `hash-object` | `-t`, `-w`, `--stdin`, `--no-filters` |
| `cat-file` | `-t`, `-s`, `-e`, `-p`, and `--batch` and `--batch-check`, with formats |
| `ls-tree` | What to list and how, but not `--format` |
| `show-ref` | What to list and how, but not `--exists` or `--exclude-existing` |
| `rev-parse` | Those that name revisions, and those that say where things are |
| `rev-list` | Which commits and in what order, of some paths too, `--objects`, `--count`, `--parents`, `--timestamp` |
| `merge` | One branch, or several without conflicts. `--ff`, `--no-ff`, `--ff-only`, `--no-commit`, `--squash`, `-m`, `-F`, `--into-name`, `-e`, `--log`, `--signoff`, `-s ort`, `ours` and `octopus`, `-X` with all but `subtree` and `patience`, `--autostash`, `--allow-unrelated-histories`, `--cleanup`, `--no-verify`, `-n`, `-q`, `-v`, `--continue`, `--abort`, `--quit` |
| `rebase` | `--onto`, `--keep-base`, `--root`, `-f`, `-s`, `-X`, `--signoff`, `--autostash`, `--[no-]fork-point`, `--[no-]reapply-cherry-picks`, `--[no-]keep-empty`, `--empty`, `--committer-date-is-author-date`, `--ignore-date`, `--stat`, `--no-verify`, `-q`, `-v`, `--continue`, `--skip`, `--abort`, `--quit`, `--show-current-patch` |
| `cherry-pick`, `revert` | `-n`, `-e`, `-x`, `-m`, `-s`, `--ff`, `-X`, `--strategy`, `--cleanup`, `--reference`, `--allow-empty`, `--allow-empty-message`, `--keep-redundant-commits`, `--continue`, `--skip`, `--abort`, `--quit` |
| `stash` | All of its commands. `push` has all but `-p` and `--pathspec-from-file` |
| `merge-tree` | `--write-tree`, `--[no-]messages`, `-z`, `--name-only`, `--allow-unrelated-histories`, `--merge-base` |
| `merge-file` | `-p`, `-q`, `--diff3`, `--zdiff3`, `--ours`, `--theirs`, `--union`, `--marker-size`, `-L` |
| `add` | `-A`, `-u`, `-f`, `-N`, `-n`, `-v`, `--chmod` |
| `rm` | `-r`, `--cached`, `-f`, `-n`, `-q`, `--ignore-unmatch` |
| `mv` | `-f`, `-k`, `-n`, `-v` |
| `status` | Both short forms and the long one, `-b`, `-z`, `-u`, `--ignored`, `-M`, `--show-stash` |
| `ls-files` | What to list and how, but not `--format`, `--eol`, `-k` or `--recurse-submodules` |
| `write-tree` | `--missing-ok`, `--prefix` |
| `commit-tree` | `-p`, `-m`, `-F` |
| `commit` | All but signing, `-p`, `--trailer`, `--pathspec-from-file` and `--fixup=amend:` and `reword:`. It runs the hooks, and opens the editor |
| `branch` | All but `--column` and `--recurse-submodules` |
| `tag` | All but signing, checking signatures and `--column` |
| `switch` | A branch, a remote's branch or `-`, `-c`, `-C`, `-d`, `-f`, `--orphan`, `-t`, `--no-track`, `--no-guess`, `-m`, `--conflict`, `-q`, `--ignore-other-worktrees` |
| `checkout` | The same, with `-b` and `-B`, or files by name, with `--ours`, `--theirs` and `--no-overlay` |
| `restore` | `-s`, `-S`, `-W`, `--ours`, `--theirs`, `-m`, `--conflict`, `--ignore-unmerged`, `--overlay`, `-q` |
| `reset` | `--soft`, `--mixed`, `--hard`, `--merge`, `--keep`, `-N`, `-q`, or files by name |
| `config` | All that git 2.43 has |
| `remote` | All of its commands |
| `log` | The same choice of commits, `--author`, `--grep`, `--format`, `--date`, `--decorate`, `--color`, `-g`, notes, mailmaps, and what `diff` has |
| `reflog` | `show`, `exists`, `delete` and `expire` |
| `show` | The same, for commits, tags, trees and files |
| `blame` | A file as it is now or was in a commit, `-L`, `-w`, `-M`, `-C`, `--since`, `--first-parent`, `--minimal`, `--contents`, `-p`, `--line-porcelain`, `--incremental`, `-c`, `-t`, `-l`, `-s`, `-e`, `-f`, `-n`, `-b`, `--root`, `--date`, `--abbrev` |
| `diff` | Between commits, the index and the working tree: `-p`, `--stat`, `--numstat`, `--shortstat`, `--summary`, `--raw`, `--name-only`, `--name-status`, `-M`, `-R`, `-S`, `-G`, `--diff-filter`, `--relative`, and what counts as the same (`-w`, `-b`, `--ignore-blank-lines` and the like) |
| `gc` | `--auto`, `--prune`, `--no-prune`, `--[no-]cruft`, `--aggressive`, `--keep-largest-pack`, `--force`, `-q` |
| `repack` | What it's to pack and what becomes of the rest: see `--help` |
| `prune`, `prune-packed` | `-n`, `-v`, `--expire` and what else is in use, and `-n`, `-q` |
| `pack-refs` | `--all`, `--[no-]prune` |
| `fsck` | `--full`, `--connectivity-only`, `--strict`, `--unreachable`, `--[no-]dangling`, `--[no-]reflogs`, `--cache`, `--root`, `--tags`, `--name-objects`, `--lost-found`, or what's in use |

`dgit <command> --help` lists them.

Passwords come from the helper programs that git's settings name (`credential.helper`), from `~/.netrc`, or from whoever's
at the terminal, as with git.

For an address such as `git@github.com:you/ducks.git` or `ssh://host/path`, it runs `ssh`, or what `GIT_SSH_COMMAND`,
`core.sshCommand` or `GIT_SSH` say, just as git does. So your keys and your `~/.ssh/config` count.

To have `ds` use it, link it as `git` in a folder that's first in `PATH`:

```bash
mkdir -p ~/dgit && ln -s "$PWD/output/llvm/dgit" ~/dgit/git
```

```bash
PATH=~/dgit:$PATH ds update
```

## What it doesn't do yet

Each of these is an error that says so. None is ignored.

- **Signing** commits and tags, and checking signatures.
- **Choosing parts of files** (`-p` and `--interactive`), files listed in a file (`--pathspec-from-file`), and
  `commit --trailer`.
- **Merging** with the strategies `resolve` and `subtree`, or programs of your own as strategies. (Those for some files, `merge.<name>.driver`,
  are run.) Nor does it know rerere, which remembers how conflicts were solved.
- **Rebasing** with a list to edit (`-i`, `--autosquash`, `--exec`, `--edit-todo`), with merges in it (`--rebase-merges`),
  with other branches (`--update-refs`), or with `--apply`.
- **Hooks** `reference-transaction` and `post-index-change`, `--grep-reflog` and `notes.rewriteRef`.
- **Listing branches and tags** with `--column`, some of what `--format` can have, such as `%(describe)`, and
  `versionsort.suffix`.
- **What a push would do**, in `remote show`, when `remote.<name>.push` says what to push.
- **Other repositories** in a folder, or at a `git://` address: only over HTTP and SSH. Nor `--filter`, `clone --mirror`,
  `--reference` or `--recurse-submodules`.
- **Pushing** with a signature (`--signed`), and `--force-if-includes`.
- **Certificates** that `http.sslCAInfo` and the like name, and `http.sslVerify=false`. If a connection fails, the
  error names those that are set. Servers are always checked, by the system's certificates or those in the file that
  `SSL_CERT_FILE` names.
- **History:** `--graph` and `--follow`.
- **Diffs:** `--word-diff`, `--check`, `--binary`, `-W`, `-C`, `--patience`, `--no-index`, programs of
  your own (`diff.external`), and the headings that git knows for some languages (`diff=python`).
- **Formats:** `%G?`, `%w()`, `%<()` and `%(trailers)`, those for email, and output that isn't UTF-8.
- **Notes** from more than one ref (`--notes=<ref>` and `notes.displayRef`).
- **Names:** `main@{push}`.
- **Files** with a filter, as Git LFS has, or in an encoding other than UTF-8 (`working-tree-encoding`).
- **Submodules:** they're shown, added and left alone, but not fetched, checked out, moved or removed.
- **Large working trees:** sparse checkouts, and an index in more than one file or with folders in it.
- **Status:** in its long form, during `git am` or a rebase with `--apply`. `core.ignoreCase` only counts for ignored files.
- **New repositories** from a template.
- **Blaming** with `--reverse`, `--ignore-rev`, `-S` or in colors.
- **Tidying up** what other working trees left, or conflicts that rerere remembers. Nor does it write bitmaps, the files
  that say where each object of a pack is (`.rev`), or an index for several packs. (It reads the last of these, and takes
  it away when it has made one pack of them.) Programs that say what else is in use (`gc.recentObjectsHook`) are an error.
- **Repositories:** linked worktrees, partial clones, reftable, and objects replaced by `git replace`.

It differs from git in a few cases, all rare. In these, git goes on and loses something, and `dgit` does nothing
and says why:

- `checkout`, when there are staged changes in a folder, and the other commit has a file of that name.
- `checkout`, when there's a link in place of a folder that the other commit has files in.
- `checkout -f`, when there's a repository where a file has to be.
- `checkout`, when a file has to be where a folder is that we're somewhere inside.
- `config`, when what it's to change is a device: with `GIT_CONFIG_GLOBAL=/dev/null`, `git config --global` puts a file in
  its place, if it may.

And in these:

- Merging keeps both files, as a conflict, when one side moved a file and the other a folder, and both end up in one place.
  Git 2.43 can lose one of them there.
- Merging heeds `-Xno-renames` and `merge.renames=false`, which git 2.43 doesn't. `-s recursive` is the same as `ort`, as it
  is in newer versions of git.
- `merge` with several branches calls the sides `ours` and `theirs` in conflicts, where git has the names of temporary
  files. If changed files are in the way, it says so in other words.
- A merge that changed files stop leaves no entry in the log of `HEAD`, and `MERGE_MSG` as it was.
- `rebase` lists what a commit changed in folders, too, in `rebase-merge/patch` and after `-v`. If the hook `pre-rebase`
  says no, what `--autostash` put aside is brought back. An unknown `-X` is an error before it starts. If a branch
  that it goes to is up to date, there's one entry for that in the log of `HEAD`, not two.
- `stash` keeps binary files with `--staged`, and works with SHA-256 ids, which git 2.43's doesn't. `stash -u` with a path
  that nothing has goes on with the others, and so does git's, but that ends with an error. With `--index`, what's in the
  index already isn't a conflict.
- `checkout -m <file>` merges a conflict again only until it's added. Git remembers it for longer.
- `checkout -m <branch>` merges as `merge` does. Git 2.43 uses its older way here, which treats links and files of the same
  name in another way, can find other renames, and doesn't always keep what both were made from in the index. There, the
  setting `merge.conflictStyle` counts more than `--conflict`, too.
- `fetch --prune` with two names, such as `origin side main:mine`, can remove `mine` in git, and then fail to update it.
  `dgit` only updates it.
- `fetch --deepen` and `--unshallow` can take a branch that only moved on for one that was changed, in git, and refuse to
  update it. `dgit` looks at the history as it is after.
- `fetch` can miss a new tag of what it just got, in git, until the next time. `dgit` has it at once. And git's
  `fetch --dry-run` can say twice that there's a new tag.
- From a server that only knows version 0 of git's protocol, as one over SSH may, `fetch --unshallow` has the tags of what
  it just got at once, too.
- `push` with the same thing twice (`push origin v1 v1`) is always an error, and in git only if the server has something.
- `push -v` doesn't say what it's asking for. How far a push or a fetch has got is in other words.
- `pull <address>` leaves a password in the address out of the logs. Git's keeps it.
- Nothing tidies up the repository by itself, as git does after `fetch`, `commit` and others. `gc --auto` does if it's needed,
  and is done when it ends: it never goes on in the background.
- `gc` and `repack` keep what a merge or rebase that isn't done yet put aside. Git can lose it if it's old. A commit graph
  that they write has nothing on which paths each commit changed, even if the old one did.
- `reflog expire` leaves a log alone if all of it stays, and takes `-n`, as newer versions of git do.
- `fsck` goes on after what stops git, such as an object that can't be read with `--connectivity-only`, or a pack that ends
  too early. It says so if a log has a line that makes no sense, and doesn't check bitmaps and `.rev` files. If something
  leads to an object of another kind, it's in other words. A `.gitmodules` that's wrong ends it with the same status
  whether or not that's in a pack.
- `blame --incremental` finds the same with `-M` and `-C`, but not always in the same order.
- `add . ':!build'` is fine if `build` is ignored. Git 2.43 complains that it is.
- `add ':(icase)a'` adds both `a` and `A`, and git only the first of them.
- `checkout` goes on when a file is staged where the last commit had a folder. Git takes it for one that isn't in
  the index, and stops.
- `ls-files --error-unmatch` lists every side of a file with a conflict.
- In `GIT_AUTHOR_DATE` and the like, a date that isn't one, such as February 30, is an error, and so is one that
  can be read two ways, such as `02/03/2024`.
- How much of a moved file is the same counts its last line even if that doesn't end, as in git since 2.44.
- A merge's diff with no context (`-U0`) says that a file that's gone has 18446744073709551615 lines, in git. `dgit`
  says 0. With `-w`, the two may also pair lines that a merge lost with others.
- `branch -D x x` and `tag -d x x` take `x` away, and don't mind that it's there twice.
- `reset` puts an empty file in the index in place of one that was only promised (`add -N`). Git leaves the promise. And
  `reset -N` leaves out a promised file in a folder, if the commit has a file of the folder's name. Git leaves out that.
- `reset --merge` and `--keep` look at what's in a file that seems changed by its time, and go on if it's the same. Git can
  stop.
- `switch --track=inherit` doesn't warn if there's nothing to inherit.
- `diff --exit-code` is 1 when all there is are conflicts.
- `commit <path>` is fine if the path was a file and is a folder now.
- What the `pre-commit` hook adds counts, when `commit` looks whether there's anything to commit.
- `checkout <path>` says how many files it wrote. If they were changed within the last second, git's number depends on the
  clock.
- `config --rename-section` on a file that isn't there doesn't leave an empty one.
- `remote remove` also forgets what branches followed there if they followed several.
- `remote set-branches` works for a remote that has no branches set, and `remote add` refuses a branch whose name can't be
  one.
- There are no warnings that a name is both a branch's and a tag's.
- With more than one reason not to do something, it may give others than git does, or name more of the files. If it
  can't, it ends with 128 where git may end with 1 or 255.
- `%(if)` without its `%(end)` is always an error in `--format`, and in git only if there's something to list.
- With `--author=<name>`, git can tell the editor that the branch is ahead by 0 commits. `dgit` gives the right number.
- With commits whose clocks are wrong, which ones git lists can depend on how the ends are written: `main~2`,
  or its id. `dgit` lists the same for both.
- With `--topo-order` and `--first-parent` from several starts, and with `--objects` in either of those
  orders, git's order depends on whether it has written a commit graph. `dgit` gives the one
  without.
- A commit in an encoding other than UTF-8 and Latin-1 is shown as it is, not converted.
- A time zone git can't write, such as `-0001`, is shown as it's written.
- `%aI` ends in `Z` for UTC, as it does since git 2.45. Before, it was `+00:00`.

## Tests

```bash
ds test --workspace git
```

Many compare with `git`, so they need it installed. Nothing else runs it. Fetching and pushing are tested
against `git http-backend`, on this machine, and over SSH with a stand-in for `ssh` that runs git's side here. They were run on Linux
x86-64 with git 2.43. macOS and ARM haven't been tried.
