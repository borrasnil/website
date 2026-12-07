---
title: Vec Optimizations in Rust
---

# Vec Optimizations in Rust
<<<<<<< HEAD
In this blog I will be explaining different optimizations you can do
with the `Vec` type in Rust.
=======
In this blog i will be explaining different optimizations techniques using `Vec`
in Rust.
>>>>>>> 2386baa36563c3c87da27ae83c75c63c2dd3e8c0

## Creating an empty Vec
The best way of creating a zero-filled `Vec` with size `n` is with `vec![0; n]`.

## Removing items
`Vec::remove` removes an element at a particular index and shifts all subsequent elements one to the left making it O(n). 
This is highly uneficient if you dont care about the ordering.

Instead you can use `Vec::swap_remove` which replaces an element on a particular index with the final element
of the `Vec`, making it O(1), but you lose any kind of ordering.

## Removing multiple items
`Vec::retain` lets you efficiently remove multiple items from a `Vec`.

```rust
let mut vec = vec![1, 2, 3, 4];
vec.retain(|&x| x % 2 == 0);
assert_eq!(vec, [2, 4]);
```

---


# Conclusion
- If you dont care about ordering use `Vec::swap_remove` to remove elements from a `Vec`.
- If you want to remove multiple items from a `Vec` use `Vec::retain`.
