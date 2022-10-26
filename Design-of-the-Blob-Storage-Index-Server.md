# API

```
type BlobStorageSlice = (file_name: String, byte_offset: u64, num_bytes: u64)
```

## `Create`
- `CreateAndLock : (key: String, num_bytes: u64, node_id: String) -> (slice: BlobStorageSlice, needs_file_creation: bool) | ErrAlreadyExists`

## `CreateUnlock`
- `CreateUnlock : (file_name: String, node_id: String) -> () | ErrWasntCreateLocked`

## `Lookup`
- `Lookup : (key: String) -> BlobStorageSlice | ErrDoesntExist`

## `ReadLock`
- `ReadLock : (file_name: String, node_id: String) -> ()`

## `ReadUnlock`
- `ReadUnlock` : (file_name: String, node_id: String) -> () | ErrWasntReadLocked