# C++20 Spaceship Operator #053

---

**Topic area:** C++
**Reading time:** approx. 2–4 minutes

## Overview

Welcome to C++ topic #053: **C++20 Spaceship Operator #053**. This guide explores a core concept in modern C++ programming, covering cpp20 with practical examples you can compile and run today.

## Code Example

cpp
#include <iostream>

struct Point {
    int x, y;
    Point(int x, int y) : x(x), y(y) {
        std::cout << "Constructed\n';
    }
    ~Point() {
        std::cout << "Destroyed\n';
    }
};

int main() {
    Point p(3, 4);
    return 0;
}
```

## Key Points

Demonstrates constructor and destructor invocation order.

---

*This is file `cplusplus_053.md` in the C++ programming series.*


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.
