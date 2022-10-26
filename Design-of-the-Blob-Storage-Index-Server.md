# API

```
type BlobStorageSlice = (file_name: String, byte_offset: u64, num_bytes: u64)
```

## `Create`
- `Create : (key: String, num_bytes: u64) -> BlobStorageSlice | ErrAlreadyExists`

## `Lookup`
- `Lookup : (key: String) -> BlobStorageSlice | ErrDoesntExist`

## `WriteLock`
- `WriteLock : (key: String, node_id: String) -> ()`

## `WriteUnlock`
- `WriteUnlock : (key: String, node_id: String) -> () | ErrWasntWriteLocked`

## `ReadLock`
- `ReadLock : (key: String, node_id: String) -> ()`

## `ReadUnlock`
- `ReadUnlock` : (key: String, node_id: String) -> () | ErrWasntReadLocked