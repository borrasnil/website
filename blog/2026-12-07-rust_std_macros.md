---
title: Rust std macros
---

# Rust Std Macros
In this blog I will be explaining some of the most interesting std macros in Rust.

Macros are one of the most useful features Rust has, but macros are hard to understand
and even harder to create. The focus of this blog post is to use std macros, not create
them.

I also researched how macros are created and found a cool trick the `rustc` compiler
uses. More on that later.

## The `assert!` family tree macros
You have probably seen the `assert!` macro already in some documentation, but 
there are 4 macros defined in the standard library that are intended for different
assertions.

- `assert` - Asserts a boolean expression
- `assert_eq` - Asserts that two expressions are equal to each other (using `PartialEq`)
- `assert_ne` - Asserts that two expressions are not equal to each other (using `PartialEq`)
- `assert_matches` - Asserts that an expression matches the provided pattern


## The `concat!` macro
This macro takes any number of coma separated literals and concats them into one.
It doesnt care about the type of the values.

```
let s = concat!("test", 10, 'b', true);
assert_eq!(s, "test10btrue");
```

## The `env!` and `option_env!` macros
This macro will expand the value of the passed environment variable at compile time, returning
a `&'static str` if you want to get a variable at runtime you can use (std::env::var)[https://doc.rust-lang.org/std/env/fn.var.html]

```rust
let path: &'static str = env!("PATH");
println!("Path is: {}", path);
```

You can also use `option_env!` if you want to return an `Option<&'static str>`.
This a safer way since `env!` will panic if the variable is not found.

```rust
let key: Option<&'static str> = option_env!("SECRET_KEY");
```

## Deepdive into rustc defined macros
Lets go back to the second macro we covered, `concat!`. If you are curious you will want to know
how this macro works and how is created. Check the defenition of the macro we can see that 
inside the macro body there is only a comment, wait... huh? 

```
#[stable(feature = "rust1", since = "1.0.0")]
#[rustc_builtin_macro]
#[rustc_diagnostic_item = "macro_concat"]
#[macro_export]
macro_rules! concat {
        ($($e:expr),* $(,)?) => {{ /* compiler built-in */ }};
}
```

Look at the definition of the macro, it uses `#[rustc_builtin_macro]`, this means when the macro name
is resolved it looks it up on a table created by the compiler. Thats where the actual body of the macro
comes from, the `rustc_builtin_macros` crate is the responsable of defining the actual macro.

> The actual definition of the macro is a bit too big and confusing to paste here so ill provide the link to the source code if you are curious [rustc_builtin_macros/concat.rs](https://doc.rust-lang.org/beta/nightly-rustc/src/rustc_builtin_macros/concat.rs.html)

---

# Conclusion
Macros are a powerful resource, but to unlock its full potential you need
to understand how they work. This blog just covers some of the macros provided 
by the standard library, go check the (official documentation)[https://doc.rust-lang.org/std/index.html#macros] 
if you are interested. 
