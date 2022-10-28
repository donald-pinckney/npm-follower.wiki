# API

```
type BlobStorageSlice = (file_name: String, byte_offset: u64, num_bytes: u64)
```

## `CreateAndLock`
- `CreateAndLock : (node_id: String) -> List (key: String, num_bytes: u64) -> (file_name: String, needs_file_creation: bool, byte_offset: u64) | ErrAlreadyExists`
1. Make sure all `key`s do not already exist.
2. Choose a chunk file (`file_name`) in which to allocate all `num_bytes` for all keys, or choose to make a new chunk file. Note that all given keys will be allocated in the same chunk file
3. Wait for write lock on the chosen chunk file. **This lock must be fully exclusive, including within the same `node_id`**.
4. Once you have the lock, record that the chunk file has been locked by `node_id`, and that they `key`s depend on the lock (used in `CreateUnlock`).
5. Get and increment the current byte offset for that chunk file to determine byte offsets for each of the `key`s. Record data in persistent DB. Also record that the `key`s exist but are *unwritten*.
6. Return data back.

## `CreateUnlock`
- `CreateUnlock : (file_name: String, node_id: String) -> () | ErrWasntCreateLocked | ErrDoesntExist`
1. Check that `node_id` has the chunk file write locked.
2. Get the list of `key`s that depend on the lock. For each, record that the key is *written*.
3. Unlock.

## `Lookup`
- `Lookup : (key: String) -> BlobStorageSlice | ErrDoesntExist | ErrUnwritten`
1. Lookup the slice for `key`.
2. Check that `key` is *written*.
3. Return slice.


# Concurrency Model

- Read-read is always allowed.
- Read-write is always allowed.
- Write-write on the same chunk file is **not** allowed.

Necessary guarantee: If a read is allowed by `Lookup`, it must be for a part of a chunk file for which the write lock has been released.

# Example client usage pseudo-code

## Writing a new object:

```rust
let blob_data = [("foo", [0x41, ...]), ("bar", [0x49, ...])];
let blob_sizes: Vec<(String, u64)> = blob_data.map(|(x, b)| (x, b.len()));
let (file_name, needs_file_creation, byte_offset) = CreateAndLock(MY_NODE_ID, blob_sizes);
if needs_file_creation {
  create file_name
}
let f = fopen(file_name);
fseek(f, byte_offset);
for (_, bytes) in blob_data {
    fwrite(f, bytes);
}
CreateUnlock(file_name, MY_NODE_ID);
```

## Reading an object:

```rust
let name = "foo";
let slice = Lookup(name);

let f = fopen(slice.file_name);
fseek(f, slice.byte_offset);
let bytes = fread(f);
