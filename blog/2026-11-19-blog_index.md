---
title: Blogs - Nil Borras
---

# Blogs
This page will work as a index for all the blogs i create.

# Index 

- [Blog index](2026-11-19-blog_index)
- [Rust lazylock](2026-11-19-rust_lazylock)
- [Rust niche filling](2026-11-20-rust_niche_filling)
- [Rust Vec optimizations](2026-11-30-rust_vec_optimizations)
- [Rust Std nacros](2026-12-07-rust_std_macros)

# Cool trick i use
Since I am serving static HTML files everytime I decide to create a new blog I need
to edit this file and add a new item to the idex list.\
So I came with a simple solution using VIM!\

You can use `<C-r>=system('ls')` to add the stdout of ls into the file. Which i use
to add all the blog file names.

Then i use a custom VIM command to execute the motions to format the lines.\

