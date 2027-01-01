# Ideas: where dgit does better than git

Most of what makes `dgit` quick it has in common with git. These are the things it does that git 2.43 doesn't, or does
in a slower way. They're written down here as they may be of use to others. Each is built, and was measured next to
git 2.43.0 on Linux x86-64.

What's said of git here comes from running it: counting its instructions, by function, and timing it. None of it comes
from how its code is written.

## Skipping what's the same in the next tree

`src/objects.ds`, `new_in`

To list every object of a history, as `rev-list --objects`, `gc` and the first `push` do, git goes through every entry of
every tree it hasn't seen, and looks each one up. But a tree is nearly always a new version of one that was at the same path
in another commit, with one or two entries changed.

So `dgit` keeps the last tree that it saw at each path. A new one is compared with it as plain bytes, from the start and from
the end, in steps of 4 KB that get smaller. What's the same is left out without taking it apart: all that's in it has been
seen, as the other tree was gone through. Only the part in between is read.

| Duckstruct's repository, 836 commits | Entries |
|---|--:|
| In all its trees | 376,331 |
| Left between the same start and the same end | 90,686 |
| Really new | 23,484 |

- **What it's worth:** a quarter of the entries to go through. Listing all objects went from 174 ms to 138 in `dgit`, together with
  not putting together paths that aren't needed. It's still slower than git there, which takes 47 ms, as reading an object takes
  it longer: 86 ms with all that's here. In a program
  that reads them as quickly as git does, it should be well ahead.
- **The price:** the last tree of each path stays in memory.
- **It could go further:** two changes far apart in a tree leave all that's between them to be read. Comparing entry by entry
  in there would come close to the last row.

## Unpacking only the start of a commit

`src/store/pack.ds`, `commit_links`

To walk through history, all that's needed of a commit is its tree, its parents and its date. Those are in its first lines,
and the rest is the message. In counting commits, 78% of the instructions that git runs are for unpacking them, whole.

`dgit` unpacks the first 512 bytes and stops. If the lines it needs aren't all there, or the commit isn't longer than 768
bytes, it unpacks the whole.

| QEMU's repository, 146,000 commits, in ms | git | Whole | The start |
|---|--:|--:|--:|
| `branch --contains HEAD~5000` | 736 | 101 | 62 |
| `tag --contains v8.0.0` | 1,050 | 1,441 | 1,132 |
| `rev-list --count HEAD` | 1,232 | 1,747 | 1,679 |

- **What it's worth:** up to 39% of a command's time, where messages are long. Nothing, where they're short.
- **The price:** the check at the end of a packed object isn't looked at, so a walk doesn't notice a message that's damaged.
  Whatever shows that message does, and so does `fsck`.

## SHA-1 in hardware

Most processors since about 2017 have instructions for SHA-1. `dgit` uses them where they're there, for all its hashing. The git
that Ubuntu ships doesn't, as its SHA-1 also looks for signs of a made-up collision. Hashing is over half of the instructions
that git runs in `commit -a`, most of it for the checksum at the end of the index.

| | git | `dgit` |
|---|--:|--:|
| `hash-object` of 64 MB | 149 ms | 84 ms |

- **The price:** `dgit` doesn't look for collisions. For the checksum of an index or a pack that's no loss, as those only guard
  against damage. For objects that come from others it's a protection that git has and `dgit` doesn't. To have both, only
  those would be hashed the slow way.

## One walk for all branches

`src/refs/picked.ds`

Without a commit graph, `branch --contains HEAD~5000` takes git 736 ms in QEMU's repository, and `dgit` 62. It asks about all
branches at once, in one walk that reads each commit a single time, and remembers for each whether it leads to the one that was
asked for. With a commit graph git is the quicker one, at 14 ms to 29.

## Not tried yet

- **Diffs on several threads.** Git makes them one after another, though one file's diff has nothing to do with another's.
- **A quicker unpacker.** libdeflate unpacked QEMU's commits in 40% less time than zlib, as it may assume that it has all of its
  input and room for all of its output. That's always so for an object in a pack.
