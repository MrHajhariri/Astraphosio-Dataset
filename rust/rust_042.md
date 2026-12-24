# Arc Atomic Reference Counting #042

---

**Topic area:** Rust
**Reading time:** approx. 2–4 minutes

## Overview

Rust topic #042: **Arc Atomic Reference Counting #042**. This article walks through an essential Rust concept—rust—with safety, ownership, and the borrow checker in mind.

## Code Example

rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;
    // println!("{{}}", s1); // error: s1 moved
    println!("{{}}", s2);
}
```

## Key Points

Illustrates move semantics: ownership moves from s1 to s2.

---

*This is file `rust_042.md` in the Rust programming series.*


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.
