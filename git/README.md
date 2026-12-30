# git

Git repositories for [Duckstruct](https://josephharrisonlim.com/duckstruct/): a library, and a
program built on it, `dgit`. They're written in Duckstruct, and never run the `git` command.

So far they read any repository, with SHA-1 or SHA-256 ids, and write objects. The index, the working
tree, fetching and the rest come next: see [the plan](PLAN.md).

It's for native programs, so it needs a `ds` built with LLVM. It has to be from Duckstruct's `dev` branch, as
what [duckstruct#317](https://github.com/jharrilim/duckstruct/pull/317) added isn't on `main` yet.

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
| `repo.resolve(name)` | The id that `main`, `HEAD~2`, `v1.0^{tree}` or `main:README.md` leads to |
| `repo.find(name)` | The same, or `None` if there's nothing of that name |
| `repo.short(id)` | The start of an id, enough to tell it from the others |
| `repo.log(from, most, without)` | A commit and those before it, the latest first |
| `repo.commit(id)` | One commit |
| `repo.files(of)` | Every file in a commit, with its path, mode and id |
| `repo.file(of, path)` | What's in one, or `None` if it isn't there |
| `repo.refs(prefix)`, `repo.branch()` | Branches and tags, and the branch that's checked out |
| `repo.merge_bases(one, other)` | The best commits that both lead to |
| `repo.is_ancestor(id, other)` | Whether `other` leads to `id` |
| `repo.read(id)`, `repo.has(id)` | An object of any kind, and whether it's there |
| `repo.write(kind, data)` | Keeps an object, and gives its id |

`hash` is SHA-1, `branch` is `main` and `bare` is `false` unless said otherwise. `log` gives all of them
without `most`.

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
| `hash-object` | `-t`, `-w`, `--stdin`, `--no-filters` |
| `cat-file` | `-t`, `-s`, `-e`, `-p`, and `--batch` and `--batch-check`, with formats |
| `ls-tree` | What to list and how, but not `--format` |
| `show-ref` | What to list and how, but not `--exists` or `--exclude-existing` |
| `rev-parse` | Those that name revisions, and those that say where things are |
| `rev-list` | Which commits and in what order, `--objects`, `--count`, `--parents`, `--timestamp` |
| `log` | The same choice of commits, `--format`, `--date`, `--decorate`, `--color`, notes and mailmaps |

`dgit <command> --help` lists them.

## What it doesn't do yet

Each of these is an error that says so. None is ignored.

- **History:** of only some paths (`log <file>`), `--graph`, `--author`, `--grep` and patches.
- **Formats:** `%G?`, `%w()`, `%<()` and `%(trailers)`, those for email, and output that isn't UTF-8.
- **Notes** from more than one ref (`--notes=<ref>` and `notes.displayRef`).
- **Names:** `main@{yesterday}`, `main@{push}`, and `:README`, which is in the index.
- **Adding files** that git would change on the way, by `core.autocrlf`, `.gitattributes` or a filter. It
  may refuse one that git wouldn't change, if an attribute there is for other files.
- **New repositories** from a template.
- **Repositories:** linked worktrees, partial clones, reftable, and objects replaced by `git replace`.

It differs from git in a few cases, all rare:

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

Many compare with `git`, so they need it installed. Nothing else runs it. They were run on Linux
x86-64 with git 2.43. macOS and ARM haven't been tried.
