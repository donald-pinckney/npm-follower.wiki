# API

```
type BlobStorageSlice = (file_name: String, byte_offset: u64, num_bytes: u64)
```

## `Create`
- `CreateAndLock : (key: String, num_bytes: u64, node_id: String) -> (slice: BlobStorageSlice, needs_file_creation: bool) | ErrAlreadyExists`
1. Make sure `key` does not already exist.
2. Choose a chunk file (`file_name`) in which to allocate `num_bytes`, or choose to make a new file chunk.
3. Wait for write lock on the chosen chunk file. **This lock must be fully exclusive, including within the same `node_id`**.
4. Once you have the lock, record that `key` and the chunk file have been write locked by `node_id`.
5. Get and increment the current byte offset for that chunk file. Now you have a `slice` for `key`. Record the `key` and `slice` in persistent DB. Also record that `key` is *unwritten*.
6. Return `slice`.

## `CreateUnlock`
- `CreateUnlock : (key: String, node_id: String) -> () | ErrWasntCreateLocked | ErrDoesntExist`
1. Lookup the chunk file for `key`.
2. Check that `node_id` has both the chunk file and `key` write locked.
3. Record that `key` is *written*.
4. Unlock.

## `Lookup`
- `Lookup : (key: String) -> BlobStorageSlice | ErrDoesntExist`
1. Lookup the slice for `key`.
2. Check that `key` is *written*.
3. Return slice.

## `ReadLock`
- `ReadLock : (key: String, node_id: String) -> () | ErrDoesntExist`
1. Lookup the chunk file for `key`.
2. Wait for read lock on the chunk file / `key`. Specifically:
   1. Any read-read concurrency of the same chunk file is always allowed.
   2. Read-write of the same chunk file is allowed for the same `node_id`, if the `key` is different.


## `ReadUnlock`
- `ReadUnlock : (key: String, node_id: String) -> () | ErrWasntReadLocked | ErrDoesntExist`
1. Lookup the chunk file for `key`.
2. Release read lock (see above).

# Concurrency Model

- Read-read is always allowed.
- Write-write on the same chunk file is **not** allowed.
- Read-write on the same chunk file is allowed for the same `node_id` for different `key`s.
- Read-write on the same chunk file and same `key` is **not** allowed.

# Example client usage pseudo-code

## Writing a new object:

```rust
let name = "foo";
let bytes = [0x41, ...];
let (slice, needs_file_creation) = CreateAndLock(name, bytes.len(), MY_NODE_ID);
if needs_file_creation {
  create slice.file_name
}
let f = fopen(slice.file_name);
fseek(f, slice.byte_offset);
fwrite(f, bytes);
CreateUnlock(name, MY_NODE_ID);
```

## Reading an object:

```rust
let name = "foo";
let slice = Lookup(name);

ReadLock(name, MY_NODE_ID);
let f = fopen(slice.file_name);
fseek(f, slice.byte_offset);
let bytes = fread(f);
ReadUnlock(name, MY_NODE_ID);