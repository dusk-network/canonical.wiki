Canonical is a library for serializing and deserializing data in a `no-std` environment.

The library implements the `Canon` trait to encode and decode data into and from an `u8` array. 

When the encoded data is smaller or equal 32 Bytes it will be returned as is (comparable to binding a value to a variable on the stack). But when the encoded data is larger than 32 Bytes it will be stored on the host and only a hash will be returned which can be used to retrieve the data again at a later point (similar to allocating memory, where the data is stored on the heap and a pointer to the data is returned but not the data itself).

# Encoding the Data

For types that are generic over other types, the `Canon` trait must be implemented for all generic types.

| Type / Type-value | Encoding into an `u8` Array | Encoded Length in Bytes |
| --- | --- | --- |
| `u8`, `i8` | itself | 1 |
| `u16`, `i16`,<br />`u32`, `i32`,<br/>`u64`, `i64` | variable length integer using [this protocol](https://developers.google.com/protocol-buffers/docs/encoding) | depends on the value |
| `u128`, `i128` | converted to two `u64` | depends on the value |
| `bool::true` | `1` | `1` |
| `bool::false` | `0` | `1` |
| `Option<T>::Some(t: &T)` | `1` followed by the encoding of `t` | `1` + encoded length of `t` |
| `Option<T>::None` | `0` | `1` |
| `Result<T, E>::Ok(t: &T)` | `0` followed by the encoding of `t` | `1` + encoded length of `t` |
| `Result<T, E>::Error(e: &E)` | `1` followed by the encoding of `e` | `1` + encoded length of `e` |
| `()` | - | 0 |
| `core::marker::PhantomData<T>` | - | 0 |
| `!` | - | `loop {}` |
| Tuples (currently up until 16 elements) | encoding of the first element followed by the encoding of the next element etc. | sum of the encoded length of all items |
| Arrays `[T; N]`  | encoding of the first element followed by the encoding of the next element etc. | sum of the encoded length of all items |
| `alloc::vec::Vec<T>` | the varint length of the encoded vector followed by the encoded elements of the vector | length of the varint length of the encoded vector + sum of the length of the encoded elements |
| `alloc::string::String` | the varint length of the encoded string followed by the bytes of the string | length of the varint length of the string + length of the string |
| `alloc::rc::Rc` | the encoding of its content | length of the encoding of its content |
| `alloc::sync::Arc` | the encoding of its content | length of the encoding of its content |

# The `Repr` and `Id` Types

The data is translated into a representation type `Repr` which holds the `Id` type:

```rust
pub struct Id {
	version: u8,
	len: u32,
	payload: Payload,
}
```

Where `Payload` is a `u8` array of max 32 bytes (given a hash length of 32 bytes). If the encoded data is small enough (up until 32 Bytes) `Payload` will contain the encoded data itself. If it is larger, `Payload` is a hash of the data, used for the lookup of the storage location on the host.
