# vector-db

An in-memory vector database for [Duckstruct](https://josephharrisonlim.com/duckstruct/). It
keeps vectors, each with an id and some tags, and finds the ones most like another by cosine
similarity. It doesn't make the vectors: any model's will do, as long as they're all the same
length.

It's built from the compiler's
[vector-db example](https://github.com/jharrilim/duckstruct/tree/main/examples/vector-db), as a
library rather than an HTTP server. It's for native programs, so it needs a `ds` built with LLVM.

## Add it

```bash
GIT_DEFAULT_HASH=sha256 ds add vector_db --git https://github.com/jharrilim/duckstruct-packages.git --dir vector-db
```

This repository uses SHA-256 git hashes, and `ds` fetches into a SHA-1 repository unless git is
told otherwise. So set `GIT_DEFAULT_HASH=sha256` for any `ds` command that fetches it, such as
the first `ds run` or `ds update`. A project that also has git dependencies from SHA-1
repositories may not be able to fetch both in one command.

## Use it

```duckstruct nocheck
use vector_db::{ VectorDb }

let db = VectorDb::new(3)
  .put("duck", [0.9f32, 0.1f32, 0.0f32], ["kind": "bird"])?
  .put("pond", [0.1f32, 0.2f32, 0.9f32])?

let found = db.search([1f32, 0f32, 0f32], k=2, tags=["kind": "bird"])?
for one in found { print("${one.id} ${one.score}") }
```

A `VectorDb` never changes: `put`, `remove` and `compact` give a new one.

## `VectorDb`

| Call | Gives |
|---|---|
| `VectorDb::new(dimensions)` | An empty database |
| `VectorDb::load(path).await` | `Ok` of the one saved there, or of `None` if there's no file |
| `db.put(id, vector, tags)` | `Ok` of one with the vector added, or replaced |
| `db.remove(id)` | One without it |
| `db.search(vector, k, tags, candidates, exact)` | `Ok` of the `k` most like `vector`, the best first |
| `db.get(id)` | The id, vector (scaled to length 1) and tags, if it's there |
| `db.contains(id)` | Whether it's there |
| `db.length()`, `db.dimensions()` | How many vectors, and how many numbers each has |
| `db.compact()` | One with the room of removed vectors taken back |
| `db.save(path).await` | Writes it compacted, and gives how many bytes that took |

`tags` can be left out of `put` and `search`. `k` is 10, `candidates` 50 and `exact` `false`
unless said otherwise. With more `candidates` fewer of the nearest are missed, and a search takes
longer; with `exact`, none are missed. A `put` or `search` with a vector of the wrong length, or
all zeros, is an `Err` of `VectorError`.

A removed or replaced vector keeps its room until `compact`, which only acts once over a quarter
are like that. A program that removes a lot and never saves should call it now and then.

## Sharing between threads

```duckstruct nocheck
use vector_db::{ VectorDb }
use vector_db::shared::{ SharedVectorDb }

let db = SharedVectorDb::new(VectorDb::new(384))
```

A `SharedVectorDb` changes in place: `put` says whether the id was there, `remove` whether it
removed one. It also has `get`, `search`, `length` and `compact`. `snapshot()` gives the
`VectorDb` as it is now, which can be saved while others go on changing the shared one.

## Tests

```bash
ds test vector-db
```
