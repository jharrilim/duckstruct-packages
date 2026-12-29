# Plan: git in Duckstruct

A git that's written in Duckstruct: a library, `git`, and a program built on it. It reads and
writes the same repositories as git does, byte for byte, and never runs the `git` command.

Nothing is built yet. This says what to build, in what order, and how we'll know it works.

## What it's for

- **The library** is for programs that read or write repositories: `use git::{ Repository }`.
- **The program**, `dgit`, is for people. It takes the commands and flags git does, for the
  everyday part of git listed under [Milestones](#milestones). It has its own name so that it can be
  installed beside git, and be linked to `git` by anyone who trusts it to.

The first real use is `ds` itself, which runs `git` to fetch dependencies. All it runs is:

```
git ls-remote <url> HEAD
git init -q --object-format=sha256 <folder>
git fetch -q --depth 1 <url> <commit>
git -c advice.detachedHead=false checkout -q <commit>
```

(Recorded from `ds add` and `ds update` of a dependency on its repository's default branch. One
with a `version`, `tag` or `branch` may run others: record those too, in milestone 3.)

### Not planned

`git svn`, `git p4`, email (`am`, `send-email`), `gitk`, bundles, `fast-import`, `filter-branch`,
`bisect`, a server, the `git://` protocol, protocol v0 and v1, reftable, and repositories that use both
hashes at once. Submodules, linked worktrees, sparse checkouts, partial clones and LFS come after all
the milestones, if they're wanted.

A repository that uses something we don't know is refused with an error that names it. Git's
format says when to: an unknown `extensions.*` in its config, or an index extension that's marked as
needed. We never guess, as guessing is how repositories get damaged.

## What was tried first

Each of these could have stopped the project, so each was tried in a small program, with `ds`
0.1.0 on Linux x86-64. Times are of release builds, on one 4-processor machine.

| Question | Answer |
|---|---|
| Can it read a real repository? | Yes. It read this one's `HEAD`, checked its commit against its SHA-256 id, and found all 16 files in the index unchanged |
| `crypto` has no SHA-1. Is one in Duckstruct quick enough? | Yes: 16 MiB in 156 ms. The built-in SHA-256 takes 88 ms |
| Packs hold zlib streams one after another. Can those be read? | Not by `Zlib::decompress`, which refuses data with more after it. An inflate in Duckstruct, which says where each ends, can: 22.7 MB of text in 308 ms, where `Zlib` takes 66 ms. (The text repeats itself a lot, so real packs may be slower for both) |
| `file` has no symlinks, and none of what the index keeps of a file (inode, times in ns). Can we get them? | Yes, by calling C's `lstat`, `symlink` and `readlink` |
| Is it quick with many files? | Yes: an index of 100,000 is read in 24 ms, and as many `lstat` calls take 34 ms. (Those were of files that aren't there. Ones that are will take longer) |
| Can it talk to GitHub? | Yes: `http`'s client got protocol v2's list of what the server can do, which has `object-format=sha256` |
| Can the library and the program be one package? | Yes, as a workspace: `ds test --workspace` runs the tests of both |

## Decisions

1. **Both hashes from the start.** This repository uses SHA-256, and nearly every other uses SHA-1.
   An `Oid` holds its bytes, and the repository knows which hash it uses. Nothing else may assume 20
   bytes.
2. **Paths are `bytes`, not `string`.** Git's are, and a `string` is always UTF-8. `file::list`
   already turns `caf\xe9` into `caf�`, which would lose the file.
3. **Everything about the file system goes through one module**, `fs.ds`. It's the only one with an
   `extern "c"` block. It calls the C library directly, so there's no C to compile. `struct stat` is
   laid out differently on each system: it declares one for each and picks with `os::arch()` and
   `os::platform()`.
4. **Two ways to inflate.** `Zlib` where we know how long the compressed data is: loose objects, and
   packs that have an index. Ours only where we can't, which is a pack that has just arrived.
5. **A `Repository` is a handle**, unlike a `VectorDb`: what's on disk changes. What it reads are
   values, which don't. Its caches are in a `Shared`, so threads can use one repository.
6. **Errors are values.** `GitError` is an enum: not found, damaged, unsupported, locked, conflict and
   so on. Data from disk or a server never stops the program, so everything checks a length before it
   reads, as `vector-db/src/disk.ds` does.
7. **Its own reading of arguments.** `flags` doesn't say where `--` was, which
   `checkout -- file` needs, and can't take `-3` or `--color[=when]`.

### Added to Duckstruct first

These are missing from Duckstruct, and would be useful to more than this package. So they're being added
to it first, and milestone 1 starts once they are.

| Missing | If it isn't added, we'd |
|---|---|
| Comparing and sorting `bytes`, which every path and id needs | sort by hex, or by our own function |
| `crypto`: SHA-1, and hashing in parts | write `sha1.ds`. (One was tried: see above) |
| `compress`: reading a zlib stream that has more after it, and how much of it was used | write `inflate.ds`. (Also tried) |
| `file`: `lstat`, symlinks, and names that aren't UTF-8 | call C, in `fs.ds`. (Also tried) |
| `os`: bytes to stdout, and whether stdout is a terminal (`is_tty` is about stdin) | call C, in `fs.ds`. (Also tried) |
| `http`: proxies (`HTTPS_PROXY` is ignored) | have only SSH behind a proxy |
| `http`: a request's body sent in parts | hold a push's whole pack in memory, up to 2 GB |
| `flags`: which arguments came after `--`, and `--color` with or without a value | read arguments ourselves |
| `os`: the umask, for making executable files as git does | call C, in `fs.ds` |

What's added decides some of the rest of this plan: decisions 3, 4 and 7, and whether `sha1.ds` and
`inflate.ds` are needed at all. Those parts say what we'd do without it, and are to be gone over again
before milestone 1.

## Layout

```
git/
  duckstruct.toml        the library (kind = "modules"), and the workspace
  README.md
  src/
    lib.ds               Repository, and what programs use
    fs.ds                files, links and locks: the only calls to C
    oid.ds               ids, short ids, and which hash
    sha1.ds
    inflate.ds
    object.ds            blobs, trees, commits and tags, to and from bytes
    store.ds             finds an object, wherever it is
    store/loose.ds
    store/pack.ds        packs and their indexes, reading
    store/delta.ds       applying and making deltas
    store/write_pack.ds  making a pack, and indexing one that arrived
    refs.ds              branches, tags, HEAD, packed-refs and reflogs
    revision.ds          `HEAD~2`, `main..topic`, `@{1}`, `:/text`
    walk.ds              history: order, limits, merge bases
    config.ds
    index.ds             the index: versions 2, 3 and 4
    ignore.ds            .gitignore, and the patterns .gitattributes shares
    worktree.ds          checkout and status
    diff.ds              trees against trees, and lines against lines
    merge.ds
    remote.ds            clone, fetch and push
    remote/pkt.ds        the protocol's lines
    remote/http.ds
    remote/ssh.ds
  cli/
    duckstruct.toml      the program, `dgit`
    src/main.ds
    src/args.ds
    src/commands/*.ds    one for each command, with no git logic in them
```

Using the library should look like this:

```duckstruct nocheck
use git::{ Repository }

let repo = Repository::open(".").await?
let head = repo.resolve("HEAD").await?
for commit in repo.log(head, most=10).await? { print("${commit.id.short()} ${commit.subject()}") }
for change in repo.status().await? { print("${change.kind} ${change.path.to_text_lossy()}") }
```

## Milestones

Each ends with something that works by itself, and with a check anyone can run.

### 1. Read any repository

Ids and both hashes, loose objects, packs with an index, deltas, refs, config, revisions and history.

- **Commands:** `init`, `hash-object`, `cat-file`, `rev-parse`, `ls-tree`, `show-ref`, `rev-list`, `log`
  (no patches)
- **Done when:** for a few real repositories, one of them SHA-256, `cat-file --batch-all-objects` and
  `rev-list --all` print exactly what git's do.

### 2. The index and the working tree

Reading and writing the index, `.gitignore`, trees from the index, and checking out.

- **Commands:** `ls-files`, `status`, `add`, `rm`, `mv`, `write-tree`, `commit-tree`, `checkout <commit>`
- **Done when:** git says `nothing to commit` in a tree we checked out, `git fsck` finds nothing wrong
  with what we wrote, and `status --porcelain=v2` is the same as git's.

### 3. Fetch, and run `ds` on it

Protocol v2 over HTTPS, indexing a pack that arrived, and shallow fetches. Credentials come from
the helper programs git uses, such as `git-credential-osxkeychain`.

- **Commands:** `ls-remote`, `fetch`, `clone`
- **Done when:** with `dgit` as the only `git` on `PATH` and an empty cache, `ds add` and `ds update` work
  on `vector-db`, and on a SHA-1 repository.

### 4. Everyday work

Branches and tags, committing, reflogs, hooks, and diffs with Myers' algorithm and renames.

- **Commands:** `commit`, `branch`, `switch`, `checkout`, `restore`, `reset`, `tag`, `diff`, `show`,
  `log -p`, `reflog`, `config`, `remote`
- **Done when:** a day's work on this repository can be done with `dgit`, apart from merging and pushing.
  Our patches apply with `git apply`, and are the same as git's in all but a listed few cases.

### 5. Push, and SSH

Choosing what to send, making packs with deltas, and SSH by running `ssh`.

- **Commands:** `push`, `pull --ff-only`, and `clone`, `fetch` and `push` over SSH
- **Done when:** a branch pushed to a local git server, over each transport, passes `git fsck` there.

### 6. Merging

Merging with renames, conflicts in the index and in files, and what's built on it.

- **Commands:** `merge`, `pull`, `cherry-pick`, `revert`, `rebase` (not `-i`), `stash`
- **Done when:** merging again every merge commit in a few real repositories gives git's tree, or
  git's conflicts, in all but a listed few cases.

### 7. Large repositories

- **Commands:** `gc`, `repack`, `prune`, `fsck`, `blame`
- Reading commit graphs and packs' shared index (multi-pack-index), and using threads to index packs.
- **Done when:** on a repository with over 100,000 commits, each everyday command takes at most 3 times
  as long as git's.

## Testing

- **Against git.** Tests make a repository with git, do the same thing with both, and compare the output
  and what's on disk. Git is only needed to run these tests.
- **`git fsck --strict` after everything that writes.**
- **Both hashes**, for each of these.
- **Beside the code**, as in `vector-db`: small tests that need no git, with bytes written out in them.
- **Damaged data.** Every byte of a small pack, index and object is changed in turn. Each time, we must
  give an error or the right answer, and never stop the program.
- **Without a network.** Fetching and pushing are tested against `git http-backend` on this machine.

## Risks

- **Damaging someone's work.** This is the worst that can happen. Everything is written beside the old file
  and moved into place, under the same `.lock` files as git, so the two can be used together.
  `checkout`, `reset` and `merge` check what they'd overwrite before they change anything.
- **Repositories made to attack.** A tree can have a file named `.git/hooks/post-checkout`, or `../x`, or
  one below a symlink. Checking out refuses all of them, and names that macOS takes for `.git`. Hooks and
  commands in a config run only if the repository is the user's own, as with git's `safe.directory`.
- **SHA-1 collisions.** Git notices the known way of making two files with one SHA-1 and refuses them. A
  plain SHA-1 doesn't. We need that check before `dgit` fetches from people who aren't trusted: it's part of
  milestone 3.
- **Speed of what arrives.** Our inflate takes 4 to 5 times as long as zlib, which matters most in a large
  first clone. Threads help, and so would `Zlib` saying how much it used.
- **macOS and ARM.** Everything above was tried only on Linux x86-64. `fs.ds` needs a layout for each of the
  others, and a machine to test it on.
- **The size of git.** Its commands have thousands of flags. A flag we don't have is an error that says so,
  and never ignored.
