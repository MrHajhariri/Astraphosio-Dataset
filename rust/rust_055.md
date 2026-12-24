# Closure Environment Capture #055

---

**Topic area:** Rust
**Reading time:** approx. 2–4 minutes

## Overview

Rust topic #055: **Closure Environment Capture #055**. This article walks through an essential Rust concept—rust—with safety, ownership, and the borrow checker in mind.

## Code Example

rust
fn main() {
    let s = String::from("hello");
    let len = calculate_length(&s);
    println!("The length of '{{}}' is {{}}.", s, len);
}

fn calculate_length(s: &String) -> usize {
    s.len()
}
```

## Key Points

Borrowing with an immutable reference—s remains usable after the call.

---

*This is file `rust_055.md` in the Rust programming series.*


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.
