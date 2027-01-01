# Plan: git in Duckstruct

A git that's written in Duckstruct: a library, `git`, and a program built on it. It reads and
writes the same repositories as git does, byte for byte, and never runs the `git` command.

This says what to build, in what order, and how we'll know it works. The first six
[milestones](#milestones) are done, and so are the commands of [the last one](#7-large-repositories),
but some still take too long. See [the README](README.md) for what there is so far.

## What it's for

- **The library** is for programs that read or write repositories: `use git::{ Repository }`.
- **The program**, `dgit`, is for people. It takes the commands and flags git does, for the
  everyday part of git listed under [Milestones](#milestones). It has its own name so that it can be
  installed beside git, and be linked to `git` by anyone who trusts it to.

The first real use is `ds` itself, which runs `git` to fetch dependencies. It asks which commit to use, with one
of these:

```
git ls-remote <url> HEAD                                  the default branch
git ls-remote --tags <url>                                a `version`
git ls-remote <url> refs/tags/<tag> refs/tags/<tag>^{}    a `tag`
git ls-remote <url> refs/heads/<branch>                   a `branch`
git ls-remote <url>                                       a `rev`, for which hash the repository uses
git clone -q --bare <url> <folder>                        a `rev` that's only the start of an id
git rev-parse --verify <rev>^{commit}                     and the same, in that folder
```

Then it gets that commit:

```
git init -q --object-format=sha256 <folder>
git fetch -q --depth 1 <url> <commit>
git -c advice.detachedHead=false checkout -q <commit>
```

If a server won't give a commit by its id, it fetches all of its branches and tags instead:
`git fetch -q <url> +refs/heads/*:refs/remotes/origin/* +refs/tags/*:refs/tags/*`.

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
0.1.0 on Linux x86-64, before anything was added to Duckstruct for it. Times are of release builds, on one 4-processor machine.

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
2. **Paths are `bytes`, not `string`.** Git's are, and a `string` is always UTF-8. `file` takes either.
3. **No calls to C.** All that needed them is now in the standard library. `fs.ds` is left with lock files,
   and writing beside a file and moving it into place.
4. **Objects from elsewhere are checked for SHA-1 collision attacks**, with `Hasher::sha1_checked`, as git
   does. Ones we make ourselves use the quicker `sha1`.
5. **A `Repository` is a handle**, unlike a `VectorDb`: what's on disk changes. What it reads are
   values, which don't. Its caches are in a `Shared`, so threads can use one repository.
6. **Errors are values.** `GitError` is an enum: not found, damaged, unsupported, locked, conflict and
   so on. Data from disk or a server never stops the program, so everything checks a length before it
   reads, as `vector-db/src/disk.ds` does.
7. **`flags` reads the arguments**, with `after_dashes` for `checkout -- file`. Only git's `-3` is ours to
   read.

### Added to Duckstruct first

These were missing from Duckstruct, and are useful to more than this package, so they were added to it
first, by [duckstruct#317](https://github.com/jharrilim/duckstruct/pull/317). They're on its `main`
branch now.

| Added | For |
|---|---|
| `<`, `sort` and `sort_by` on `bytes` | the order of paths and ids |
| `Zlib::decompress_at`, which says how much it used | packs |
| `sha1`, and `Hasher` for hashing in parts | ids, and packs too large to hold |
| `Hasher::sha1_checked` | refusing collision attacks |
| `file`: `infos`, `make_link`, `read_link_bytes`, `list_bytes`, and more in `Info` | the index and the working tree |
| `file::default_mode` | making executable files as git does |
| `Writer.write_bytes` and `Writer.is_tty` | `cat-file`, and when to use colors and a pager |
| `Client`'s `proxy`, and `Client.upload` | fetching behind a proxy, and pushing without holding the pack |
| `flags`: `optional` and `after_dashes` | the program's arguments |

They were tried on real data before milestone 1:

- A program of 80 lines read whole packs without their indexes: found where each object ends, applied the
  deltas, and hashed and sorted the objects. It gave the same as `git cat-file --batch-all-objects` for a
  SHA-1 and a SHA-256 repository of 204 objects.
- On the 12,000 objects of a clone of Duckstruct, a 12 MB pack, it took 0.68 s. `git index-pack` on one
  thread took 0.75 s, and also wrote an index.
- `Info` agreed with `stat` to the nanosecond, for a link and for a name that isn't UTF-8.
- `upload` asked GitHub for this repository's branches, and got the right answer.

## Layout

```
git/
  duckstruct.toml          the library (kind = "modules"), and the workspace
  README.md
  src/
    lib.ds                 Repository, and what programs use
    error.ds               GitError
    fs.ds                  replacing a file in one step, and lock files
    text.ds                lines, numbers and quoted paths, in bytes
    oid.ds                 ids, and which hash
    object.ds              blobs, trees, commits and tags, to and from bytes
    tree.ds                finding what's in trees
    store.ds               finds an object, wherever it is
    store/loose.ds
    store/pack.ds          packs and their indexes, reading
    store/packs.ds         which there are, putting new ones there, and taking old ones away
    store/kept.ds, store/table.ds
                           a file that's read here and there, and the ids in one
    store/several.ds       the index that several packs share
    store/graph.ds         the commit graph
    store/delta.ds         applying and making deltas
    store/entries.ds       what's in a pack, one after another
    store/whole_pack.ds    going through all of a pack, on several threads
    store/write_index.ds   the index of one
    store/index_pack.ds    taking in a pack that arrived
    store/write_pack.ds    making a pack
    config.ds
    repository.ds          finding, checking and making repositories
    config/edit.ds         changing a config file, and leaving the rest as it was
    refs.ds                branches, tags, HEAD, packed-refs and reflogs
    refs/picked.ds         some of them, by what they lead to
    refs/layout.ds         formats such as `%(refname:short)`, and what to sort by
    refspec.ds             `+refs/heads/*:refs/remotes/origin/*`
    revision.ds            `HEAD~2`, `main..topic`, `@{1}`, `:/text`
    walk.ds                history: order, limits, merge bases
    history.ds             picking commits from a walk
    objects.ds             what commits need, for `rev-list --objects`
    needed.ds              what one repository has to send another
    whole.ds               whether all that something leads to is here
    queue.ds, stack.ds     what a walk goes to next
    format.ds              commits as `git log` shows them
    date.ds, mailmap.ds, notes.ds
    glob.ds                patterns such as `refs/heads/*`
    convert.ds             what git changes in files as it adds them, and as it checks them out
    index.ds               the index: versions 2, 3 and 4
    names.ds               which paths may be in it
    pattern.ds             the patterns of .gitignore and .gitattributes
    ignore.ds, attributes.ds
    pathspec.ds            the paths that commands are given
    worktree.ds            the index against the working tree
    untracked.ds           files that aren't in the index
    rename.ds              which files were moved
    status.ds              a commit, the index and the working tree
    add.ds, remove.ds, move.ds
    checkout.ds            going to another commit
    restore.ds, reset.ds   bringing back files, and going back
    head.ds                where HEAD is, and moving it
    commit.ds, person.ds   making a commit, and who makes it
    message.ds             a commit's message, without comments, and signed off
    branch.ds, tag.ds
    hooks.ds               running them
    fixture.ds             repositories for the tests
    diff.ds                which files differ: trees, the index and the working tree
    diff/lines.ds          Myers' algorithm
    diff/patch.ds          hunks
    diff/show.ds           patches as git writes them
    diff/combined.ds       those of merges
    diff/stat.ds           counting lines
    diff/histogram.ds      another way to find the lines, that merging uses
    merge.ds               merging commits, with more than one base
    join.ds                merging into the branch we're on, to the end
    merge/texts.ds         merging the lines of a file, and the ways to show conflicts
    merge/contents.ds      merging a file as its attributes say
    merge/sides.ds         what three trees have, side by side
    merge/renames.ds       which files and folders were moved on each side
    merge/hashed.ds        the order git goes through them in, where it matters
    merge/trees.ds         putting it together: a tree, conflicts, and what there's to say
    merge/simple.ds        several branches at once
    merge/landing.ds       having the files and the index be like that
    merge/wording.ds       the message of a merge
    pick.ds, sequence.ds   cherry-picks and reverts, one or more
    rebase.ds, patches.ds  moving commits, and finding which are there already
    stash.ds, carry.ds     putting changes aside, and taking them to another commit
    blame.ds, ranges.ds    who wrote each line, and which lines are meant
    basic.ds               patterns as `grep` reads them
    gc.ds, repack.ds       tidying up, and putting objects together in packs
    prune.ds, uses.ds      taking away objects that nothing uses
    expire.ds              shortening logs
    commit_graph.ds, server_info.ds
                           files that make things quicker, or that a web server needs
    fsck.ds                checking everything, with fsck/content.ds for objects, fsck/special.ds for files
                           that git heeds, fsck/files.ds for the store's own, and fsck/rules.ds for how bad what is
    clone.ds
    remote.ds              fetching
    push.ds                pushing, with push/pairs.ds for which refs go where
    forward.ds             going on to what was fetched
    remote/known.ds        those that the settings name
    remote/address.ds      addresses, and the settings for them
    remote/link.ds         a server that's being talked to, over either of these:
    remote/http.ds
    remote/ssh.ds          running `ssh`
    remote/advert.ds       what a server says first
    remote/credential.ds   names and passwords, with netrc.ds
    remote/pkt.ds          the protocol's lines
    remote/protocol.ds     what can be asked, in version 2, and remote/older.ds before that
    remote/incoming.ds     what a server sends
    remote/haves.ds        telling a server what's here
    remote/served.ds       a server for the tests
  cli/
    duckstruct.toml        the program, `dgit`
    src/main.ds
    src/setup.ds           `-C`, `-c`, and git's environment variables
    src/args.ds            `-3`, and flags that stand for revisions
    src/asked.ds           which commits, as `log` and `rev-list` take them
    src/out.ds             output, gathered up
    src/paths.ds           paths as they're shown
    src/ask.ds             asking whoever's at the terminal
    src/heard.ds           what a server says while it works
    src/tracking.ds        how a branch stands next to the one it follows
    src/diffs.ds           the flags and the output of all that shows diffs
    src/commits.ds         showing commits, and src/moves.ds what refs have been
    src/listed.ds          which branches or tags to list
    src/going.ds           what `switch` and `checkout` share, and src/bringing.ds that and `restore`
    src/editor.ds          having someone write a message
    src/merged.ds, src/picks.ds, src/aside.ds, src/changed.ds
                           what the commands that merge share
    src/tidying.ds         how far `gc` and `repack` have got
    src/compared.ds, src/tidied.ds
                           for the tests: doing the same with git
    src/commands/*.ds      one for each command, with no git logic in them
```

Using the library should look like this:

```duckstruct nocheck
use git::{ Repository }

let repo = Repository::open(".").await?
let head = repo.resolve("HEAD").await?
for one in repo.log(head, most=10).await? { print("${one.id.short()} ${one.commit.subject().to_text_lossy()}") }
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
- **Done.** They do, for this repository (SHA-256), a clone of Duckstruct (SHA-1, 12,000 objects) and one
  made to have 100,000 commits. So did 17,000 other commands, over repositories with odd names,
  tangled histories and wrong clocks, but for what the README lists.

| Time, in seconds | git 2.43 | `dgit` |
|---|---|---|
| `cat-file --batch-all-objects --batch`, 12,000 objects, 152 MB | 0.66 | 1.10 |
| `rev-list --all`, 100,000 commits | 0.49 | 1.11 |
| `rev-list --count --objects main`, the same | 1.17 | 2.99 |
| `rev-list --topo-order main`, the same | 0.49 | 2.31 |
| `log`, the same | 0.69 | 3.81 |
| `log --oneline`, the same | 0.58 | 5.48 |

The last three took more than the 3 times as long that milestone 7 allows, which mended that.

### 2. The index and the working tree

Reading and writing the index, `.gitignore`, trees from the index, and checking out.

- **Commands:** `ls-files`, `status`, `add`, `rm`, `mv`, `write-tree`, `commit-tree`, `checkout <commit>`
- **Done when:** git says `nothing to commit` in a tree we checked out, `git fsck` finds nothing wrong
  with what we wrote, and `status --porcelain=v2` is the same as git's.
- **Done.** So it is, in random commits of this repository (SHA-256) and of Duckstruct's (SHA-1, 3,800 files). The
  rest was compared by running the same commands with both programs in copies of made-up working trees, with
  conflicts, links, odd names, submodules and folders where files were: 13,000 of `status`, 3,400 of `add`, `rm`
  and `mv`, and 5,600 of `checkout`. What came of them was the same, but for what the README lists.

| Time, in seconds | git 2.43 | `dgit` |
|---|---|---|
| `status`, 100,000 files | 0.1 | 0.7 |
| `add`, 12,000 new files, in memory | 0.69 | 0.53 |
| `add`, 1,000 new files, on disk | 0.05 | 0.39 |
| `checkout` of 20,000 files, on disk | 0.21 | 0.69 |
| `checkout` that changes 3 of them | 0.12 | 0.21 |

`status` took more than milestone 7 allows: since that, it takes 1.4 times as long as git's. `add` takes longer on disk as it waits for each file to be there
for good, so that a power cut can't lose what's been added.

### 3. Fetch, and run `ds` on it

Protocol v2 over HTTPS, indexing a pack that arrived, and shallow fetches. Credentials come from
the helper programs git uses, such as `git-credential-osxkeychain`.

- **Commands:** `ls-remote`, `fetch`, `clone`
- **Done when:** with `dgit` as the only `git` on `PATH` and an empty cache, `ds add` and `ds update` work
  on `vector-db`, and on a SHA-1 repository.
- **Done.** They do, on `vector-db` (SHA-256) and on a package in Duckstruct's repository (SHA-1), from GitHub. So do
  dependencies with a `version`, a `tag`, a `branch` and a `rev`, whole or short, from a server on this machine, and what
  they leave in the cache is the same as with git. The rest was compared by doing the same with both programs, against one
  server: 137 commands picked by hand, for each hash, and some 4,000 random ones, in histories that change in between.
  The refs, the logs, `FETCH_HEAD`, where history stops and what's printed were the same, but for what the README
  lists.
- A connection that's cut, Ctrl-C and a wrong password leave nothing behind.

| Time, in seconds | git 2.43 | `dgit` |
|---|---|---|
| `ls-remote`, from GitHub | 0.15 | 0.13 |
| `ds add` of `vector-db`, from GitHub | 0.63 | 0.48 |
| `ds add` of a package in Duckstruct's repository, from GitHub | 1.50 | 1.83 |
| `clone` of Duckstruct's repository, 24,600 objects, from GitHub | 2.86 | 3.29 |
| `clone --bare`, 450,000 objects, from this machine | 6.85 | 6.73 |

### 4. Everyday work

Branches and tags, committing, reflogs, hooks, and diffs with Myers' algorithm and renames.

- **Commands:** `commit`, `branch`, `switch`, `checkout`, `restore`, `reset`, `tag`, `diff`, `show`,
  `log -p`, `reflog`, `config`, `remote`
- **Done when:** a day's work on this repository can be done with `dgit`, apart from merging and pushing.
  Our patches apply with `git apply`, and are the same as git's in all but a listed few cases.
- **Done.** A day of 71 commands, on two copies of this repository, printed the same with both programs and left the same
  refs, index, logs and settings. The patches of all the commits of this repository (SHA-256) and of the last 41 of
  Duckstruct's (SHA-1) are git's, byte for byte, and give the commit's tree with `git apply`. The rest was compared by
  doing the same random things with both programs in copies of made-up repositories, with conflicts, hooks, editors, odd
  settings, and a clock that's set, and looking at what was printed, what an editor was given, and what was there
  afterwards. In the last run, 37 of 10,763 commands differed. Two of those were bugs, which are mended. The others are of
  the kinds that the README lists.
- Hooks and the editor get what git gives them. A commit's hooks can change what's in it.

These are for a repository of 90,000 commits and 18,000 files.

| Time, in seconds | git 2.43 | `dgit` |
|---|---|---|
| `status` | 0.02 | 0.33 |
| `commit -a`, 3 changed files | 0.02 | 0.18 |
| `switch`, to a branch from 2,000 commits before | 0.12 | 0.59 |
| `reset --hard HEAD~` | 0.05 | 0.20 |
| `restore .` | 0.04 | 0.11 |
| `branch --contains HEAD~2000` | 0.01 | 0.12 |
| `diff HEAD~50` | 0.03 | 0.20 |
| `log -p -200` | 0.02 | 0.10 |
| `branch`, `tag`, `reflog`, `remote -v` | 0.003 | 0.02 |

All of these took more than milestone 7 allows, though none takes long. The ones that only show something spent their time
starting up. `status` asked for what's in each folder one after another, and `commit` read the index three times, as a hook
may have changed it.

### 5. Push, and SSH

Choosing what to send, making packs with deltas, and SSH by running `ssh`.

- **Commands:** `push`, `pull --ff-only`, and `clone`, `fetch` and `push` over SSH
- **Done when:** a branch pushed to a local git server, over each transport, passes `git fsck` there.
- **Done.** It does, through `git http-backend` behind two web servers, and through `sshd`, with versions 0 and 2 of git's
  protocol: this repository (SHA-256), and a clone of Duckstruct's (SHA-1). `clone`, `fetch` and `pull` work over each,
  too. The rest was compared by doing the same with both programs, against copies of one server: 64 pushes picked by hand,
  over HTTP and SSH and with each version, 48 pulls, and then random ones, with settings, tags, leases, histories that
  change on both sides and files in the way. What was printed, the refs and logs on both sides, the settings, the index
  and `FETCH_HEAD` were the same in the last 570 pushes, and in all but 2 of the last 518 pulls. Those two ended with
  another status, which is mended.
- The packs we make are at most 3% larger than git's, for this repository, Duckstruct's and one of 90,000 commits.

Servers on this machine, and the repository of 90,000 commits unless it says otherwise:

| Time, in seconds | git 2.43 | `dgit` |
|---|---|---|
| `push` of 100 commits, over HTTP | 0.14 | 0.16 |
| `push` of 100 commits, over SSH | 0.28 | 0.37 |
| `push` of 5,000 commits, over SSH | 0.79 | 1.21 |
| `push` with nothing new, over SSH | 0.19 | 0.20 |
| `push` of all of a clone of Duckstruct's repository, 10 MB, over HTTP | 1.00 | 1.04 |
| `clone` of that, over SSH | 0.84 | 1.09 |
| `pull` of 100 commits into 18,000 files, over SSH | 0.88 | 1.86 |

### 6. Merging

Merging with renames, conflicts in the index and in files, and what's built on it.

- **Commands:** `merge`, `pull`, `cherry-pick`, `revert`, `rebase` (not `-i`), `stash`
- **Done when:** merging again every merge commit in a few real repositories gives git's tree, or
  git's conflicts, in all but a listed few cases.
- **Done.** It does for all 8,541 merges in the histories of GitLab's `cli`, Graphviz and libtiff, 140 of them with
  conflicts: the tree, the conflicts and what's said of them are the same. So they are for 9,000 pairs of commits of these
  that are further apart, 446 with conflicts.
- The commands were compared by doing the same with both programs, at random: with conflicts, some of them solved, changed
  and untracked files in the way, renames, links, binary files, hooks and settings. What was printed, the status, the
  files, the index, the logs, and what's kept while something is under way, were the same in the last 3,035 of `rebase`,
  3,536 of `cherry-pick` and `revert`, and 1,538 of `pull`. They were in all but 4 of 3,581 of `merge`, 5 of 5,129 of
  `stash`, and 4 of 3,683 of `checkout -m`, `switch -m` and `restore -m`. [The README](README.md#what-it-doesnt-do-yet) says
  what those are. Of the other kinds of cases that it lists, those that come up often weren't counted.
- `restore -m`, `checkout -m` and `--conflict` were left from milestone 3. `merge-tree` and `merge-file` came with it.

A repository of 90,000 commits, with 18,000 files checked out:

| Time, in seconds | git 2.43 | `dgit` |
|---|---|---|
| `merge` | 0.06 | 0.38 |
| `rebase` of 10 commits | 0.17 | 2.31 |
| `cherry-pick` of one | 0.02 | 0.28 |
| `stash`, and `stash pop` | 0.14 | 0.83 |

Each commit took 0.23 s: it looked at every file that's checked out, and read every folder of the commit before it and the
one after, where git only looks at what has changed. Milestone 7 mended that: in the same repository, a `rebase` of 10
commits takes 0.45 s now, next to git's 0.23, and `stash` and `stash pop` take as long as git's. Merging alone, as
`merge-tree` does, took 2.5 to 4 times as long as git's.

### 7. Large repositories

- **Commands:** `gc`, `repack`, `prune`, `fsck`, `blame`
- Reading commit graphs and packs' shared index (multi-pack-index). (Packs that arrive are taken in on several threads
  already.)
- **Done when:** on a repository with over 100,000 commits, each everyday command takes at most 3 times
  as long as git's.
- **Done.** In QEMU's repository, with 146,000 commits and 11,800 files, each of 52 everyday commands takes at most 3 times
  as long as git's, and most take less than 2. That's as it was cloned. So it is with a commit graph, as `gc` writes one,
  which makes both quicker.
- For what's left of the time, git's own ways were the way: packs, their indexes and commit graphs are looked at where they
  are, without reading them first (`file::map`), and files and folders are looked up on several threads. The rest was not
  doing things twice: an index that hasn't changed isn't made again, and a log's lines are only taken apart once they're
  reached.
- The random comparisons with git were run once more, with all of this: 34,000 commands of all the milestones. In 45
  something differed, 22 of them `blame --incremental`. None is from these changes: the same commands differed in the same
  way with the version before.
- 4,400 more were run in repositories with commit graphs, which these comparisons never had. `reflog`, `log -g` and
  `stash list` failed there, which is mended.

The median times in QEMU's repository:

| Time, in ms | git 2.43 | `dgit` |
|---|---|---|
| `status` | 19 | 32 |
| `diff`, 3 changed files | 11 | 24 |
| `add -A`, the same | 24 | 46 |
| `commit -a`, the same | 24 | 53 |
| `restore .`, the same | 32 | 54 |
| `stash`, and `stash pop` | 88, 33 | 76, 46 |
| `switch`, to a branch from 2,000 commits before | 1,233 | 1,425 |
| `reset --hard HEAD~` | 120 | 92 |
| `merge` | 59 | 72 |
| `rebase` of 10 commits | 844 | 905 |
| `cherry-pick` of one, and of 10 | 25, 143 | 34, 399 |
| `log -10` | 3 | 4 |
| `log -p -100` | 78 | 121 |
| `log -20 -- hw/arm` | 11 | 16 |
| `log`, all of it | 3,436 | 4,211 |
| `rev-list --count HEAD` | 1,368 | 2,422 |
| `diff HEAD~50` | 357 | 701 |
| `branch --contains HEAD~5000` | 765 | 167 |
| `rev-list --count HEAD`, with a commit graph | 224 | 529 |
| `branch --contains HEAD~5000`, with one | 14 | 29 |
| `reflog -10` | 6 | 7 |
| `branch`, `tag`, `remote -v` | 2 | 3 |

Where `dgit` does something that git doesn't, [IDEAS.md](IDEAS.md) says what, and what it's worth.

What's left:

- `log --oneline` of 90,000 commits took 2.7 times as long as with git, and now 2.1. Every commit's headers were all taken
  apart, people and dates too, where only its subject was shown: now that's done for what's asked for. And to shorten an
  id, those like it were compared as text. Only the ids next to it in the index can start with more of the same digits.
- Going through every object of a whole history, as `rev-list --objects HEAD` does, took 4 times as long as with git.
  It's about 2 times now.
- A pack of more than 2 GB is read in pieces, as `bytes` can't be longer than that.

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
- **macOS and ARM.** Everything above was tried only on Linux x86-64, and so were the additions to
  Duckstruct. They need trying on the others before `dgit` is said to work there.
- **The size of git.** Its commands have thousands of flags. A flag we don't have is an error that says so,
  and never ignored.
